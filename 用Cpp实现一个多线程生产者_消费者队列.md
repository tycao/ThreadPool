#### 经典Cpp面试题_一个线程安全的生产者_消费者阻塞队列

#### 问题描述：
* 1. 用C++实现一个多线程生产者-消费者队列，支持 push() 和 pop() 操作。(时间不够只实现class即可)
* 2. 要求：使用条件变量（std::condition_variable）和互斥锁实现线程同步，数据类型使用模版代替。
----------------------------

#### 答案：
* 下面是一个线程安全的生产者-消费者阻塞队列，使用 std::mutex + std::condition_variable 实现，模板化数据类型，支持 push() / pop()。
----------------------------
##### 下面是一个线程安全的生产者-消费者阻塞队列，使用 `std::mutex` + `std::condition_variable` 实现，模板化数据类型，支持 `push()` / `pop()`。

```cpp
#include <condition_variable>
#include <cstddef>
#include <mutex>
#include <queue>
#include <utility>

template <typename T>
class BlockingQueue {
public:
    // capacity == 0 表示无界队列；capacity > 0 表示有界队列
    explicit BlockingQueue(std::size_t capacity = 0) : capacity_(capacity) {}

    // 队列内含 mutex，禁止拷贝
    BlockingQueue(const BlockingQueue&) = delete;
    BlockingQueue& operator=(const BlockingQueue&) = delete;

    // 生产者：队列满时阻塞等待
    void push(const T& value) { enqueue(value); }
    void push(T&& value) { enqueue(std::move(value)); }

    // 消费者：队列空时阻塞等待
    T pop() {
        std::unique_lock<std::mutex> lock(mutex_);
        not_empty_.wait(lock, [this] { return !queue_.empty(); });

        T value = std::move(queue_.front());
        queue_.pop();

        lock.unlock();
        not_full_.notify_one();      // 通知可能等待的生产者
        return value;
    }

    bool empty() const {
        std::lock_guard<std::mutex> lock(mutex_);
        return queue_.empty();
    }

    std::size_t size() const {
        std::lock_guard<std::mutex> lock(mutex_);
        return queue_.size();
    }

private:
    template <typename U>
    void enqueue(U&& value) {
        std::unique_lock<std::mutex> lock(mutex_);
        not_full_.wait(lock, [this] {
            return capacity_ == 0 || queue_.size() < capacity_;
        });

        queue_.push(std::forward<U>(value));
        lock.unlock();
        not_empty_.notify_one();     // 通知可能等待的消费者
    }

    mutable std::mutex mutex_;        // 保护 queue_ 和容量判断
    std::condition_variable not_empty_; // 消费者等待"非空"
    std::condition_variable not_full_;  // 生产者等待"未满"
    std::queue<T> queue_;
    std::size_t capacity_;
};
```

### 关键设计点（面试常问）

1. **两个条件变量**：`not_empty_` 给消费者等，`not_full_` 给生产者等。只用一个条件变量也能写，但会导致无意义的唤醒（生产者被唤醒后还要再判断队列是否满），两个更清晰。
2. **`wait(lock, predicate)` 带谓词**：内部先判断条件，不满足才 `wait`，并且**循环检查**，天然避免虚假唤醒（spurious wakeup）。
3. **`unique_lock` 而非 `lock_guard`**：`wait` 需要在阻塞时释放锁、唤醒后重新加锁，只有 `unique_lock` 支持。
4. **通知前先 `unlock()`**：先把锁释放再 `notify_one()`，避免被唤醒的线程醒来后立刻又阻塞在锁上（性能优化，非正确性必需）。
5. **`mutable std::mutex`**：`empty()` / `size()` 是 `const` 成员函数，但也要加锁，所以 `mutex_` 必须是 `mutable`。
6. **禁止拷贝**：`std::mutex` 本身不可拷贝，显式 `delete` 拷贝构造和赋值更明确。
7. **移动语义**：`pop()` 用 `std::move(queue_.front())` 移出元素，支持 `std::string`、`std::unique_ptr` 等只移动类型；`push` 提供 `const T&` 和 `T&&` 两个重载。
8. **容量**：`capacity_ == 0` 时为无界队列（只受内存限制）；`capacity_ > 0` 时为有界队列，队列满时 `push` 阻塞，可用于背压（backpressure）。
9. **复杂度**：`push` / `pop` 均摊 O(1)，`std::queue` 底层是 `std::deque`。

### 使用示例

```cpp
#include <iostream>
#include <thread>
#include <vector>

int main() {
    BlockingQueue<int> q(4);   // 容量 4 的有界队列

    std::thread producer([&q] {
        for (int i = 0; i < 10; ++i) q.push(i);
    });

    std::thread consumer([&q] {
        for (int i = 0; i < 10; ++i) {
            int v = q.pop();
            std::cout << "consumed: " << v << '\n';
        }
    });

    producer.join();
    consumer.join();
    return 0;
}
```

### 编译运行

```powershell
g++ -std=c++20 -Wall -Wextra -g -pthread main.cpp -o main.exe
.\main.exe
```

> Windows 下 MinGW-w64 的 `std::thread` 需要 `-pthread`（或 `-mthreads`）；Linux 下同样需要 `-pthread`。上面的类已在本地用 `g++ 16.2.0`（`-std=c++20 -Wall -Wextra -Wpedantic -pthread`）编译并跑过多生产者/多消费者用例，无告警、无错误。

### 可选的扩展点（时间够可以加）

- `bool try_push(const T&, std::chrono::milliseconds timeout)`：`wait_for` 超时返回 `false`，避免生产者无限阻塞。
- `bool close()`：设置 `closed_` 标志并 `notify_all()`，让阻塞中的 `pop()` 返回空 `std::optional<T>`，用于优雅退出消费者线程。
- 用 `std::deque<T>` + `std::condition_variable_any` 或环形缓冲区替代 `std::queue`，进一步提升性能。
