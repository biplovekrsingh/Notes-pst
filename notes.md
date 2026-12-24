# Stack: Notes

## Contents
1. What is a stack?
2. Terms and operations
3. Array implementation
4. Linked list implementation
5. Stack in the standard library (STL)
6. Complexity and comparison
7. Applications and patterns
8. Common mistakes
9. Quick revision

---

## 1. What is a stack?
A **stack** is a linear data structure in which insertion and deletion happen at the same end, called the **top**. It follows **LIFO (Last In, First Out)**.

It is an **Abstract Data Type (ADT)**: it defines *what* operations exist, not *how* they are stored.

## 2. Terms and operations

| Operation | Meaning | Time |
|---|---|---|
| `push(x)` | Add `x` on top | O(1) |
| `pop()` | Remove the top element | O(1) |
| `peek()` / `top()` | Read the top without removing | O(1) |
| `isEmpty()` | Is there nothing in the stack? | O(1) |
| `isFull()` | Is a fixed-size stack full? | O(1) |
| `size()` | Number of elements | O(1) |

- **Overflow:** pushing into a full stack.
- **Underflow:** popping or peeking an empty stack.

### Trace

| Step | Operation | Stack (bottom → top) | Output |
|---|---|---|---|
| 1 | push(10) | 10 | |
| 2 | push(20) | 10 20 | |
| 3 | push(30) | 10 20 30 | |
| 4 | pop() | 10 20 | removes 30 |
| 5 | peek() | 10 20 | 20 |
| 6 | push(40) | 10 20 40 | |

## 3. Array implementation
We keep an array and an index `topIndex`. An empty stack has `topIndex = -1`.

```cpp
class Stack {
    static const int CAP = 100;
    int arr[CAP];
    int topIndex = -1;
public:
    bool isEmpty() const { return topIndex == -1; }
    bool isFull()  const { return topIndex == CAP - 1; }
    int  size()    const { return topIndex + 1; }

    bool push(int x) {
        if (isFull()) return false;      // overflow
        arr[++topIndex] = x;
        return true;
    }
    bool pop() {
        if (isEmpty()) return false;     // underflow
        --topIndex;
        return true;
    }
    int peek() const {
        if (isEmpty()) throw std::underflow_error("Stack is empty");
        return arr[topIndex];
    }
};
```

**Good:** simple, fast, cache friendly.
**Limitation:** the capacity is fixed. A dynamic array (`std::vector`) removes this limit; `push` then becomes *amortized* O(1).

## 4. Linked list implementation
The **head** of the list is the top, so both push and pop are O(1).

```
top -> [30 | *] -> [20 | *] -> [10 | NULL]
```

```cpp
class LinkedStack {
    struct Node { int data; Node* next; };
    Node* head = nullptr;
    int count = 0;
public:
    LinkedStack() = default;
    LinkedStack(const LinkedStack&) = delete;            // avoid double delete
    LinkedStack& operator=(const LinkedStack&) = delete;

    bool isEmpty() const { return head == nullptr; }
    int  size()    const { return count; }

    void push(int x) {
        head = new Node{x, head};
        ++count;
    }
    bool pop() {
        if (isEmpty()) return false;
        Node* old = head;
        head = head->next;
        delete old;
        --count;
        return true;
    }
    int peek() const {
        if (isEmpty()) throw std::underflow_error("Stack is empty");
        return head->data;
    }
    ~LinkedStack() { while (pop()) {} }
};
```

**Good:** no fixed capacity.
**Cost:** extra memory for pointers and one allocation per push.

## 5. Stack in the standard library (STL)

```cpp
#include <stack>

std::stack<int> s;
s.push(10);
s.push(20);
int x = s.top();   // 20 (does not remove)
s.pop();           // removes 20, returns nothing
bool e = s.empty();
size_t n = s.size();
```

Remember:
- `pop()` returns `void`. Read `top()` first if you need the value.
- Calling `top()` or `pop()` on an empty stack is **undefined behaviour**. Always check `empty()`.
- There are no iterators; you cannot loop over a `std::stack` directly.

## 6. Complexity and comparison

| | Array stack | Linked list stack |
|---|---|---|
| push / pop / peek | O(1) | O(1) |
| Search an element | O(n) | O(n) |
| Space | O(capacity) | O(n) plus pointers |
| Size limit | Fixed | Available memory |

| Stack | Queue |
|---|---|
| LIFO | FIFO |
| One end | Two ends |
| Undo, function calls | Printer jobs, scheduling |

## 7. Applications and patterns
- **Function calls:** each call pushes a frame on the call stack. Too deep a recursion causes *stack overflow*.
- **Reversing:** push everything, then pop.
- **Matching pairs:** brackets and HTML tags.
- **Expressions:** infix to postfix, and postfix evaluation.
- **Backtracking and DFS:** remember where to return.
- **Undo / Redo:** two stacks.

### Expression notations

| Notation | Form | Example |
|---|---|---|
| Infix | A + B | `(2 + 3) * 4` |
| Prefix | + A B | `* + 2 3 4` |
| Postfix | A B + | `2 3 + 4 *` |

Precedence: `^` (highest, right associative), then `*` `/`, then `+` `-` (both left associative).

### Monotonic stack
A stack whose elements stay in increasing or decreasing order. Use it when a question asks for the **next / previous greater / smaller** element. Each element is pushed and popped at most once, so the total time is O(n).

### When should you think of a stack?
- The most recent item must be handled first.
- Things are nested inside each other.
- You are waiting for a later element to "resolve" earlier ones.

## 8. Common mistakes
- Forgetting the empty check before `top()` or `pop()`.
- Writing `arr[topIndex++]` where `arr[++topIndex]` is needed.
- Using the **tail** of a singly linked list as the top (pop becomes O(n)).
- Forgetting to check that the stack is empty at the **end** of bracket matching.
- Swapping operand order in postfix evaluation: the first value popped is the **right** operand.

## 9. Quick revision
- Stack = LIFO, one end, called top.
- Core operations are O(1).
- Array: `topIndex = -1` means empty.
- Linked list: head is the top.
- Nested or "most recent first" problem → think stack.