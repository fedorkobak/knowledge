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

---
```lua
io.stdout:write('value')
```

<!-- md-runner-output:start -->
```text
value
```
<!-- md-runner-output:end -->

