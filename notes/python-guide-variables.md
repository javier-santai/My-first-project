# Python for Beginners: Variables

A **variable** is a name that refers to a value. You create one by writing the name, an equals sign, and the value.

```python
name = "Ada"
age = 36
weight_kg = 91.5
is_farmer = True
```

Python figures out the type of each value for you. The common basic types are:

- **str**: text, in quotes (`"pig"`)
- **int**: whole numbers (`12`)
- **float**: numbers with a decimal point (`91.5`)
- **bool**: `True` or `False`

You can change what a variable refers to at any time:

```python
pigs = 10
pigs = pigs + 2   # pigs is now 12
```

Rules for names: use letters, numbers and underscores, don't start with a number, and use lowercase words separated by underscores (`pig_count`, not `Pig Count`).

**Example**

```python
farm = "Lithuanian pig farm"
pig_count = 40
pig_count = pig_count + 3
print(farm, "has", pig_count, "pigs")
```

Output:

```
Lithuanian pig farm has 43 pigs
```

Next: [Loops](python-guide-loops.md)
