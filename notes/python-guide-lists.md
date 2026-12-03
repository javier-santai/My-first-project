# Python for Beginners: Lists

A **list** stores several values in one variable, in order. You write it with square brackets and commas.

```pythonvbnm
pigs = ["Rosa", "Bruno", "Mila"]
weights = [88, 92, 95]
```

## Reading and changing items

Items are numbered from `0`, so the first item is at index `0`:

```python
print(pigs[0])   # Rosa
pigs[1] = "Tomas"
```

Use `append()` to add an item to the end, and `len()` to count items:

```python
pigs.append("Ona")
print(len(pigs))   # 4
```

## Looping over a list

A `for` loop is the usual way to go through every item:

```python
for name in pigs:
    print(name)
```

**Example**

```python
weights = [88, 92, 95]
total = 0
for w in weights:
    total = total + w
print("Average weight:", total / len(weights))
```

Output:

```
Average weight: 91.66666666666667
```

Previous: [Functions](python-guide-functions.md)
