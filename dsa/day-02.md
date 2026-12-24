# Day 2 - Arrays and Lists

Date: 2026-12-22

## What you will learn today
- What an array is, and how Python's `list` works as one
- How to read, change, add, and remove items using an index
- Why some list operations are fast (O(1)) and others are slow (O(n))
- The basic loop patterns you will use in almost every DSA problem
- How to solve simple array problems in one pass, without extra memory

## The topic, explained

### What is an array?

An **array** is a collection of items stored in a row, one after another, in memory. Each item has a position number called an **index**. In Python (and almost every language), indexing starts at **0**, not 1.

Think of a row of lockers in a school corridor. The lockers are numbered 0, 1, 2, 3, ... Each locker holds one thing. If someone says "open locker 2", you walk straight to it — you do not need to check lockers 0 and 1 first. That is the superpower of an array: **jumping directly to any position is instant.**

In Python, the everyday array is called a **list**. You create one with square brackets:

```python
marks = [72, 85, 90, 64, 78]
#        ^   ^   ^   ^   ^
# index: 0   1   2   3   4
```

Here `marks[0]` is `72`, `marks[2]` is `90`, and `marks[4]` is `78`. The length is `len(marks)`, which is `5`. Notice the last index is always `len(marks) - 1`, because counting started at 0.

Python lists are flexible: one list can hold numbers, strings, or even other lists. In classic DSA, an array usually holds one type of data, but the ideas — index, order, direct access — are exactly the same.

### Reading and changing items

Reading by index is instant, no matter how big the list is:

```python
print(marks[1])   # 85
marks[1] = 88     # change the value at index 1
print(marks)      # [72, 88, 90, 64, 78]
```

Python also lets you count from the end with negative indexes: `marks[-1]` is the last item (`78`), and `marks[-2]` is the second last (`64`). This is handy, but remember it is just a shortcut — `marks[-1]` means `marks[len(marks) - 1]`.

If you ask for an index that does not exist, Python stops with an `IndexError`. For example, `marks[5]` fails because the valid indexes are only 0 to 4. This is one of the most common beginner errors, and we will come back to it below.

### Adding and removing items: where it gets interesting

Because items sit in a row, *where* you add or remove matters a lot.

**At the end — fast.** `append` adds an item after the last one. Nothing else has to move, so it is O(1) (constant time, from Day 1).

```python
marks.append(95)
print(marks)   # [72, 88, 90, 64, 78, 95]
```

Removing from the end with `pop()` is also O(1).

**At the beginning or middle — slow.** If you insert a new item at index 0, every existing item must shift one position to the right to make room. With 5 items that is 5 moves; with a million items, a million moves. That is O(n) — the work grows with the size of the list.

```python
marks.insert(0, 50)   # everything shifts right: O(n)
marks.pop(0)          # everything shifts left: O(n)
```

Back to the lockers: adding a locker at the end of the corridor is easy. Adding one at the *start* means physically moving every locker down the corridor. Same idea.

So the rule of thumb: **grow and shrink lists at the end whenever you can.** If a problem keeps forcing you to add/remove at the front, a different data structure (a queue or deque — coming in a later lesson) is usually the right tool.

### Looping over a list

Most array problems are solved by looking at each item once. There are two common styles:

```python
# Style 1: when you only need the values
for mark in marks:
    print(mark)

# Style 2: when you also need the position
for i in range(len(marks)):
    print(i, marks[i])

# Style 3: value and position together (cleanest)
for i, mark in enumerate(marks):
    print(i, mark)
```

Use Style 1 by default. Use `enumerate` when the index matters (for example, "return the position of the largest number"). Reach for `range(len(...))` when you need to look at neighbours, like comparing `marks[i]` with `marks[i + 1]`.

### Slicing: taking a piece of the list

A **slice** copies a part of the list: `marks[start:stop]` gives items from `start` up to — but **not including** — `stop`.

```python
print(marks[1:4])   # items at indexes 1, 2, 3
print(marks[:3])    # first three items
print(marks[3:])    # from index 3 to the end
print(marks[::-1])  # the whole list, reversed (a copy)
```

Slicing makes a **copy**, so changing the slice does not change the original. Copying k items takes O(k) time — fine for small pieces, but avoid slicing inside a loop over a big list, or an O(n) solution can quietly become O(n²).

### Searching: is this value in the list?

```python
print(90 in marks)        # True
print(marks.index(90))    # 2  (first position where 90 appears)
```

Behind the scenes, Python checks items one by one from the start, so searching is O(n). There is no shortcut in an unsorted list — you cannot know 90 is missing until you have checked everything. (Later lessons fix this two ways: sorting + binary search, and hashing with a `set`.)

### When to use a list, and when not to

Use a list when:
- Order matters (first, second, third...)
- You need to jump to a position by index
- You mostly add/remove at the end
- You plan to loop through everything

Think twice when:
- You constantly insert/delete at the front or middle (O(n) shifting each time)
- You keep asking "have I seen this value before?" — a `set` answers that in O(1) (hashing lesson, coming soon)
- You need items looked up by a name/key rather than a position — that is a `dict`

## Example with code

Problem: given a list of marks, find the highest mark and the position where it first appears — in a single pass, without using `max()`.

```python
marks = [72, 88, 90, 64, 90, 78]

best_value = marks[0]   # best mark seen so far
best_index = 0          # where we saw it

for i in range(1, len(marks)):      # start at 1; index 0 is already our best
    if marks[i] > best_value:       # strictly greater, so ties keep the first
        best_value = marks[i]
        best_index = i

print(best_value, best_index)       # 90 2
```

Walkthrough, step by step:

1. Before the loop: best is `72` at index `0`.
2. `i = 1`: `marks[1]` is `88`, which is greater than `72`, so best becomes `88` at index `1`.
3. `i = 2`: `marks[2]` is `90`, greater than `88`, so best becomes `90` at index `2`.
4. `i = 3`: `marks[3]` is `64`, not greater. Nothing changes.
5. `i = 4`: `marks[4]` is `90`, but it is not *strictly* greater than `90`, so best stays at index `2` — the first occurrence. That is why we used `>` and not `>=`.
6. `i = 5`: `marks[5]` is `78`, not greater. Loop ends.

Result: `90 2`. We looked at each item once, so this is O(n) time, and we only stored two extra variables, so O(1) extra space. This "track the best so far while scanning once" pattern is one of the most useful in all of DSA — you will see it again and again.

One catch: this code assumes the list is not empty. If `marks` were `[]`, then `marks[0]` would raise an `IndexError`. In real code, check `if not marks:` first and decide what to return.

## Complexity

For a list of length n:

- Read or change by index, `marks[i]`: **O(1)** — jump straight there
- `len(marks)`: **O(1)** — Python remembers the length
- `append(x)` / `pop()` at the end: **O(1)** — nothing shifts
- `insert(0, x)` / `pop(0)` at the front: **O(n)** — everything shifts
- Insert/delete in the middle: **O(n)** in the worst case
- Search with `in` or `.index()`: **O(n)** — check one by one
- Slicing k items: **O(k)** time and O(k) space for the copy
- Looping over the whole list once: **O(n)** time, O(1) extra space if you only keep a few variables

## Common mistakes

1. **Off-by-one errors.** The last valid index is `len(marks) - 1`, not `len(marks)`. Writing `for i in range(len(marks) + 1)` or reading `marks[i + 1]` on the last item causes an `IndexError`. When you compare neighbours, loop only up to `len(marks) - 1`: `for i in range(len(marks) - 1)`.
2. **Modifying a list while looping over it.** Removing items inside a `for mark in marks:` loop makes Python skip items, because everything shifts left under the loop. Instead, build a new list with the items you want to keep, or loop over a copy with `marks[:]`.
3. **Forgetting that slicing and `sorted()` copy, but `.sort()` changes in place.** `marks.sort()` rearranges `marks` itself and returns `None`; `sorted(marks)` returns a new sorted list and leaves `marks` alone. Writing `marks = marks.sort()` replaces your list with `None` — a classic bug.

## Now solve these (45-60 minutes)

Try each problem yourself before opening the hint, and only open the solution after a real attempt. Write your code, run it on the sample, and also test one edge case (empty list, single item, or all items the same).

### Problem 1 (Easy) — Sum and average
Write a function `sum_and_average(nums)` that returns a tuple `(total, average)` for a list of numbers. If the list is empty, return `(0, 0)`. Do it with a loop first; then check your answer using Python's built-in `sum()`.

Sample input: `[10, 20, 30, 40]`
Sample output: `(100, 25.0)`

<details><summary>Hint</summary>
Keep a running `total` starting at 0 and add each number to it. The average is `total / len(nums)` — but guard against dividing by zero when the list is empty.
</details>

### Problem 2 (Easy) — Count how many are above a target
Write a function `count_above(nums, target)` that returns how many numbers in the list are strictly greater than `target`.

Sample input: `nums = [72, 88, 90, 64, 78]`, `target = 80`
Sample output: `2`

<details><summary>Hint</summary>
This is the "scan once and keep a counter" pattern from today's example. Start `count = 0`, and add 1 each time `num > target`.
</details>

### Problem 3 (Medium) — Move all zeros to the end
Write a function `move_zeros(nums)` that returns a new list where all the zeros are at the end, and the non-zero numbers keep their original order. Do not change the original list.

Sample input: `[0, 5, 0, 3, 8, 0, 1]`
Sample output: `[5, 3, 8, 1, 0, 0, 0]`

<details><summary>Hint</summary>
Make one pass and collect the non-zero numbers into a new list. Count the zeros as you go (or compare lengths at the end), then append that many zeros. One pass, O(n) time.
</details>

### Solutions — open only after trying

<details><summary>Solution 1</summary>

```python
def sum_and_average(nums):
    if not nums:            # empty list: avoid dividing by zero
        return (0, 0)
    total = 0
    for num in nums:
        total += num
    return (total, total / len(nums))

print(sum_and_average([10, 20, 30, 40]))  # (100, 25.0)
print(sum_and_average([]))                # (0, 0)
```

Why it works: one pass adds every number into `total`, so time is O(n). We store only `total`, so extra space is O(1). The empty check comes first so `len(nums)` is never 0 when we divide.
</details>

<details><summary>Solution 2</summary>

```python
def count_above(nums, target):
    count = 0
    for num in nums:
        if num > target:
            count += 1
    return count

print(count_above([72, 88, 90, 64, 78], 80))  # 2
```

Why it works: every number is checked exactly once, so O(n) time and O(1) extra space. "Strictly greater" means `>` — a number equal to the target is not counted.
</details>

<details><summary>Solution 3</summary>

```python
def move_zeros(nums):
    result = []
    zero_count = 0
    for num in nums:
        if num == 0:
            zero_count += 1
        else:
            result.append(num)       # non-zeros keep their order
    result.extend([0] * zero_count)  # all zeros go at the end
    return result

print(move_zeros([0, 5, 0, 3, 8, 0, 1]))  # [5, 3, 8, 1, 0, 0, 0]
```

Why it works: a single pass separates non-zeros from zeros while preserving order, then the zeros are added back at the end. Time is O(n); the new list is O(n) space, which is expected since we must not modify the original. Notice we used `append` at the end — the fast O(1) operation from today's lesson — instead of inserting at the front.
</details>

## Done when
- [ ] I can explain why `marks[2]` is O(1) but `marks.insert(0, x)` is O(n)
- [ ] I know the last index of a list is `len(nums) - 1`, and what `nums[-1]` means
- [ ] I can loop with values, with `range(len(...))`, and with `enumerate`, and I know when to use each
- [ ] I solved all 3 problems (or honestly tried each one before opening the solution)
- [ ] I tested at least one edge case, like an empty list

## One-line summary
- A list is a row of items you can jump into instantly by index — fast at the end, slow to shift at the front, and most problems are solved by scanning it once while remembering a little extra information.
