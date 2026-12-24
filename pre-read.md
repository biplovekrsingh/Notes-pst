# Pre-read: From Linked List to Stack

## What we already know
A linked list stores data in nodes, and each node points to the next one. It grows and shrinks easily, and we can insert or delete **anywhere**.

## Where that becomes a problem
Think of the **Undo** button in an editor. You type `A`, then `B`, then `C`. Undo must remove `C` first, then `B`, then `A`.

A linked list can store these actions, but:

| Problem with a plain linked list | Why it matters |
|---|---|
| Any node can be changed or removed | Someone can delete `A` before `C`, and the undo history breaks |
| Reaching a middle or last node takes O(n) | A careless design (adding and removing at the tail) becomes slow |
| Every programmer must manage pointers | More code, more bugs |
| The code does not show the intent | A reader cannot tell that "newest goes out first" is a rule |

## The idea: restrict the access
What if we allow insertion and removal at **one end only**?

```
   push          pop
      \          ^
       v        /
      |   C   |  <- top (newest)
      |   B   |
      |   A   |  <- bottom (oldest)
      +-------+
```

This is a **Stack**. It follows **LIFO: Last In, First Out**.

A stack is not a replacement for a linked list. It is a **rule** about how data is accessed, and it can be built *using* a linked list or an array. Giving up freedom gets us safety, simplicity and O(1) operations.

## Where you have already seen it
- A pile of plates: you take the top plate first.
- The browser **Back** button.
- Function calls: the function called last returns first.

## Think before class
1. You push 1, 2, 3, pop once, push 4, then pop twice. Which values come out, in order?
2. If you had a singly linked list, which end would you use as the top? Why?
3. How would you check that every `(` in an expression has a matching `)`?