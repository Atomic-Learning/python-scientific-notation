In Python, we can define floats in scientific notation using the letter `e` or `E` to represent the exponent. Either is fine and both work the same, although using the lowercase `e` is more common.

 For example, the number $1.23 \times 10^{4}$ can be written as `1.23e4`{.python} in Python. Numbers created in this way are standard floats, and can be used in calculations just like any other float:

```py-cell
x = 1.23e4
print(x)

y = 5.67e-3
print(y)

print(x + y)
```

This notation is a compact and readable way to represent larger or smaller floats in Python, as the magnitude of the float is immediately clear from the exponent.

# Outputs

If a float is particularly small, Python may automatically display it in scientific notation as well. For example:

```py-cell
z = 0.00000000000000123
print(z)
```