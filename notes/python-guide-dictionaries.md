# Python for Beginners: Dictionaries

A **dictionary** stores pairs of a **key** and a **value**. Use it when you want to look something up by name instead of by position, as you would with a list.

```python
pig = {"name": "Rosa", "weight_kg": 88, "vaccinated": True}
```

## Reading and changing values

Put the key in square brackets to read its value. Assigning to a key either changes its value or adds a new key:

```python
print(pig["name"])        # Rosa
pig["weight_kg"] = 90     # change an existing value
pig["breed"] = "Large White"   # add a new key
```

Use `get()` to read a key that might be missing. It returns `None` instead of raising an error, or a default you choose:

```python
print(pig.get("breed", "unknown"))
```

## Looping over a dictionary

A `for` loop over a dictionary gives you its keys. Use `items()` to get keys and values together:

```python
for key, value in pig.items():
    print(key, "=", value)
```

**Example**

```python
feed_kg = {"Rosa": 4.5, "Bruno": 5.0, "Mila": 4.2}
total = 0
for pig_name, kg in feed_kg.items():
    total = total + kg
print("Total feed:", total, "kg")
```

Output:

```
Total feed: 13.7 kg
```

Previous: [Lists](python-guide-lists.md)
