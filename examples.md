# Stack: Class Examples

Each topic follows the order of the notes: **concept → problem → steps → code → dry run**.
All code is Python 3. Flowcharts are written in Mermaid (they render on GitHub and most Markdown viewers).

---

## Example 1: Basic operations (LIFO)
**Problem:** Push 10, 20, 30. Print and remove all elements.

**Steps**
1. Create an empty stack.
2. Push the values in order.
3. While the stack is not empty, print the top and pop.

```mermaid
flowchart TD
A(["Start with an empty stack"]) --> B["Push 10, 20, 30"]
B --> C{"Stack empty?"}
C -- No --> D["Pop and print the top"] --> C
C -- Yes --> E(["Stop"])
```

```python
s = []
s.append(10)
s.append(20)
s.append(30)
while s:
    print(s.pop(), end=" ")
```

**Output:** `30 20 10`

**Try it:** Why is the output in reverse order?

---

## Example 2: Stack using an array
**Problem:** Implement push and pop for capacity 3 and show overflow and underflow.

**Steps**
1. Set `top = -1`.
2. Push: check full, increase `top`, store.
3. Pop: check empty, read, decrease `top`.

```mermaid
flowchart TD
    A([push x]) --> B{top == CAP - 1?}
    B -- Yes --> C[Report overflow]
    B -- No --> D[top = top + 1]
    D --> E[arr of top = x]
```

```mermaid
flowchart TD
A(["pop()"]) --> B{"top == -1?"}
B -- Yes --> C["Report underflow"]
B -- No --> D["Read arr[top]"]
D --> E["top = top - 1"]
```

```python
CAP = 3
arr = [None] * CAP
top = -1

def push(x):
    global top
    if top == CAP - 1:
        print("Overflow")
        return
    top += 1
    arr[top] = x

def pop():
    global top
    if top == -1:
        print("Underflow")
        return
    print("Popped", arr[top])
    top -= 1

push(1); push(2); push(3)
push(4)                  # Overflow
pop(); pop(); pop()
pop()                    # Underflow
```

| Call | top after | Printed |
|---|---|---|
| push 1, 2, 3 | 2 | |
| push 4 | 2 | Overflow |
| pop × 3 | -1 | Popped 3, 2, 1 |
| pop | -1 | Underflow |

---

## Example 3: Stack using a linked list
**Problem:** Implement push and pop without any size limit.

**Steps**
1. Keep a pointer `head` (the top).
2. Push: the new node points to the old head; head moves to the new node.
3. Pop: read the head, then move head forward (Python frees the old node).

```
push(3):   head -> [2] -> [1]      becomes   head -> [3] -> [2] -> [1]
pop():     head -> [3] -> [2] -> [1]   becomes   head -> [2] -> [1]
```

```mermaid
flowchart TD
A(["pop()"]) --> B{"head is None?"}
B -- Yes --> C(["Print Underflow"])
B -- No --> D["Print head.data"]
D --> E["head = head.next"]
```

```python
class Node:
    def __init__(self, data, next=None):
        self.data = data
        self.next = next

head = None

def push(x):
    global head
    head = Node(x, head)

def pop():
    global head
    if head is None:
        print("Underflow")
        return
    print("Popped", head.data)
    head = head.next

push(1); push(2); push(3)
pop(); pop(); pop(); pop()
```

**Output:** Popped 3, Popped 2, Popped 1, Underflow

---

## Example 4: Reverse a string
**Problem:** Input `stack` → output `kcats`.

**Steps**
1. Push every character.
2. Pop all characters and append them to the answer.

```mermaid
flowchart TD
A(["Start"]) --> B["Push every character"]
B --> C{"Stack empty?"}
C -- No --> D["Pop and append to answer"] --> C
C -- Yes --> E(["Return answer"])
```

```python
def reverse_string(text):
    stack = list(text)          # push every character
    out = []
    while stack:
        out.append(stack.pop())
    return "".join(out)

print(reverse_string("stack"))
```

**Time:** O(n). **Space:** O(n).

---

## Example 5: Balanced brackets
**Problem:** Is `{[()]}` balanced? What about `([)]`?

**Steps**
1. For an opening bracket, push it.
2. For a closing bracket, the top must be its partner. If not, fail.
3. At the end the stack must be empty.

```mermaid
flowchart TD
    A([Start]) --> B{More characters?}
    B -- No --> C{Stack empty?}
    C -- Yes --> Y([Balanced])
    C -- No --> N([Not balanced])
    B -- Yes --> D{Opening bracket?}
    D -- Yes --> E[Push] --> B
    D -- No --> F{Top is matching opener?}
    F -- Yes --> G[Pop] --> B
    F -- No --> N
```

```python
def is_balanced(expr):
    pairs = {")": "(", "]": "[", "}": "{"}
    s = []
    for c in expr:
        if c in "([{":
            s.append(c)
        elif c in pairs:
            if not s or s.pop() != pairs[c]:
                return False
    return not s

print(is_balanced("{[()]}"), is_balanced("([)]"))
```

**Output:** `True False`

**Dry run of `([)]`**

| Char | Action | Stack |
|---|---|---|
| `(` | push | `(` |
| `[` | push | `( [` |
| `)` | top is `[`, mismatch | **fail** |

---

## Example 6: Infix to postfix
**Problem:** Convert `a+b*(c-d)` to postfix.

**Steps**
1. Operand → add to output.
2. `(` → push.
3. `)` → pop to output until `(`, then discard `(`.
4. Operator → first pop operators of higher precedence (or equal, if left associative), then push.
5. At the end, pop everything.

```mermaid
flowchart TD
    A([Read token]) --> B{Type?}
    B -- Operand --> C[Add to output]
    B -- "(" --> D[Push]
    B -- ")" --> E[Pop to output until opening bracket]
    B -- Operator --> F[Pop stronger operators, then push]
```

```python
PREC = {"^": 3, "*": 2, "/": 2, "+": 1, "-": 1}

def to_postfix(infix):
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

print(to_postfix("a+b*(c-d)"))
```

**Output:** `abcd-*+`

| Token | Stack | Output |
|---|---|---|
| a | | a |
| + | + | a |
| b | + | ab |
| * | + * | ab |
| ( | + * ( | ab |
| c | + * ( | abc |
| - | + * ( - | abc |
| d | + * ( - | abcd |
| ) | + * | abcd- |
| end | | abcd-*+ |

---

## Example 7: Evaluate a postfix expression
**Problem:** Evaluate `2 3 4 * + 5 -`.

**Steps**
1. Number → push.
2. Operator → pop `b`, pop `a`, push `a op b`.
3. The last value left is the answer.

This version assumes a valid expression with single-digit numbers and no division by zero.

```mermaid
flowchart TD
A(["Start"]) --> B{"More tokens?"}
B -- No --> Z(["Top is the answer"])
B -- Yes --> C{"Is it a number?"}
C -- Yes --> D["Push it"] --> B
C -- No --> E["Pop b, then pop a"]
E --> F["Push a op b"] --> B
```

```python
def evaluate(expr):
    s = []
    for c in expr:
        if c == " ":
            continue
        if c.isdigit():
            s.append(int(c))
            continue
        b = s.pop()
        a = s.pop()
        if c == "+":
            s.append(a + b)
        elif c == "-":
            s.append(a - b)
        elif c == "*":
            s.append(a * b)
        else:
            s.append(int(a / b))    # truncate toward zero
    return s[-1]

print(evaluate("234*+5-"))
```

**Output:** `9`

| Token | Stack |
|---|---|
| 2, 3, 4 | 2 3 4 |
| * | 2 12 |
| + | 14 |
| 5 | 14 5 |
| - | 9 |

---

## Example 8: Next greater element (monotonic stack)
**Problem:** For `[4, 5, 2, 25]`, find the next greater element on the right. Use -1 if none.

**Brute force:** check every element to the right, O(n²).

**Better idea:** keep indices that are still waiting for a greater value.

**Steps**
1. Visit elements left to right.
2. While the current value is greater than the value at the top index, that index has its answer. Pop it.
3. Push the current index.

```mermaid
flowchart TD
A(["Start, all answers are -1"]) --> B{"More elements?"}
B -- No --> Z(["Return answers"])
B -- Yes --> C{"Stack not empty and current > value at top index?"}
C -- Yes --> D["Pop index, its answer is current"] --> C
C -- No --> E["Push current index"] --> B
```

```python
def next_greater(a):
    ans = [-1] * len(a)
    s = []                          # indices
    for i, value in enumerate(a):
        while s and value > a[s[-1]]:
            ans[s.pop()] = value
        s.append(i)
    return ans

print(*next_greater([4, 5, 2, 25]))
```

**Output:** `5 25 25 -1`

| i | value | Popped | Stack (values) |
|---|---|---|---|
| 0 | 4 | | 4 |
| 1 | 5 | 4 → 5 | 5 |
| 2 | 2 | | 5 2 |
| 3 | 25 | 2 → 25, 5 → 25 | 25 |

**Time:** O(n). **Space:** O(n).

---

## Example 9: Function calls use a stack
**Problem:** Trace `factorial(3)`.

```mermaid
flowchart TD
A(["factorial(n)"]) --> B{"n <= 1?"}
B -- Yes --> C(["Return 1"])
B -- No --> D["Call factorial(n - 1): a new frame is pushed"]
D --> E["Frame returns and is popped"]
E --> F(["Return n * result"])
```

```python
def factorial(n):
    if n <= 1:
        return 1
    return n * factorial(n - 1)

print(factorial(3))
```

```
Calls push frames          Returns pop frames
| f(1) |  <- top           f(1) returns 1
| f(2) |                   f(2) returns 2 * 1 = 2
| f(3) |                   f(3) returns 3 * 2 = 6
```

---

## Practice after class
1. Implement two stacks in one array.
2. Check for redundant brackets in `((a+b))`.
3. Convert `(a+b)*(c+d)` to postfix by hand, then verify with code.
4. Find the next **smaller** element.