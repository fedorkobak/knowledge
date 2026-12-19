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

The next shows that the `io.stdin` object is a standard lua file hundler:

```lua
print(io.stdin)
```

<!-- md-runner-output:start -->
```text
file (0x7a4efcc038e0)

```
<!-- md-runner-output:end -->

## Buffering

To optimize the file handlers in Lua, buffering is supported. This allows
information to be stored in the program's runtime memory before being pushed
to the stream/file.

Two methods regularte the behaviour of the buffering in file hanler:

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
