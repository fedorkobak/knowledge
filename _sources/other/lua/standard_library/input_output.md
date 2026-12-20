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

# Input/Output

This section considers built-in `io` Lua library. This library enables interaction
with the system by allowing data to be read from and written to it.

## Read

The following functions are related:

- `file:read()`, `io.read` general functions for reading stream. As argument
  specify format:
  - 'a' for reading stream until EOF.
  - 'l' for reading next line.
  - 'L' for reading next lune but saving `\n` symbol.
  - 'n' for reading the number that can be parsed from the curren cursor position.
  - `number` to read specific number of bytes from stream.
- `file:lines` `io.lines` returns iterator that for each iteration returns next
  line of the stream. Iterates until EOF sign.

**Note** if reading from `stdin` you can produce EOF with 'ctrl-D' shortcut of
linux terminal.

### Number format

---

The following examples show the difference in behaviour for a specified number
of bytes and "n" format.

Writing to temp file some numbers:

```lua
file = io.tmpfile()
file:write('123 12 34')
```

The `file:read(5)` reads the next 5 symbols from the cusor, and return them as a
string:

```lua
file:seek('set')
bytes_read = file:read(5)
print(type(bytes_read), bytes_read)
```

<!-- md-runner-output:start -->
```text
string	123 1

```
<!-- md-runner-output:end -->

Reading the the same file with number format:

```lua
file:seek('set')
bytes_read = file:read('n')
print(type(bytes_read), bytes_read)
```

<!-- md-runner-output:start -->
```text
number	123

```
<!-- md-runner-output:end -->

Returns the value in number format.

## Write

The `fule:write(val1, [val2, ...])` is a method that publishes information to
a stream.

The `io.write` is shortcut for `io.input():write` - puts the information to the
current default stream.

---

The following examples how to print the values of a table to stdoutk, with each
element on new line.

```lua
print_it = {'value1', 'value2', 'value3'}
for _, v in ipairs(print_it) do
    io.write(v, '\n')
end
```

<!-- md-runner-output:start -->
```text
value1
value2
value3

```
<!-- md-runner-output:end -->

## Standard streams

There are special objects that represent `stdout`, `stdin` and `stderr` of the
process that system allocated for the program `io.stdout`, `io.stding` and `io.stderr`.

---

The following cell writes to the `io.stdout` and `io.stderr`.

```lua
io.stdout:write('standard output\n')
io.stderr:write('error output\n')
```

<!-- md-runner-output:start -->
```text
error output
standard output

```
<!-- md-runner-output:end -->

The next shows that the `io.stdin` object is a standard lua file hundle:

```lua
print(io.stdin)
```

<!-- md-runner-output:start -->
```text
file (0x7a4efcc038e0)

```
<!-- md-runner-output:end -->

## Buffering

To optimize the file handles in Lua, buffering is supported. This allows
information to be stored in the program's runtime memory before being pushed
to the stream/file.

Two methods regularte the behaviour of the buffering in file handle:

- `flash` allows to publish all bufferent information.
- `setvbuf` method regulates the properties of the buffer.

---

Consider the example that shows how buffering works. The following code creates
the `write_file` and writes some information to it:

```lua
write_file = io.open('/tmp/some_file', 'w')
write_file:write('some input')
```

Attempting to read from this file immediately returns an empty output:

```lua
read_file = io.open('/tmp/some_file', 'r')
print(read_file:read('a'))
```

<!-- md-runner-output:start -->
```text


```
<!-- md-runner-output:end -->

This heppened because some of the output is held in the buffer rather than being
written to the file. The following example forces `write_file` handler to put information
from the buffer to destination file, and then reads information from the
`read_file` handler:

```lua
write_file:flush()
print(read_file:read('a'))

write_file:close()
read_file:close()
```

<!-- md-runner-output:start -->
```text
some input

```
<!-- md-runner-output:end -->

As the result the infromation 'written' earlier appers in the file.
