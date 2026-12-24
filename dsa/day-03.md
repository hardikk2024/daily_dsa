# Day 3 - Strings

Date: 2026-12-23

> This is the Day 3 lesson in sequence: Day 1 Big-O, Day 2 Arrays and Lists, Day 3 Strings. It is ready to learn from now, and ready to push to `dsa/day-03.md` once GitHub approval is available.

## What you will learn today
- What a string is, and how it is like an array of characters
- Indexing, slicing, and looping over characters
- Why strings are immutable in Python, and what that costs
- The string methods you will actually use in DSA problems
- How to build a new string efficiently with a list + `join`

## The topic, explained

### A string is a row of characters

A **string** is text: a sequence of characters in order. Like the list from Day 2, each character has an index starting at 0.

```python
word = "python"
#       p y t h o n
# index 0 1 2 3 4 5

print(word[0])    # p
print(word[-1])   # n  (last character)
print(len(word))  # 6
```

Reading one character by index is O(1), exactly like a list.

### Slicing: taking a piece

Slicing works the same way as lists: `word[start:stop]` gives characters from `start` up to, but **not including**, `stop`.

```python
word = "python"
print(word[0:3])   # pyt
print(word[2:])    # thon
print(word[:2])    # py
print(word[::-1])  # nohtyp  (reversed)
```

That last one, `[::-1]`, is the quickest way to reverse a string in Python. Remember it — palindrome problems love it.

### The big difference from lists: strings cannot be changed

Lists are **mutable** — you can do `marks[1] = 88`. Strings are **immutable** — this fails:

```python
word = "python"
word[0] = "P"   # TypeError: 'str' object does not support item assignment
```

To "change" a string, you build a **new** one:

```python
word = "python"
word = "P" + word[1:]
print(word)   # Python
```

This matters for complexity. Every time you do `s = s + "x"` in a loop, Python copies the whole string to make the new one. Doing that n times can cost O(n²) total — fine for short text, painful for long text.

### Building strings the fast way

When you need to build a string piece by piece, collect the pieces in a list, then `join` them once at the end:

```python
letters = []
for ch in "hello world":
    if ch != " ":
        letters.append(ch)

result = "".join(letters)
print(result)   # helloworld
```

Appending to a list is O(1), and `join` touches each character once, so the whole thing is O(n). This pattern — **list first, join at the end** — is one you will use constantly.

### Looping over characters

```python
word = "dsa"

for ch in word:
    print(ch)          # d, s, a

for i, ch in enumerate(word):
    print(i, ch)       # 0 d, 1 s, 2 a
```

Use the first when you only need characters, `enumerate` when you also need positions.

### Methods worth knowing

```python
s = "  Hello DSA  "

print(s.strip())        # "Hello DSA"   (remove spaces at both ends)
print(s.lower())        # "  hello dsa  "
print(s.upper())        # "  HELLO DSA  "
print("a,b,c".split(","))   # ['a', 'b', 'c']
print("-".join(["a", "b"])) # "a-b"
print("banana".count("a"))  # 3
print("banana".find("n"))   # 2  (first index, or -1 if absent)
print("dsa" in "learn dsa daily")  # True
```

Two warnings:
- `in`, `count`, and `find` each scan the string, so they are O(n), not free.
- `split` turns a string into a list of words — very handy when a problem gives you a sentence.

### Comparing strings

`==` compares character by character. Comparing two strings of length n can cost O(n) in the worst case, which surprises people who treat it as instant.

## Example with code

**Problem:** Count the vowels in a string.

```python
def count_vowels(s):
    vowels = "aeiou"
    count = 0
    for ch in s.lower():
        if ch in vowels:
            count += 1
    return count

print(count_vowels("Data Structures"))  # 5
```

Walkthrough: lowercasing first means `"A"` and `"a"` are treated the same. Then we look at each character once and add 1 whenever it is a vowel. One pass, no extra storage beyond a counter.

## Complexity

| Operation | Cost | Why |
|---|---|---|
| `s[i]` read one character | O(1) | Direct index, like a list |
| `len(s)` | O(1) | Python stores the length |
| Slice `s[a:b]` | O(k) | Copies the k characters taken |
| `x in s`, `s.count(x)`, `s.find(x)` | O(n) | May scan the whole string |
| `s1 + s2` | O(n + m) | Builds a brand-new string |
| `s == t` | O(n) worst case | Compares character by character |
| `"".join(list_of_pieces)` | O(total length) | One pass over all pieces |

## Common mistakes

1. **Trying to change a character in place.** `s[0] = "P"` always fails. Build a new string, or convert to a list first: `chars = list(s)`, change `chars[0]`, then `"".join(chars)`.
2. **Forgetting slice stop is exclusive.** `"python"[0:3]` is `"pyt"`, not `"pyth"`.
3. **Building with `+` inside a long loop.** It copies the string every time. Use a list + `join`.
4. **Case sensitivity.** `"A" == "a"` is `False`. Normalise with `.lower()` when the problem treats them as equal.
5. **Index out of range on the last character.** Valid indexes are `0` to `len(s) - 1`. Looping with `range(len(s) + 1)` is a classic crash.

## Now solve these (45-60 minutes)

### Problem 1 (Easy) — Reverse a string without `[::-1]`
Write `reverse_string(s)` that returns the reversed string using a loop and a list + `join`.

<details>
<summary>Hint</summary>
Loop over the characters and build the answer backwards, or collect characters in a list and join them in reverse order.
</details>

### Problem 2 (Easy) — Is it a palindrome?
Write `is_palindrome(s)` that returns `True` if the string reads the same forwards and backwards, ignoring case and spaces. `"Race car"` should return `True`.

<details>
<summary>Hint</summary>
First clean the string: lower it, remove spaces. Then compare it with its reverse.
</details>

### Problem 3 (Medium) — Most frequent character
Write `most_frequent(s)` that returns the character that appears most often (ignore spaces). If there is a tie, return any one of the tied characters.

<details>
<summary>Hint</summary>
Count first, decide second. A dictionary mapping character → count makes the counting one pass; then scan the dictionary for the biggest count. Dictionaries get their own lesson soon — try it here first.
</details>

### Solutions — open only after trying

<details>
<summary>Solutions</summary>

```python
def reverse_string(s):
    chars = []
    for i in range(len(s) - 1, -1, -1):
        chars.append(s[i])
    return "".join(chars)


def is_palindrome(s):
    cleaned = s.lower().replace(" ", "")
    return cleaned == cleaned[::-1]


def most_frequent(s):
    counts = {}
    for ch in s:
        if ch == " ":
            continue
        counts[ch] = counts.get(ch, 0) + 1

    best_char = None
    best_count = 0
    for ch, c in counts.items():
        if c > best_count:
            best_char = ch
            best_count = c
    return best_char
```

All three are O(n) time. `reverse_string` and `most_frequent` use O(n) extra space; `is_palindrome` uses O(n) for the cleaned copy.

</details>

## Done when
- You can explain why `s[0] = "P"` fails but `marks[0] = 88` works
- You can reverse a string two ways and say which is clearer
- You solved at least Problems 1 and 2 without opening the solutions

## One-line summary
A string is an immutable row of characters: reading by index is O(1), changing means building a new one, and list + `join` is how you build efficiently.
