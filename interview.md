# Stack: Interview Questions

**About company tags:** tags come from GeeksforGeeks' public list of questions reported in product-company interviews (https://www.geeksforgeeks.org/recently-asked-interview-questions-in-product-based-companies/amp/). They are not confirmed by the companies. Questions without a tag are common practice questions, with no company claim.

All code is Python 3. A list is used as the stack.

---

## Part A: Theory questions

**1. What is a stack?** A linear LIFO structure where insertion and deletion happen at one end.

**2. Stack vs queue?** Stack is LIFO with one end. Queue is FIFO with two ends.

**3. Overflow vs underflow?** Push on a full stack vs pop on an empty stack.

**4. Array or linked list?** Array: fast and compact, fixed size. Linked list: grows freely, extra pointer memory.

**5. Where does the system use a stack?** Function calls, local variables and return addresses.

**6. Difference between `s[-1]` and `s.pop()`?** `s[-1]` only reads the top. `s.pop()` removes it and returns it.

---

## Part B: Coding questions (asked at companies)

### Q1. Next Greater Element (MakeMyTrip)
Find the next greater value to the right of each element.

**Idea:** scan from right to left and keep a stack of candidates.

```python
def nge(a):
    ans = [-1] * len(a)
    s = []
    for i in range(len(a) - 1, -1, -1):
        while s and s[-1] <= a[i]:
            s.pop()
        if s:
            ans[i] = s[-1]
        s.append(a[i])
    return ans
```
`[1,3,2,4]` → `[3,4,4,-1]`. **O(n) time, O(n) space.**

### Q2. Clone a stack without an extra stack (Flipkart)
**Idea:** recursion holds the elements. It still uses O(n) call-stack space, so say this to the interviewer.

```python
def clone_stack(src, dst):
    if not src:
        return
    x = src.pop()
    clone_stack(src, dst)
    src.append(x)        # restore original
    dst.append(x)        # same order in copy
```
**O(n) time.** Python limits recursion depth (about 1000 by default), so very large stacks need a loop. Follow-up: with a linked list stack, copy node by node while keeping a tail pointer.

### Q3. Infix to postfix (Microsoft)
**Idea:** operators wait in a stack until a weaker one arrives. See Examples.md, Example 6.

```python
PREC = {"^": 3, "*": 2, "/": 2, "+": 1, "-": 1}

def infix_to_postfix(infix):
    s, out = [], []
    for c in infix:
        if c.isalnum():
            out.append(c)
        elif c == "(":
            s.append(c)
        elif c == ")":
            while s and s[-1] != "(":
                out.append(s.pop())
            if s:
                s.pop()
        elif c in PREC:
            while s and (PREC.get(s[-1], 0) > PREC[c] or
                         (PREC.get(s[-1], 0) == PREC[c] and c != "^")):
                out.append(s.pop())
            s.append(c)
    while s:
        out.append(s.pop())
    return "".join(out)
```
`(a+b)*c` → `ab+c*`. **O(n).**

### Q4. Remove K digits (Microsoft)
Remove `k` digits so that the number is as small as possible.

**Idea:** while the last kept digit is bigger than the current one, remove it.

```python
def remove_k_digits(num, k):
    st = []
    for d in num:
        while k > 0 and st and st[-1] > d:
            st.pop()
            k -= 1
        st.append(d)
    if k > 0:
        st = st[:-k]
    return "".join(st).lstrip("0") or "0"
```
`"1432219", k=3` → `"1219"`. **O(n).**

### Q5. Restrictive Candy Crush (Goldman Sachs)
Repeatedly remove `k` adjacent equal characters.

**Idea:** store each character with its running count.

```python
def crush(text, k):
    st = []                          # [character, count]
    for c in text:
        if st and st[-1][0] == c:
            st[-1][1] += 1
        else:
            st.append([c, 1])
        if st[-1][1] == k:
            st.pop()
    return "".join(c * n for c, n in st)
```
`"geeksforgeeks", k=2` → `"gksforgks"`. **O(n).**

### Q6. Reverse each word in a string (Microsoft)
**Idea:** push characters until a space, then pop them all.

```python
def reverse_words(text):
    s, out = [], []

    def flush():
        while s:
            out.append(s.pop())

    for c in text:
        if c == " ":
            flush()
            out.append(" ")
        else:
            s.append(c)
    flush()
    return "".join(out)
```
`"I love DS"` → `"I evol SD"`. **O(n).**

---

## Part C: Must-practise questions (no company tag)

### Q7. Balanced brackets
See Examples.md, Example 5. **Watch for:** a closing bracket on an empty stack, and leftover openers at the end.

### Q8. Min stack: `getMin()` in O(1)
**Idea:** store each value with the minimum so far.

```python
class MinStack:
    def __init__(self):
        self.s = []                  # (value, min so far)

    def push(self, x):
        current = min(x, self.s[-1][1]) if self.s else x
        self.s.append((x, current))

    def pop(self):
        if self.s:
            self.s.pop()

    def top(self):                   # call only if not empty
        return self.s[-1][0]

    def get_min(self):               # call only if not empty
        return self.s[-1][1]
```
**Follow-up:** can you do it with less extra space? (Keep a second stack of minimums only.)

### Q9. Queue using two stacks
**Idea:** move elements to the second stack only when it is empty.

```python
class MyQueue:
    def __init__(self):
        self.inbox = []
        self.outbox = []

    def enqueue(self, x):
        self.inbox.append(x)

    def dequeue(self):
        if not self.outbox:
            while self.inbox:
                self.outbox.append(self.inbox.pop())
        return self.outbox.pop() if self.outbox else None
```
**Amortized O(1)**, because each element moves at most once.

### Q10. Stock span
For each day, count consecutive days up to today with price ≤ today's price.

```python
def stock_span(prices):
    span, s = [], []
    for i, price in enumerate(prices):
        while s and prices[s[-1]] <= price:
            s.pop()
        span.append(i - s[-1] if s else i + 1)
        s.append(i)
    return span
```
`[100,80,60,70,60,75,85]` → `[1,1,1,2,1,4,6]`. **O(n).**

### Q11. Largest rectangle in a histogram
**Idea:** keep increasing heights. When a shorter bar arrives, the popped bar's widest rectangle is known.

```python
def largest_area(heights):
    h = heights + [0]                # forces the stack to empty
    s, best = [], 0
    for i in range(len(h)):
        while s and h[s[-1]] >= h[i]:
            height = h[s.pop()]
            width = i - s[-1] - 1 if s else i
            best = max(best, height * width)
        s.append(i)
    return best
```
`[2,1,5,6,2,3]` → `10`. **O(n).**

### Q12. Sort a stack using recursion

```python
def insert_sorted(s, x):
    if not s or s[-1] <= x:
        s.append(x)
        return
    t = s.pop()
    insert_sorted(s, x)
    s.append(t)

def sort_stack(s):
    if not s:
        return
    x = s.pop()
    sort_stack(s)
    insert_sorted(s, x)
```
The largest value ends on top. **O(n²) time, O(n) space.**

---

## Part D: Homework for interviews
1. Daily temperatures.
2. Asteroid collision.
3. Decode string, for example `3[a2[c]]`.
4. Evaluate Reverse Polish Notation with multi-digit numbers.
5. Longest valid parentheses.

## Interview tips
- State the brute force first, then improve it with a stack.
- Mention empty-stack checks without being asked.
- Give time and space complexity.
- Dry run one small input before saying you are done.