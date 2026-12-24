# Linked List: Notes

## 1. What is a linked list?
A linear data structure made of **nodes**. Each node holds **data** and a **reference** to the next node. Nodes need not be next to each other in memory.

- **Head:** the first node. An empty list has `head = None`.
- **Tail:** the last node, whose `next` is `None`.

## 2. Types

| Type | Links | Picture |
|---|---|---|
| Singly | next only | `A -> B -> C -> None` |
| Doubly | prev and next | `None <- A <-> B <-> C -> None` |
| Circular | last points to first | `A -> B -> C -> A` |

## 3. Syntax in Python

```python
class Node:
    def __init__(self, data, next=None):
        self.data = data
        self.next = next
```

## 4. Singly linked list

```python
class LinkedList:
    def __init__(self):
        self.head = None

    def insert_front(self, x):
        self.head = Node(x, self.head)

    def insert_end(self, x):
        if self.head is None:
            self.head = Node(x)
            return
        cur = self.head
        while cur.next:
            cur = cur.next
        cur.next = Node(x)

    def insert_after(self, target, x):
        cur = self.head
        while cur and cur.data != target:
            cur = cur.next
        if cur is None:
            return False
        cur.next = Node(x, cur.next)
        return True

    def delete(self, x):
        prev, cur = None, self.head
        while cur and cur.data != x:
            prev, cur = cur, cur.next
        if cur is None:
            return False
        if prev is None:
            self.head = cur.next
        else:
            prev.next = cur.next
        return True

    def search(self, x):
        cur = self.head
        while cur:
            if cur.data == x:
                return True
            cur = cur.next
        return False

    def to_list(self):
        out, cur = [], self.head
        while cur:
            out.append(cur.data)
            cur = cur.next
        return out

ll = LinkedList()
ll.insert_end(20)
ll.insert_front(10)
ll.insert_end(40)
ll.insert_after(20, 30)
ll.delete(10)
```

### Traversal
```mermaid
flowchart TD
A(["cur = head"]) --> B{"cur is None?"}
B -- Yes --> C(["Stop"])
B -- No --> D["Visit cur.data"]
D --> E["cur = cur.next"] --> B
```

### Insert at the front
```mermaid
flowchart TD
A["Create a new node"] --> B["new.next = head"] --> C["head = new"]
```

### Delete a value
```mermaid
flowchart TD
A(["delete(x)"]) --> B["Find the node, remembering prev"]
B --> C{"Found?"}
C -- No --> D(["Return False"])
C -- Yes --> E{"Is it the head?"}
E -- Yes --> F["head = cur.next"]
E -- No --> G["prev.next = cur.next"]
```

## 5. Doubly linked list

```python
class DNode:
    def __init__(self, data):
        self.data = data
        self.prev = None
        self.next = None

def unlink(head, node):
    if node.prev:
        node.prev.next = node.next
    else:
        head = node.next
    if node.next:
        node.next.prev = node.prev
    return head
```
Given the node itself, deletion is O(1). The cost is one extra reference per node.

## 6. Built-in option
`collections.deque` gives O(1) add and remove at both ends. It does not expose its nodes, so learn to build your own list.

```python
from collections import deque
d = deque([2, 3])
d.appendleft(1)
d.append(4)
d.popleft()
```

## 7. Complexity

| Operation | Array / Python list | Singly linked list |
|---|---|---|
| Access k-th | O(1) | O(n) |
| Search | O(n) | O(n) |
| Insert / delete at front | O(n) | O(1) |
| Insert at end | amortized O(1) | O(n), or O(1) with a tail reference |
| Delete at end | O(1) | O(n) |

## 8. Common patterns
- **Dummy node:** removes special cases for the head.
- **Slow and fast pointers:** middle of list, cycle detection.
- **Three pointers** (`prev`, `cur`, `nxt`): reversal.

```mermaid
flowchart TD
A(["Read the problem"]) --> B{"Head may change?"}
B -- Yes --> C["Use a dummy node"]
B -- No --> D{"Middle, cycle or k-th from end?"}
D -- Yes --> E["Use two pointers"]
D -- No --> F{"Direction must change?"}
F -- Yes --> G["Use prev, cur, nxt"]
F -- No --> H["Simple traversal"]
```

## 9. Common mistakes
- Changing `cur.next` before saving the old value.
- Reading `cur.data` when `cur` is `None`.
- Forgetting the empty list and one-node cases.
- Moving `head` while traversing and losing the list.

## 10. Quick revision
Nodes plus references. Front operations are O(1); index access is O(n). Draw the links before writing code.