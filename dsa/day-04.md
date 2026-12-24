# Day 4 - Hashing (Dict and Set)

Date: 2026-12-24

## What you will learn today
- What hashing means, in simple words
- How to use a Python `dict` to store key → value pairs and look things up fast
- How to use a Python `set` to store unique items and check membership fast
- The counting pattern: how often does each item appear?
- The "have I seen this before?" pattern, which solves many interview problems

## The topic, explained

### The problem hashing solves

Imagine you have a list of 10,000 names and you want to check: "Is 'Hardik' in this list?" With a normal list, Python checks names one by one from the start. In the worst case it checks all 10,000. That is O(n) — the time grows with the size of the list (remember Day 1).

Hashing is a trick that lets Python jump almost directly to the item, without checking everything before it. That lookup takes O(1) average time — roughly the same small time whether there are 10 items or 10 million.

### Real-life analogy

Think of a big library. Without a system, finding one book means walking past every shelf. With a catalog, you look up the book's name and it tells you exactly which shelf to go to. Hashing is that catalog: the **key** (book name) points you straight to where the **value** (the book) is stored.

Under the hood, Python turns your key into a number (the "hash") and uses that number to decide where to store it. You never need to do this yourself — you just use `dict` and `set`, and Python does the hashing for you.

### Dict: key → value

A **dict** (dictionary) stores pairs. Each **key** is unique, and each key points to one **value**.

```python
ages = {"Hardik": 22, "Asha": 25}
print(ages["Hardik"])   # 22 — instant lookup by key
ages["Ravi"] = 30       # add a new pair
ages["Hardik"] = 23     # update an existing value (key stays unique)
```

Useful dict operations:

- `key in ages` → `True`/`False`, checks if a key exists. O(1) average.
- `ages.get("Meera", 0)` → returns the value, or `0` if the key is missing. This avoids an error when the key is not there.
- `ages.keys()`, `ages.values()`, `ages.items()` → loop over keys, values, or both.

Keys must be **hashable**, which in practice means: strings, numbers, and tuples work as keys; lists do not (because lists can change). Values can be anything.

### Set: unique items only

A **set** stores items with no duplicates and no values — just "is this thing in here or not?"

```python
seen = {1, 2, 3, 3, 2}
print(seen)        # {1, 2, 3} — duplicates removed automatically
print(2 in seen)   # True, O(1) average
seen.add(4)
```

Sets are perfect when you only care about presence, not extra information. Dicts are for when each key carries some data with it (like a count).

### Pattern 1: Counting frequency

"How many times does each item appear?" is one of the most common DSA questions, and a dict solves it in one pass:

```python
counts = {}
for x in [1, 2, 2, 3, 2]:
    counts[x] = counts.get(x, 0) + 1
print(counts)   # {1: 1, 2: 3, 3: 1}
```

`counts.get(x, 0)` means "the current count of x, or 0 if we have not seen it yet." Then we add 1. One loop, no searching — O(n) total instead of O(n²).

### Pattern 2: "Have I seen this before?"

Many problems become easy if, while scanning, you remember what you have already seen. A set (or dict) is that memory. For example, to check if any value appears twice, add each value to a set; if it is already there, you found a duplicate. You will use this idea again and again — two pointers, sliding window, and graph problems all build on it.

### When to use hashing, and when not to

Use a dict/set when you need fast lookup, counting, removing duplicates, or remembering what you have seen. Do **not** rely on it when you need items in sorted order (a set has no meaningful order), or when you need the smallest/largest item quickly — those need other tools you will meet later (sorting, heaps).

## Example with code

Problem: given a list of numbers and a target, find two numbers that add up to the target, and return their positions (indexes).

The slow way checks every pair: O(n²). The hashing way remembers each number we have seen, so for every new number we can instantly ask: "Have I already seen the partner I need?"

```python
def two_sum(nums, target):
    seen = {}                      # number -> its index
    for i, x in enumerate(nums):   # i = index, x = number
        need = target - x          # the partner that completes the pair
        if need in seen:           # have we seen that partner before?
            return [seen[need], i] # yes: return both indexes
        seen[x] = i                # no: remember this number for later
    return []                      # no pair found

print(two_sum([2, 7, 11, 15], 9))  # [0, 1] because 2 + 7 = 9
```

Walkthrough with `nums = [2, 7, 11, 15]`, `target = 9`:

1. `i=0, x=2`: need `9 - 2 = 7`. Is 7 in `seen`? No, `seen` is empty. Store `seen = {2: 0}`.
2. `i=1, x=7`: need `9 - 7 = 2`. Is 2 in `seen`? Yes, at index 0. Return `[0, 1]`. Done — we never even look at 11 and 15.

One pass through the list, and each check is O(1), so the whole thing is O(n).

## Complexity

- Dict/set lookup (`in`, `d[key]`, `d.get(key)`): O(1) average time. (In rare worst cases it can be slower, but for DSA problems we treat it as O(1).)
- Insert and delete: O(1) average.
- Building a dict/set from n items: O(n) time.
- Space: O(n) — you are storing up to n keys. Hashing trades extra memory for speed. That trade is usually worth it.

Compare: checking `x in some_list` is O(n), but `x in some_set` is O(1). That one change turns many O(n²) solutions into O(n).

## Common mistakes

1. **Using `d[key]` for a key that might not exist** — this crashes with a `KeyError`. Use `d.get(key, default)` or check `if key in d` first.
2. **Expecting a set to keep order** — sets do not promise any order. If order matters, keep a list too, or use a dict (Python dicts do remember insertion order).
3. **Using a list as a dict key** — `d[[1, 2]] = "x"` raises `TypeError: unhashable type: 'list'`. Use a tuple instead: `d[(1, 2)] = "x"`.

## Now solve these (45-60 minutes)

Try solving each problem yourself before opening the solutions. Write your code, test it on the sample, then check.

### Problem 1 (easy): Contains a duplicate?
Given a list of numbers, return `True` if any number appears at least twice, otherwise `False`.

- Input: `[1, 2, 3, 1]` → Output: `True`
- Input: `[1, 2, 3, 4]` → Output: `False`

<details><summary>Hint</summary>
Keep a set of numbers you have seen. If the current number is already in the set, you found a duplicate.
</details>

### Problem 2 (easy): First non-repeating character
Given a string, return the first character that appears exactly once. If every character repeats, return `""` (empty string).

- Input: `"aabbcdd"` → Output: `"c"`
- Input: `"aabb"` → Output: `""`

<details><summary>Hint</summary>
First pass: count every character with a dict. Second pass: walk the string again in order and return the first character whose count is 1.
</details>

### Problem 3 (medium): Group words by their letters
Given a list of words, group together words that use exactly the same letters (anagrams). Return a list of groups; order of groups does not matter.

- Input: `["eat", "tea", "tan", "ate", "nat", "bat"]`
- Output: `[["eat", "tea", "ate"], ["tan", "nat"], ["bat"]]`

<details><summary>Hint</summary>
Two anagrams have the same letters, so sorting a word's letters gives the same result for both: `"eat"` and `"tea"` both become `"aet"`. Use that sorted form as a dict key, and collect the original words in a list as the value.
</details>

<details><summary>Solution 1</summary>

```python
def contains_duplicate(nums):
    seen = set()
    for x in nums:
        if x in seen:
            return True
        seen.add(x)
    return False
```

Each check `x in seen` is O(1), so the whole scan is O(n) time and O(n) space. (A shorter version: `return len(set(nums)) != len(nums)` — if removing duplicates shrinks the list, there was a duplicate.)
</details>

<details><summary>Solution 2</summary>

```python
def first_unique(s):
    counts = {}
    for ch in s:
        counts[ch] = counts.get(ch, 0) + 1
    for ch in s:
        if counts[ch] == 1:
            return ch
    return ""
```

The first loop counts everything in O(n). The second loop respects the original order, so the first character with count 1 is the answer. Total O(n) time, O(n) space in the worst case.
</details>

<details><summary>Solution 3</summary>

```python
def group_anagrams(words):
    groups = {}
    for w in words:
        key = "".join(sorted(w))        # "eat" -> "aet", "tea" -> "aet"
        if key not in groups:
            groups[key] = []
        groups[key].append(w)
    return list(groups.values())
```

Anagrams share the same sorted-letters key, so the dict naturally collects them into one list. Sorting each word of length k costs O(k log k), so total time is O(n · k log k) for n words.
</details>

## Done when
- [ ] I can explain hashing in one sentence without looking
- [ ] I can count frequencies with `counts.get(x, 0) + 1` from memory
- [ ] I solved (or honestly attempted) all 3 problems before opening solutions
- [ ] I know why `x in a_set` is faster than `x in a_list`

## One-line summary
- Hashing (dict/set) remembers what you have seen so you can look anything up in O(1) instead of searching again and again.
