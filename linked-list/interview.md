# Linked List: Interview Questions

Company tags come from [GeeksforGeeks' list of reported questions](https://www.geeksforgeeks.org/recently-asked-interview-questions-in-product-based-companies/amp/) and are not company-confirmed. All code is Python 3 and uses this node:

```python
class Node:
    def __init__(self, data, next=None):
        self.data = data
        self.next = next
```

## Part A: Theory
1. **Array vs linked list?** Arrays give O(1) index access; linked lists give O(1) insertion at a known node.
2. **Singly vs doubly?** Doubly can move backwards and delete a given node in O(1), using more memory.
3. **Why a dummy node?** The head needs no special case.
4. **Can we binary search a linked list efficiently?** No, reaching the middle takes O(n).

## Part B: Company-tagged questions

### Q1. Middle of a list (Microsoft)
```python
def middle(head):
    slow = fast = head
    while fast and fast.next:
        slow, fast = slow.next, fast.next.next
    return slow
```
O(n) time, O(1) space.

### Q2. Delete a node without the head (Morgan Stanley)
Copy the next node's data, then skip it. This does not work for the tail.
```python
def delete_node(node):
    node.data = node.next.data
    node.next = node.next.next
```
O(1).

### Q3. Merge two sorted lists (Amazon)
```python
def merge(a, b):
    dummy = tail = Node(0)
    while a and b:
        if a.data <= b.data:
            tail.next, a = a, a.next
        else:
            tail.next, b = b, b.next
        tail = tail.next
    tail.next = a or b
    return dummy.next
```
O(n + m) time, O(1) space.

### Q4. Reverse alternate nodes (Amazon)
Take out every second node, reverse those, attach them at the end. `1 2 3 4 5` → `1 3 5 4 2`.
```python
def reverse_alternate(head):
    cur, rev = head, None
    while cur and cur.next:
        node = cur.next
        cur.next = node.next
        node.next, rev = rev, node
        if cur.next is None:
            break
        cur = cur.next
    if cur:
        cur.next = rev
    return head
```
O(n) time, O(1) space.

### Q5. Flatten a linked list (Amazon, Microsoft)
Each node has `next` (another sorted list) and `bottom` (its own sorted chain). Merge from the right. Result is linked through `bottom`.
```python
class FNode:
    def __init__(self, data):
        self.data = data
        self.next = self.bottom = None

def merge_down(a, b):
    dummy = tail = FNode(0)
    while a and b:
        if a.data <= b.data:
            tail.bottom, a = a, a.bottom
        else:
            tail.bottom, b = b, b.bottom
        tail = tail.bottom
    tail.bottom = a or b
    return dummy.bottom

def flatten(head):
    lists = []
    while head:
        lists.append(head)
        head.next, head = None, head.next
    result = None
    for h in reversed(lists):
        result = merge_down(h, result)
    return result
```
With k lists and N nodes: O(N·k) time.

### Q6. Remove a loop (Adobe)
Find the meeting point, then move one pointer from the head to find the loop's start.
```python
def remove_loop(head):
    slow = fast = head
    while fast and fast.next:
        slow, fast = slow.next, fast.next.next
        if slow is fast:
            start = head
            while start is not slow:
                start, slow = start.next, slow.next
            last = start
            while last.next is not start:
                last = last.next
            last.next = None
            return True
    return False
```
O(n) time, O(1) space.

### Q7. Clone a list with random pointers (Amazon)
```python
class RNode:
    def __init__(self, data):
        self.data = data
        self.next = self.random = None

def clone(head):
    copies = {None: None}
    cur = head
    while cur:
        copies[cur] = RNode(cur.data)
        cur = cur.next
    cur = head
    while cur:
        copies[cur].next = copies[cur.next]
        copies[cur].random = copies[cur.random]
        cur = cur.next
    return copies[head]
```
O(n) time and space. Follow-up: interleave the copies to use O(1) extra space.

### Q8. Intersection of Y-shaped lists (Samsung)
Each pointer walks one list and then the other, so both travel the same distance.
```python
def intersection(a, b):
    p, q = a, b
    while p is not q:
        p = p.next if p else b
        q = q.next if q else a
    return p
```
O(n + m) time, O(1) space.

### Q9. Reorder list (Amazon)
`L0, L1, ... Ln` → `L0, Ln, L1, Ln-1, ...`. Split at the middle, reverse the second half, weave.
```python
def reorder(head):
    if not head:
        return head
    slow = fast = head
    while fast.next and fast.next.next:
        slow, fast = slow.next, fast.next.next
    second, slow.next = slow.next, None
    prev = None
    while second:
        second.next, prev, second = prev, second, second.next
    first = head
    while prev:
        n1, n2 = first.next, prev.next
        first.next, prev.next = prev, n1
        first, prev = n1, n2
    return head
```
O(n) time, O(1) space.

## Part C: Must-practise (no company tag)

### Q10. Reverse a list
```python
def reverse(head):
    prev = None
    while head:
        head.next, prev, head = prev, head, head.next
    return prev
```

### Q11. Remove the n-th node from the end
Assumes `1 <= n <= length`.
```python
def remove_nth(head, n):
    dummy = Node(0, head)
    slow = fast = dummy
    for _ in range(n):
        fast = fast.next
    while fast.next:
        slow, fast = slow.next, fast.next
    slow.next = slow.next.next
    return dummy.next
```

## Homework
Palindrome list, add two numbers as lists, rotate a list, LRU cache.

## Tips
Draw the links, save `next` before changing it, and test empty, one-node and two-node lists.