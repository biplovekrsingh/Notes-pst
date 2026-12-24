# Linked List: Class Examples

Each example follows: **problem → steps → flowchart → code → output**. Run the code blocks in order; later examples reuse `Node`, `build` and `show`.

## Example 1: Create and traverse
**Problem:** Build `10 -> 20 -> 30` and print it.

**Steps:** create each node, link it to the previous one, then walk from the head.

```mermaid
flowchart TD
A(["Start"]) --> B["Create nodes from the values"]
B --> C{"cur is None?"}
C -- No --> D["Print and move to next"] --> C
C -- Yes --> E(["End"])
```

```python
class Node:
    def __init__(self, data, next=None):
        self.data = data
        self.next = next

def build(values):
    head = None
    for v in reversed(values):
        head = Node(v, head)
    return head

def show(head):
    parts = []
    while head:
        parts.append(str(head.data))
        head = head.next
    print(" -> ".join(parts + ["None"]))

show(build([10, 20, 30]))
```
**Output:** `10 -> 20 -> 30 -> None`

## Example 2: Insert at a position
**Problem:** Insert 25 at position 2 (counting from 0) in `10, 20, 30`.

**Steps:** use a dummy node, walk to the node before the position, then link.

```mermaid
flowchart TD
A(["Start at dummy"]) --> B["Move pos steps"]
B --> C{"Ran past the end?"}
C -- Yes --> D(["Position invalid"])
C -- No --> E["new.next = cur.next"] --> F["cur.next = new"]
```

```python
def insert_at(head, pos, x):
    dummy = Node(0, head)
    cur = dummy
    for _ in range(pos):
        cur = cur.next
        if cur is None:
            raise IndexError("Invalid position")
    cur.next = Node(x, cur.next)
    return dummy.next

show(insert_at(build([10, 20, 30]), 2, 25))
```
**Output:** `10 -> 20 -> 25 -> 30 -> None`

## Example 3: Delete a value
**Problem:** Delete the first 10 from `10, 20, 30`.

**Steps:** start at a dummy, stop when the next node holds the value, skip it.

```mermaid
flowchart TD
A(["cur = dummy"]) --> B{"cur.next exists?"}
B -- No --> C(["Value not found"])
B -- Yes --> D{"cur.next.data == x?"}
D -- Yes --> E(["Skip that node"])
D -- No --> F["cur = cur.next"] --> B
```

```python
def delete_value(head, x):
    dummy = Node(0, head)
    cur = dummy
    while cur.next:
        if cur.next.data == x:
            cur.next = cur.next.next
            break
        cur = cur.next
    return dummy.next

show(delete_value(build([10, 20, 30]), 10))
```
**Output:** `20 -> 30 -> None`

## Example 4: Reverse a list
**Problem:** `1 -> 2 -> 3` becomes `3 -> 2 -> 1`.

**Steps:** save the next node, turn the link backwards, advance.

```mermaid
flowchart TD
A(["prev = None, cur = head"]) --> B{"cur is None?"}
B -- Yes --> C(["Return prev"])
B -- No --> D["nxt = cur.next"]
D --> E["cur.next = prev"]
E --> F["prev = cur, cur = nxt"] --> B
```

```python
def reverse(head):
    prev = None
    while head:
        nxt = head.next
        head.next = prev
        prev, head = head, nxt
    return prev

show(reverse(build([1, 2, 3])))
```
**Output:** `3 -> 2 -> 1 -> None`

| Step | prev list | remaining |
|---|---|---|
| start | empty | 1 2 3 |
| 1 | 1 | 2 3 |
| 2 | 2 1 | 3 |
| 3 | 3 2 1 | empty |

## Example 5: Find the middle
**Problem:** Middle of `1..5`.

**Steps:** `slow` moves 1 step, `fast` moves 2.

```mermaid
flowchart TD
A(["slow = fast = head"]) --> B{"fast and fast.next exist?"}
B -- Yes --> C["slow moves 1, fast moves 2"] --> B
B -- No --> D(["slow is the middle"])
```

```python
def middle(head):
    slow = fast = head
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next
    return slow

print(middle(build([1, 2, 3, 4, 5])).data)
```
**Output:** `3`. For an even length this returns the second middle.

## Example 6: Detect a cycle
**Problem:** Does the tail link back into the list?

**Steps:** if there is a loop, the fast pointer eventually meets the slow one.

```mermaid
flowchart TD
A(["slow = fast = head"]) --> B{"fast and fast.next exist?"}
B -- No --> C(["No cycle"])
B -- Yes --> D["slow 1 step, fast 2 steps"]
D --> E{"Same node?"}
E -- Yes --> F(["Cycle found"])
E -- No --> B
```

```python
def has_cycle(head):
    slow = fast = head
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next
        if slow is fast:
            return True
    return False

head = build([1, 2, 3, 4])
print(has_cycle(head))
head.next.next.next.next = head.next    # 4 -> 2
print(has_cycle(head))
```
**Output:** `False` then `True`

## Practice after class
1. Count the nodes.
2. Delete the node at a given position.
3. Find the k-th node from the end.
4. Insert into a doubly linked list.