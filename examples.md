# Stack: Class Examples

Each topic follows the order of the notes: **concept → problem → steps → code → dry run**.
All code is C++17. Flowcharts are written in Mermaid (they render on GitHub and most Markdown viewers).

Add these lines at the top of each program:

```cpp
#include <algorithm>
#include <cctype>
#include <iostream>
#include <stack>
#include <stdexcept>
#include <string>
#include <vector>
using namespace std;
```

---

## Example 1: Basic operations (LIFO)
**Problem:** Push 10, 20, 30. Print and remove all elements.

**Steps**
1. Create an empty stack.
2. Push the values in order.
3. While the stack is not empty, print the top and pop.

```cpp
int main() {
    stack<int> s;
    s.push(10);
    s.push(20);
    s.push(30);
    while (!s.empty()) {
        cout << s.top() << " ";
        s.pop();
    }
}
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
    A([push x]) --> B{top == CAP-1?}
    B -- Yes --> C[Report overflow]
    B -- No --> D[top = top + 1]
    D --> E[arr of top = x]
```

```cpp
const int CAP = 3;
int arr[CAP];
int topIdx = -1;

void push(int x) {
    if (topIdx == CAP - 1) { cout << "Overflow\n"; return; }
    arr[++topIdx] = x;
}
void pop() {
    if (topIdx == -1) { cout << "Underflow\n"; return; }
    cout << "Popped " << arr[topIdx--] << "\n";
}

int main() {
    push(1); push(2); push(3);
    push(4);                       // Overflow
    pop(); pop(); pop();
    pop();                         // Underflow
}
```

| Call | topIdx after | Printed |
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
3. Pop: save the head, move head forward, delete the saved node.

```
push(3):   head -> [2] -> [1]      becomes   head -> [3] -> [2] -> [1]
pop():     head -> [3] -> [2] -> [1]   becomes   head -> [2] -> [1]
```

```cpp
struct Node { int data; Node* next; };
Node* head = nullptr;

void push(int x) { head = new Node{x, head}; }

void pop() {
    if (!head) { cout << "Underflow\n"; return; }
    Node* old = head;
    cout << "Popped " << old->data << "\n";
    head = old->next;
    delete old;
}

int main() {
    push(1); push(2); push(3);
    pop(); pop(); pop(); pop();
}
```

**Output:** Popped 3, Popped 2, Popped 1, Underflow

---

## Example 4: Reverse a string
**Problem:** Input `stack` → output `kcats`.

**Steps**
1. Push every character.
2. Pop all characters and append them to the answer.

```cpp
string reverseString(const string& str) {
    stack<char> s;
    for (char c : str) s.push(c);
    string out;
    while (!s.empty()) { out += s.top(); s.pop(); }
    return out;
}

int main() { cout << reverseString("stack"); }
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

```cpp
bool isBalanced(const string& e) {
    stack<char> s;
    for (char c : e) {
        if (c == '(' || c == '[' || c == '{') s.push(c);
        else if (c == ')' || c == ']' || c == '}') {
            if (s.empty()) return false;
            char t = s.top(); s.pop();
            if ((c == ')' && t != '(') ||
                (c == ']' && t != '[') ||
                (c == '}' && t != '{')) return false;
        }
    }
    return s.empty();
}

int main() {
    cout << isBalanced("{[()]}") << " " << isBalanced("([)]");
}
```

**Output:** `1 0`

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

```cpp
int prec(char op) {
    if (op == '^') return 3;
    if (op == '*' || op == '/') return 2;
    if (op == '+' || op == '-') return 1;
    return 0;
}

string toPostfix(const string& in) {
    stack<char> s;
    string out;
    for (char c : in) {
        if (isalnum(static_cast<unsigned char>(c))) out += c;
        else if (c == '(') s.push(c);
        else if (c == ')') {
            while (!s.empty() && s.top() != '(') { out += s.top(); s.pop(); }
            if (!s.empty()) s.pop();
        } else if (prec(c) > 0) {
            while (!s.empty() && (prec(s.top()) > prec(c) ||
                   (prec(s.top()) == prec(c) && c != '^'))) {
                out += s.top(); s.pop();
            }
            s.push(c);
        }
    }
    while (!s.empty()) { out += s.top(); s.pop(); }
    return out;
}

int main() { cout << toPostfix("a+b*(c-d)"); }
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

```cpp
int evaluate(const string& exp) {
    stack<int> s;
    for (char c : exp) {
        if (c == ' ') continue;
        if (isdigit(static_cast<unsigned char>(c))) { s.push(c - '0'); continue; }
        int b = s.top(); s.pop();
        int a = s.top(); s.pop();
        if (c == '+') s.push(a + b);
        else if (c == '-') s.push(a - b);
        else if (c == '*') s.push(a * b);
        else s.push(a / b);
    }
    return s.top();
}

int main() { cout << evaluate("234*+5-"); }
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

```cpp
vector<int> nextGreater(const vector<int>& a) {
    vector<int> ans(a.size(), -1);
    stack<int> s;                       // indices
    for (int i = 0; i < (int)a.size(); ++i) {
        while (!s.empty() && a[i] > a[s.top()]) {
            ans[s.top()] = a[i];
            s.pop();
        }
        s.push(i);
    }
    return ans;
}

int main() {
    for (int x : nextGreater({4, 5, 2, 25})) cout << x << " ";
}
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

```cpp
int factorial(int n) {
    if (n <= 1) return 1;
    return n * factorial(n - 1);
}

int main() { cout << factorial(3); }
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