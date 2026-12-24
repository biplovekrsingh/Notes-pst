# Stack: Interview Questions

**About company tags:** tags come from GeeksforGeeks' public list of questions reported in product-company interviews (https://www.geeksforgeeks.org/recently-asked-interview-questions-in-product-based-companies/amp/). They are not confirmed by the companies. Questions without a tag are common practice questions, with no company claim.

All code is C++17 and assumes `<algorithm>`, `<cctype>`, `<sstream>`, `<stack>`, `<string>`, `<utility>`, `<vector>` and `using namespace std;`.

---

## Part A: Theory questions

**1. What is a stack?** A linear LIFO structure where insertion and deletion happen at one end.

**2. Stack vs queue?** Stack is LIFO with one end. Queue is FIFO with two ends.

**3. Overflow vs underflow?** Push on a full stack vs pop on an empty stack.

**4. Array or linked list?** Array: fast and compact, fixed size. Linked list: grows freely, extra pointer memory.

**5. Where does the system use a stack?** Function calls, local variables and return addresses.

**6. Why does `std::stack::pop()` return nothing?** It keeps removing and reading separate, which avoids losing an element if copying the returned value throws.

---

## Part B: Coding questions (asked at companies)

### Q1. Next Greater Element (MakeMyTrip)
Find the next greater value to the right of each element.

**Idea:** scan from right to left and keep a stack of candidates.

```cpp
vector<int> nge(const vector<int>& a) {
    vector<int> ans(a.size(), -1);
    stack<int> s;
    for (int i = (int)a.size() - 1; i >= 0; --i) {
        while (!s.empty() && s.top() <= a[i]) s.pop();
        if (!s.empty()) ans[i] = s.top();
        s.push(a[i]);
    }
    return ans;
}
```
`[1,3,2,4]` → `[3,4,4,-1]`. **O(n) time, O(n) space.**

### Q2. Clone a stack without an extra stack (Flipkart)
**Idea:** recursion holds the elements. It still uses O(n) call-stack space, so say this to the interviewer.

```cpp
void cloneStack(stack<int>& src, stack<int>& dst) {
    if (src.empty()) return;
    int x = src.top(); src.pop();
    cloneStack(src, dst);
    src.push(x);          // restore original
    dst.push(x);          // same order in copy
}
```
**O(n) time.** Follow-up: with a linked list stack, copy node by node while keeping a tail pointer.

### Q3. Infix to postfix (Microsoft)
**Idea:** operators wait in a stack until a weaker one arrives. See Examples.md, Example 6.

```cpp
int pr(char c) {
    return c == '^' ? 3 : (c == '*' || c == '/') ? 2 : (c == '+' || c == '-') ? 1 : 0;
}
string infixToPostfix(const string& in) {
    stack<char> s;
    string out;
    for (char c : in) {
        if (isalnum(static_cast<unsigned char>(c))) out += c;
        else if (c == '(') s.push(c);
        else if (c == ')') {
            while (!s.empty() && s.top() != '(') { out += s.top(); s.pop(); }
            if (!s.empty()) s.pop();
        } else if (pr(c)) {
            while (!s.empty() && (pr(s.top()) > pr(c) || (pr(s.top()) == pr(c) && c != '^'))) {
                out += s.top(); s.pop();
            }
            s.push(c);
        }
    }
    while (!s.empty()) { out += s.top(); s.pop(); }
    return out;
}
```
`(a+b)*c` → `ab+c*`. **O(n).**

### Q4. Remove K digits (Microsoft)
Remove `k` digits so that the number is as small as possible.

**Idea:** while the last kept digit is bigger than the current one, remove it.

```cpp
string removeKdigits(const string& num, int k) {
    string st;                              // used as a stack
    for (char d : num) {
        while (k > 0 && !st.empty() && st.back() > d) { st.pop_back(); --k; }
        st.push_back(d);
    }
    while (k > 0 && !st.empty()) { st.pop_back(); --k; }
    size_t p = st.find_first_not_of('0');
    return p == string::npos ? "0" : st.substr(p);
}
```
`"1432219", k=3` → `"1219"`. **O(n).**

### Q5. Restrictive Candy Crush (Goldman Sachs)
Repeatedly remove `k` adjacent equal characters.

**Idea:** store each character with its running count.

```cpp
string crush(const string& str, int k) {
    vector<pair<char, int>> st;
    for (char c : str) {
        if (!st.empty() && st.back().first == c) ++st.back().second;
        else st.push_back({c, 1});
        if (st.back().second == k) st.pop_back();
    }
    string out;
    for (auto& p : st) out.append(p.second, p.first);
    return out;
}
```
`"geeksforgeeks", k=2` → `"gksforgks"`. **O(n).**

### Q6. Reverse each word in a string (Microsoft)
**Idea:** push characters until a space, then pop them all.

```cpp
string reverseWords(const string& str) {
    stack<char> s;
    string out;
    auto flush = [&]() { while (!s.empty()) { out += s.top(); s.pop(); } };
    for (char c : str) {
        if (c == ' ') { flush(); out += ' '; }
        else s.push(c);
    }
    flush();
    return out;
}
```
`"I love DS"` → `"I evol SD"`. **O(n).**

---

## Part C: Must-practise questions (no company tag)

### Q7. Balanced brackets
See Examples.md, Example 5. **Watch for:** a closing bracket on an empty stack, and leftover openers at the end.

### Q8. Min stack: `getMin()` in O(1)
**Idea:** store each value with the minimum so far.

```cpp
class MinStack {
    stack<pair<int, int>> s;    // {value, min so far}
public:
    void push(int x) { s.push({x, s.empty() ? x : min(x, s.top().second)}); }
    void pop()       { if (!s.empty()) s.pop(); }
    int  top()    const { return s.top().first; }   // call only if not empty
    int  getMin() const { return s.top().second; }  // call only if not empty
};
```
**Follow-up:** can you do it with less extra space? (Keep a second stack of minimums only.)

### Q9. Queue using two stacks
**Idea:** move elements to the second stack only when it is empty.

```cpp
class MyQueue {
    stack<int> in, out;
    void shift() {
        if (out.empty())
            while (!in.empty()) { out.push(in.top()); in.pop(); }
    }
public:
    void enqueue(int x) { in.push(x); }
    bool dequeue(int& x) {
        shift();
        if (out.empty()) return false;
        x = out.top(); out.pop();
        return true;
    }
};
```
**Amortized O(1)**, because each element moves at most once.

### Q10. Stock span
For each day, count consecutive days up to today with price ≤ today's price.

```cpp
vector<int> stockSpan(const vector<int>& p) {
    vector<int> span(p.size());
    stack<int> s;
    for (int i = 0; i < (int)p.size(); ++i) {
        while (!s.empty() && p[s.top()] <= p[i]) s.pop();
        span[i] = s.empty() ? i + 1 : i - s.top();
        s.push(i);
    }
    return span;
}
```
`[100,80,60,70,60,75,85]` → `[1,1,1,2,1,4,6]`. **O(n).**

### Q11. Largest rectangle in a histogram
**Idea:** keep increasing heights. When a shorter bar arrives, the popped bar's widest rectangle is known.

```cpp
long long largestArea(vector<int> h) {
    h.push_back(0);                 // forces the stack to empty
    stack<int> s;
    long long best = 0;
    for (int i = 0; i < (int)h.size(); ++i) {
        while (!s.empty() && h[s.top()] >= h[i]) {
            int height = h[s.top()]; s.pop();
            int width = s.empty() ? i : i - s.top() - 1;
            best = max(best, 1LL * height * width);
        }
        s.push(i);
    }
    return best;
}
```
`[2,1,5,6,2,3]` → `10`. **O(n).**

### Q12. Sort a stack using recursion

```cpp
void insertSorted(stack<int>& s, int x) {
    if (s.empty() || s.top() <= x) { s.push(x); return; }
    int t = s.top(); s.pop();
    insertSorted(s, x);
    s.push(t);
}
void sortStack(stack<int>& s) {
    if (s.empty()) return;
    int x = s.top(); s.pop();
    sortStack(s);
    insertSorted(s, x);
}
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