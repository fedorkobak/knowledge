<!-- md-runner
{
  "executors": {
    "lua": {
      "module": "md_runner.executors.lua",
      "params": {
        "lua": "lua"
      }
    }
  }
}
-->

# Standard library

This page considers the facilities available in Lua standard library.

## pack/unpack

The `table.pack` function transforms the set of the arguments into a table.
The `table.unpack` converst the table to the sequence of the variables.

These two are important for the logic of the variadic functions:

- The `table.pack` allows create a table from the a set of arguments `...`.
- The `table.unpack` allows to pass the table elements as a sequence of arguments.

---

For example, compare the output of the `print` for a table passed and a table
transformed with `table.unpack`:

```lua
tab = {'one', 'two', 'three'}

print(tab)
print(table.unpack(tab))
```

<!-- md-runner-output:start -->
```text
table: 0x594ee8f78c00
one	two	three

```
<!-- md-runner-output:end -->
