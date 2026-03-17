# MPMCQueue

A bounded multi-producer multi-consumer concurrent queue written in C++11.

## Example

```cpp
MPMCQueue<int> q(10);
auto t1 = std::thread([&] {
  int v;
  q.pop(v);
  std::cout << "t1 " << v << "\n";
});
auto t2 = std::thread([&] {
  int v;
  q.pop(v);
  std::cout << "t2 " << v << "\n";
});
q.push(1);
q.push(2);
t1.join();
t2.join();
```

## Usage

- `MPMCQueue<T>(size_t capacity);`

  Constructs a new `MPMCQueue` holding items of type `T` with capacity `capacity`.

- `void emplace(Args &&... args);`

  Enqueue an item using inplace construction. Blocks if queue is full.

- `bool try_emplace(Args &&... args);`

  Try to enqueue an item using inplace construction. Returns `true` on success and `false` if queue is full.

- `void push(const T &v);`

  Enqueue an item using copy construction. Blocks if queue is full.

- `template <typename P> void push(P &&v);`

  Enqueue an item using move construction. Blocks if queue is full.

- `bool try_push(const T &v);`

  Try to enqueue an item using copy construction. Returns `true` on success and `false` if queue is full.

- `template <typename P> bool try_push(P &&v);`

  Try to enqueue an item using move construction. Returns `true` on success and `false` if queue is full.

- `void pop(T &v);`

  Dequeue an item by copying or moving the item into `v`. Blocks if queue is empty.

- `bool try_pop(T &v);`

  Try to dequeue an item by copying or moving the item into `v`. Returns `true` on success and `false` if the queue is empty.

- `ssize_t size();`

  Returns the number of elements in the queue. The size can be negative when the queue is empty and there is at least one reader waiting.

- `bool empty();`

  Returns true if the queue is empty.

All operations except construction and destruction are thread safe.

## Implementation

![Memory layout](mpmc.png)

Enqueue:

1. Acquire next write *ticket* from *head*.
2. Wait for our *turn* to write *slot*.
3. Set *turn = turn + 1* to inform the readers we are done writing.

Dequeue:

1. Acquire next read *ticket* from *tail*.
2. Wait for our *turn* to read *slot*.
3. Set *turn = turn + 1* to inform the writers we are done reading.

## Testing

Two approaches are used to test the implementation:

- A single threaded test that verifies functionality works as intended, including that the element constructor and destructor are invoked correctly.
- A multithreaded fuzz test that verifies all elements are enqueued and dequeued correctly under heavy contention.

## Build

```bash
mkdir build && cd build
cmake ..
make
```
