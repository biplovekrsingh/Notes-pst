# Pre-read: From Array to Linked List

## What we already know
An array stores elements in **contiguous** memory, so we can reach any element by its index in O(1).

## Where that becomes a problem
Think of a **music playlist**. You keep adding songs, removing songs and slipping a new one into the middle.

| Problem with arrays | Why it matters |
|---|---|
| A static array has a fixed size | Too small and it overflows; too large and memory is wasted |
| Inserting in the middle or at the front is O(n) | Every later element must shift right |
| Deleting is O(n) | Every later element must shift left |
| Needs one continuous block of memory | A very large block may be hard to get |

Python's `list` is a **dynamic array**: it resizes by itself, but inserting or deleting at the front still shifts elements.

## The idea: link the pieces
Let each element live anywhere in memory and remember **where the next one is**.

```
head -> [A | *] -> [B | *] -> [C | None]
```

Inserting `X` between `A` and `B` only changes two links:

```
head -> [A | *] -> [X | *] -> [B | *] -> [C | None]
```

This is a **Linked List**.

## The trade-off
We give up direct index access: reaching the k-th element now takes O(k). Each node also needs extra memory for the link. Arrays are still better when we mostly read by index.

## Think before class
1. To insert at the front of an array of 1000 elements, how many elements move?
2. If you lose the `head` reference, what happens to the list?
3. How would you find the last node?