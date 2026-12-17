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

## Input/Otput

The `io` library provides facilities for working with streams. The stream is a
reference to a file within a program. You can create your own streams.

There are 3 standard streams: stdout, stderr and stdin. These refer to the file
the system created to interact with the process.

Check more in:

- Corresponding [io](https://luadocs.com/docs/functions/io) page of the docs.
- The specific [page](standard_library/input_output.md) page.

Important entities of the library:

- `file`: the special kind of object that represents a file descriptor, and
  allows to manipulate the associated stream. It have the set of methods that
  allows to manipulate with corresponding file.
- `io.open` creates a file handler.
- There is a convept of the current streams, and corresponding set of facilities
  to manipulate with them:
  - `io.input`, `io.output` depending on arguments allow different manipulations
  with current streams.
  - `io.read`, `io.write` shortcuts for reading/writing to the current stream.

---

Consider few examples that discover the ideas of the `io` library.

The following code creates the file and shows that it is a specific kind of object:

```lua
handler, err = io.open('/tmp/test_file', 'w')
print(handler)
```

<!-- md-runner-output:start -->
```text
file (0x605d0e0f2630)

```
<!-- md-runner-output:end -->

The `io.input` and `io.output` functions called without arguments return the
file descriptors for the current input and output streams.

```lua
print(io.input(), io.output())
```

<!-- md-runner-output:start -->
```text
file (0x791d680038e0)	file (0x791d680045c0)

```
<!-- md-runner-output:end -->

Which is the same kind of object as the file descriptor representing a regular file.

For example, writing to an object returned by the `io.output` will result in text
being printed:

```lua
io.output():write("hello")
```

<!-- md-runner-output:start -->
```text
hello
```
<!-- md-runner-output:end -->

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

### unpack

Unpack have a some tricks in behaviour and additional arguments to control them.

Check more on [`table.unpack`](https://luadocs.com/docs/functions/table/unpack).

By default, it only considers elements from a correct sequence (i.e. all values
with numerical keys from the first to the `nil` element).

The full syntax of the function is `table.unpack(table[, star, [end]])`. The
`start` and `end` parameters determine which indices from the table will be upacked.

---

The following code demonstrate which elements are ignored by the `table.upack`
by default:

```lua
local val = {1, 2, 3, [5] = 10, name = 'value'}
print(table.unpack(val))
```

<!-- md-runner-output:start -->
```text
1	2	3

```
<!-- md-runner-output:end -->

The specification of the range through `start`, `end` parameters, allows to select
which values will be considered by the function:

```lua
local val = {1, 2, 3, [5] = 10, name = 'value'}
print(table.unpack(val, 2))
print(table.unpack(val, 2, 5))
```

<!-- md-runner-output:start -->
```text
2	3
2	3	nil	10

```
<!-- md-runner-output:end -->

**Note** that the negative numerical undices are not considered by default, but
can be specified using the range parameters:

```lua
tab = {[-2] = 3, [-1] = 2, 1, 'two', [4] = nil}

print(table.unpack(tab))
print(table.unpack(tab, -2))
print(table.unpack(tab, -2, 4))
```

<!-- md-runner-output:start -->
```text
1	two
3	2	nil	1	two

```
<!-- md-runner-output:end -->
