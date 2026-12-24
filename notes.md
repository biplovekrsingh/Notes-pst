# Stack: Notes

## Contents
1. What is a stack?
2. Terms and operations
3. Array implementation
4. Linked list implementation
5. Stack using Python’s built-ins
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
We keep an array and an index `top_index`. An empty stack has `top_index = -1`.

**Push**

```mermaid
flowchart TD
A(["push(x)"]) --> B{"Is the stack full?"}
B -- Yes --> C(["Overflow"])
B -- No --> D["top = top + 1"]
D --> E["arr[top] = x"]
E --> F(["Done"])
```

**Pop**

```mermaid
flowchart TD
A(["pop()"]) --> B{"Is the stack empty?"}
B -- Yes --> C(["Underflow"])
B -- No --> D["Remove arr[top]"]
D --> E["top = top - 1"]
E --> F(["Done"])
```

```python
class Stack:
    def __init__(self, capacity=100):
        self.arr = [None] * capacity      # fixed size, like an array
        self.top_index = -1

    def is_empty(self):
        return self.top_index == -1

    def is_full(self):
        return self.top_index == len(self.arr) - 1

    def size(self):
        return self.top_index + 1

    def push(self, x):
        if self.is_full():
            return False                  # overflow
        self.top_index += 1
        self.arr[self.top_index] = x
        return True

    def pop(self):
        if self.is_empty():
            return False                  # underflow
        self.arr[self.top_index] = None
        self.top_index -= 1
        return True

    def peek(self):
        if self.is_empty():
            raise IndexError("Stack is empty")
        return self.arr[self.top_index]
```

**Good:** simple, fast, cache friendly.
**Limitation:** the capacity is fixed. A plain Python list is a dynamic array, so it has no fixed limit; `append` is *amortized* O(1).

## 4. Linked list implementation
The **head** of the list is the top, so both push and pop are O(1).

```
top -> [30 | *] -> [20 | *] -> [10 | None]
```

```mermaid
flowchart TD
subgraph Push
A["Create a new node"] --> B["New node points to head"] --> C["head = new node"]
end
subgraph Pop
D{"head is None?"} -- Yes --> E["Underflow"]
D -- No --> F["head = head.next"]
end
```

```python
class Node:
    def __init__(self, data, next=None):
        self.data = data
        self.next = next

class LinkedStack:
    def __init__(self):
        self.head = None
        self.count = 0

    def is_empty(self):
        return self.head is None

    def size(self):
        return self.count

    def push(self, x):
        self.head = Node(x, self.head)
        self.count += 1

    def pop(self):
        if self.is_empty():
            return False
        self.head = self.head.next        # old node is garbage collected
        self.count -= 1
        return True

    def peek(self):
        if self.is_empty():
            raise IndexError("Stack is empty")
        return self.head.data
```

**Good:** no fixed capacity.
**Cost:** extra memory for pointers and one allocation per push.

## 5. Stack using Python’s built-ins

```python
s = []
s.append(10)          # push
s.append(20)
x = s[-1]             # 20 (peek, does not remove)
y = s.pop()           # removes and returns 20
e = not s             # is it empty?
n = len(s)            # size

from collections import deque
d = deque()           # also works as a stack
d.append(10)
d.pop()
```

Remember:
- `pop()` removes **and returns** the top element.
- `s.pop()` or `s[-1]` on an empty list raises `IndexError`. Check `if s:` first.
- Use `append` and `pop()` only. `pop(0)` and `insert(0, x)` on a list are O(n).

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
```mermaid
flowchart TD
A(["Read the problem"]) --> B{"Most recent item handled first?"}
B -- Yes --> S(["Use a stack"])
B -- No --> C{"Nested or matching pairs?"}
C -- Yes --> S
C -- No --> D{"Next or previous greater or smaller?"}
D -- Yes --> M(["Use a monotonic stack"])
D -- No --> O(["Consider another data structure"])
```

- The most recent item must be handled first.
- Things are nested inside each other.
- You are waiting for a later element to "resolve" earlier ones.

## 8. Common mistakes
- Forgetting the empty check before `s[-1]` or `pop()`.
- Forgetting that `arr[-1]` in Python reads the **last** slot instead of failing.
- Using the **tail** of a singly linked list as the top (pop becomes O(n)).
- Forgetting to check that the stack is empty at the **end** of bracket matching.
- Swapping operand order in postfix evaluation: the first value popped is the **right** operand.

## 9. Quick revision
- Stack = LIFO, one end, called top.
- Core operations are O(1).
- Array: `top_index = -1` means empty.
- Linked list: head is the top.
- Nested or "most recent first" problem → think stack.