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
# Functions

The functions in Lua are very similar to those in the other programming languages.
However, this page considers some features that could be a bit surprising.

## Variadic

To define a function that takes an optional number of elements specify the `...`
as the last argument. In the body of function refer to it using `...`. The values
could be unpacked or turned into the table.

Function that have `...` defined in the list of arguments called **variadic**.

---

The following cell shows examples of how variable arguments can be defined and
used inside a function:

```lua
function example_function(...)
    print(...)
    print({...})
    a, b = ...
    print(a, b)
end

example_function(10, 20, 'string literal')
```

<!-- md-runner-output:start -->
```text
10	20	string literal
table: 0x5c1911f41c80
10	20

```
<!-- md-runner-output:end -->

Here is an example of variable arguments being mixed with regular arguments:


```lua
function example_function(a, b, ...)
    print(a)
    print(b)
    print(...)
end

example_function(10, 20, 'some extra', 'second extra')
```

<!-- md-runner-output:start -->
```text
10
20
some extra	second extra

```
<!-- md-runner-output:end -->

## Default parameters

Lua **does not have** any special tools for defining the some arguments with
default values.

However, there is a common workaround: check the function table to see if there
are key-value pair exists and, it not, specify the default value.

---

The following cell defines the `default_param_examp` function, which demonstrates
how the default values are processed within the function:

```lua
function default_param_examp(opts)
    if opts.default == nil then
        opts.default = 10
    end
    return opts.obligatory + opts.default
end

out = default_param_examp { obligatory = 7 }
print(out)
```

<!-- md-runner-output:start -->
```text
17

```
<!-- md-runner-output:end -->

## Closures

**Closure** is a function together with local variables it captures from its
enclosing lexical scope.

This means that a function defined within a local scope will use the values of
variables, even after the scope has closed.

Closures are not a unique feature of Lua; for example Python supports them, too.

---

Consider the simpliest possible example of the closure:

```lua
do
    local value = 10
    function closure()
        value = value + 1
        print(value)
    end
end
```

The local variable `value` is defined in a separate scope. The `closure` is also
lexicaly defined inside this scope, but as the `local` keyword is not specified,
the closure is defined in the global scope.

The following code shows that attempt to access to the `value` will fail:

```lua
print(value)
```

<!-- md-runner-output:start -->
```text
nil

```
<!-- md-runner-output:end -->

However, the `closure` function is behaves as specified because it still contains
a reverence to that `value` defined in the same scope:

```lua
for i = 1, 5 do
    closure()
end
```

<!-- md-runner-output:start -->
```text
11
12
13
14
15

```
<!-- md-runner-output:end -->
