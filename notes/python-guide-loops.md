# Python for Beginners: Loops

A **loop** repeats a block of code. Python has two main kinds: `for` loops and `while` loops.

## for loops

Use a `for` loop when you want to do something once for each item in a sequence, such as the numbers from `range()`:

```python
for i in range(3):
    print(i)
```

`range(3)` gives `0`, `1`, `2`. It stops before 3.

## while loops

Use a `while` loop when you want to keep going as long as a condition is true:

```python
count = 3
while count > 0:
    print(count)
    count = count - 1
```

Be careful: if the condition never becomes false, the loop never ends. Make sure something inside the loop changes the condition.

## Indentation matters

The indented lines belong to the loop. Use four spaces for each level.

**Example**

```python
feed_bags = 5
for day in range(1, 4):
    print("Day", day, "- feeding", feed_bags, "bags")
```

Output:

```
Day 1 - feeding 5 bags
Day 2 - feeding 5 bags
Day 3 - feeding 5 bags
```

Previous: [Variables](python-guide-variables.md) · Next: [Functions](python-guide-functions.md)
