# Python for Beginners: Functions

A **function** is a named block of code you can run whenever you need it. You define it with `def`, and you run it by calling its name with parentheses.

```python
def greet():
    print("Good morning!")

greet()
```

## Parameters and return values

A function can take **parameters**, which are inputs, and it can send back a result with `return`:

```python
def total_weight(pigs, kg_each):
    return pigs * kg_each

print(total_weight(10, 95))
```

Output:

```
950
```

Variables created inside a function only exist while it runs. Use `return` to pass a value back out.

**Example**

```python
def feed_cost(bags, price_per_bag):
    return bags * price_per_bag

cost = feed_cost(4, 18.5)
print("Feed cost:", cost)
```

Output:

```
Feed cost: 74.0
```

Previous: [Loops](python-guide-loops.md) · Next: [Lists](python-guide-lists.md)
