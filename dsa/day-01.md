# Day 1 - Big-O and Complexity Basics

Date: 2026-12-21

## What you will learn today

- What Big-O notation means, in simple words
- How to measure how fast an algorithm is when the input gets bigger
- The most common complexities: O(1), O(log n), O(n), O(n log n), O(n²)
- How to find the time complexity of a loop and of nested loops
- What space complexity means

## The topic, explained

### First, what is an algorithm?

An algorithm is just a step-by-step method to solve a problem. For example, "look at every number in a list and remember the biggest one" is an algorithm to find the maximum.

The same problem can have many algorithms. One can be fast, another can be slow. In DSA, we don't only want code that works — we want code that works **fast**, even when the input is huge (like 1 lakh or 10 lakh items).

### What is Big-O?

Big-O is a way to describe **how the running time of your code grows when the input size grows**.

- The letter **n** means the size of the input. If your list has 100 items, n = 100. If it has 10,000 items, n = 10,000.
- Big-O does not measure exact seconds. Your laptop and my laptop have different speeds, so seconds are not a fair measure. Instead, Big-O counts roughly **how many steps** your code takes as n grows.

Think of it like this: you have to find a name in a notebook.

- **Checking page by page** from the start: if the notebook has double the pages, your work roughly doubles. This is **O(n)**.
- **Opening the exact page directly** because you know the page number: same work whether the notebook is small or big. This is **O(1)**.
- **Comparing every name with every other name**: double the names means roughly 4 times the work. This is **O(n²)** — this grows very fast and becomes slow quickly.

### The common complexities, from fastest to slowest

| Complexity | Name | Simple meaning | Example |
|---|---|---|---|
| O(1) | Constant | Same time, no matter the input size | Getting `arr[0]`, checking if a number is even |
| O(log n) | Logarithmic | Input keeps getting cut in half | Binary search |
| O(n) | Linear | Work grows in proportion to input | One loop over a list |
| O(n log n) | Linearithmic | A bit more than linear | Good sorting algorithms like merge sort |
| O(n²) | Quadratic | Work grows with the square of input | A loop inside a loop over the same list |
| O(2ⁿ) | Exponential | Work doubles with each extra item | Trying every possible subset (very slow) |

To feel the difference, imagine n = 1,000:

- O(1) → about 1 step
- O(log n) → about 10 steps
- O(n) → about 1,000 steps
- O(n log n) → about 10,000 steps
- O(n²) → about 1,000,000 steps

That is why complexity matters. An O(n²) solution can feel fine for 100 items and become painfully slow for 10,000 items.

### Rules for finding Big-O

**Rule 1: Drop constants.**
If your code takes 3n steps, we still write O(n). If it takes 500 steps always, we write O(1). We only care about the growth pattern, not the exact number.

**Rule 2: Keep only the biggest term.**
If your code takes n² + n steps, we write O(n²), because when n becomes large, n² is so much bigger than n that n hardly matters.

**Rule 3: One loop over n items = O(n).**

```python
for x in arr:      # runs n times
    print(x)
```

**Rule 4: A loop inside a loop = multiply.**
If the outer loop runs n times and the inner loop also runs n times, total steps = n × n = **O(n²)**.

**Rule 5: Steps one after another = add, then keep the biggest.**
A loop of n, followed by another loop of n, is n + n = 2n → O(n) after dropping the constant.

**Rule 6: Cutting the input in half each step = O(log n).**
This is what binary search does (you will learn it in a later lesson).

### What is space complexity?

Space complexity measures **how much extra memory** your code uses as n grows.

- Using just a few variables, no matter the input size → **O(1)** space.
- Creating a new list that copies all n items → **O(n)** space.

When we say "complexity" without specifying, we usually mean time complexity. In interviews, be ready to state both.

### When does this matter?

Every DSA topic you learn next — arrays, hashing, trees, graphs, dynamic programming — is really about one question: *can we solve this problem in fewer steps?* Big-O is the language you will use to compare solutions and explain why yours is good.

## Example with code

Let's find the maximum number in a list, and analyze it.

```python
def find_max(arr):
    biggest = arr[0]        # step 1: remember the first number
    for x in arr:           # this loop runs n times
        if x > biggest:     # one comparison per item
            biggest = x     # update when we find a bigger number
    return biggest

print(find_max([3, 7, 2, 9, 4]))   # output: 9
```

Step-by-step with `[3, 7, 2, 9, 4]`:

1. `biggest` starts as 3.
2. x = 3 → not bigger than 3, no change.
3. x = 7 → bigger, so `biggest = 7`.
4. x = 2 → not bigger, no change.
5. x = 9 → bigger, so `biggest = 9`.
6. x = 4 → not bigger, no change.
7. Return 9.

**Time complexity: O(n)** — the loop visits each of the n items exactly once. If the list doubles in size, the work doubles.

**Space complexity: O(1)** — we only use one extra variable, `biggest`, no matter how big the list is.

Now compare with a slower way — checking every pair to see if any number is bigger than all others:

```python
def find_max_slow(arr):
    for x in arr:            # outer loop: n times
        is_biggest = True
        for y in arr:        # inner loop: n times, for each x
            if y > x:
                is_biggest = False
        if is_biggest:
            return x
```

This also returns the correct answer, but it is **O(n²)**. For n = 10,000, the first version does about 10,000 steps; this version does about 100,000,000 steps. Same answer, very different speed. This is exactly the kind of improvement DSA teaches you to find.

## Complexity

- O(1) — constant: best, time does not grow with input
- O(log n) — logarithmic: very fast, input halves each step
- O(n) — linear: one pass over the input
- O(n log n) — typical for good sorting
- O(n²) — nested loops; acceptable for small n, slow for large n
- Always state both time and space complexity when you can

## Common mistakes

- **Thinking Big-O measures seconds.** It measures growth of steps as n grows. A "slow" computer running O(n) code will still beat a "fast" computer running O(n²) code when n is large enough.
- **Keeping constants and small terms.** Writing O(2n + 5) is wrong style — simplify to O(n). Writing O(n² + n) should simplify to O(n²).
- **Forgetting hidden loops.** Some Python operations loop internally. For example, `x in some_list` checks items one by one, so it is O(n), not O(1). Later, with sets and dicts, you will see lookups that really are O(1) on average.
- **Only thinking about the best case.** Big-O usually describes the worst case — how bad it can get. Plan for the worst case.

## Now solve these (45-60 minutes)

Try to solve each problem yourself before opening the hint or solution. Write your code, test it with the sample input, and write the time and space complexity of your solution.

### Problem 1 (Easy) — Sum and average

Write a function `sum_and_average(arr)` that returns the sum of all numbers and their average.

- Input: `[10, 20, 30, 40]`
- Output: `(100, 25.0)`
- Also state your time and space complexity.

<details>
<summary>Hint</summary>

One loop can add every number to a total. The average is total divided by the count of numbers. Watch out for an empty list.
</details>

### Problem 2 (Easy-Medium) — Find the complexity

For each code snippet, write the time complexity and one line explaining why.

```python
# A
for i in range(n):
    print(i)

# B
for i in range(n):
    for j in range(n):
        print(i, j)

# C
i = n
while i > 1:
    i = i // 2
    print(i)

# D
for i in range(n):
    print(i)
for j in range(n):
    print(j)
```

<details>
<summary>Hint</summary>

Count how many times the innermost line runs as n grows. For C, ask: how many times can you halve n before reaching 1?
</details>

### Problem 3 (Medium) — Check for duplicates, two ways

Write a function `has_duplicate(arr)` that returns `True` if any number appears more than once, otherwise `False`.

- Input: `[1, 2, 3, 2]` → Output: `True`
- Input: `[1, 2, 3, 4]` → Output: `False`

First solve it with nested loops. Then solve it again using a Python `set`. Compare the time complexity of both versions.

<details>
<summary>Hint</summary>

Nested-loop version: compare every pair. Set version: walk through the list once, and keep a set of numbers you have already seen. If the current number is already in the set, you found a duplicate. Checking membership in a set is O(1) on average.
</details>

### Solutions — open only after trying

<details>
<summary>Solution 1</summary>

```python
def sum_and_average(arr):
    if not arr:
        return (0, 0.0)
    total = 0
    for x in arr:
        total += x
    return (total, total / len(arr))

print(sum_and_average([10, 20, 30, 40]))  # (100, 25.0)
```

Time: O(n) — one pass over the list. Space: O(1) — only the `total` variable.
</details>

<details>
<summary>Solution 2</summary>

- A: O(n) — the loop runs n times.
- B: O(n²) — outer loop n times, inner loop n times each, so n × n total.
- C: O(log n) — i is halved every step, so it reaches 1 after about log₂(n) steps.
- D: O(n) — two separate loops give n + n = 2n steps, and we drop the constant 2.
</details>

<details>
<summary>Solution 3</summary>

```python
# Version 1: nested loops — O(n²) time, O(1) space
def has_duplicate_slow(arr):
    for i in range(len(arr)):
        for j in range(i + 1, len(arr)):
            if arr[i] == arr[j]:
                return True
    return False

# Version 2: using a set — O(n) time, O(n) space
def has_duplicate(arr):
    seen = set()
    for x in arr:
        if x in seen:
            return True
        seen.add(x)
    return False

print(has_duplicate([1, 2, 3, 2]))  # True
print(has_duplicate([1, 2, 3, 4]))  # False
```

The set version is much faster for large lists because set lookup is O(1) on average. The trade-off is extra memory for the set: O(n) space. Trading space for time is a very common DSA idea — you will see it again on Day 4 (hashing).
</details>

## Done when

- [ ] I can explain Big-O in my own words without looking
- [ ] I can order O(1), O(log n), O(n), O(n log n), O(n²) from fastest to slowest
- [ ] I solved Problem 1 and stated its complexity
- [ ] I answered all four parts of Problem 2 correctly
- [ ] I wrote both versions of Problem 3 and can explain why the set version is faster

## One-line summary

Big-O describes how your code's steps grow as the input grows — aim for the slowest growth you can achieve.
