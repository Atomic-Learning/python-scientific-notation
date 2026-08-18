In Python, we can define numbers in scientific notation using the letter 'e' or 'E' to represent the exponent. For example, the number $1.23 \times 10^{4}$ can be written as `1.23e4`{.python} in Python. Numbers created in this way are floats, and can be used in calculations just like any other float:

```py-cell
x = 1.23e4
print(x)

y = 5.67e-3
print(y)

print(x + y)
```