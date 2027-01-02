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
# Tables

The table is the only datastructure available in lua. You are supposed to use
it to build all kind of abstractions, from sequences to inherited classes.

As tables can represent different data structures, it is important not to get
confused by the **terminology**:

- **list**: is a set of of elements represented with numeric indices inside table.
- **sequence**: is subset of list with indices from $1$ to $n$ and each $i$-th
  elemnt doesn't take value `nil` (not a hole).

## Sequences

The set of elements with positive integer indices from 1 to given n without holes
is called - sequence. In lua sequences have a lot of usefull properties which
are considered in this section.

- Methods of the [table](https://luadocs.com/docs/functions/table) package dedicated for the processing sequences:
  - `table.insert`: to add the element.
  - `table.remove`: to remove the element.
  - `table.move`: to move elements from the given range to the specified
    possition (in any table).
- `#<table_name>`: to get the length of list elements in table.
- `iparis`: function iterates only over list elements

Check more in the [corresponding page](tables/sequences.md).

## Copy table

To copy the table in lua there is no embeded functions. There are few trics that
partially complete this purpose:

---

The following code creates the `original` table that would be used as example:
```lua
original = {1, 2, [4] = 3, foo = 'bar'}
print(original)
new_reference = original
print(new_reference)
```

<!-- md-runner-output:start -->
```text
table: 0x57a128caf6d0
table: 0x57a128caf6d0

```
<!-- md-runner-output:end -->

Obviously the simple `=` operator doesn't creates a new table, this is another
referenced to the same object.

A good way to copy sequences is apply `table.unpack` method to the original table
and wrap the output in newly created table:

```lua
copy1 = {table.unpack(original)}
print(copy1)
print(table.unpack(copy1))
```

<!-- md-runner-output:start -->
```text
table: 0x57a128caf9f0
1	2

```
<!-- md-runner-output:end -->

The same idea could be implemented through have `table.move` function:

```lua
copy2 = table.move(original, 1, #original, 1, {})
print(copy2)
print(table.unpack(copy2))
```

<!-- md-runner-output:start -->
```text
table: 0x57a128cadda0
1	2

```
<!-- md-runner-output:end -->

## Methods

There is no such thing as a 'method' in lua. However, you can store functions in
the tables and pass the table itself to them as an argument.

Lua has a special operator for this: column `:`:

**Define the method** using syntax:

```lua
function table_name:method_name(param1, param2, param3)
...
end
```

The key feature of the method is that it automatically defines the `self`
parameter, which you can use in the function body.

In Lua's logic, it is formally still a function with an implicitly defined `self`
parameter. Therefore, if you call in the usual way using the `.` operator, you
must implicitly an argument for `self`. To simplify that `:` can be used to
assign to the method of the table:

```lua
val = table_name:method_name(arg1, arg2, arg3)
```

---

The following cell shows the table that has:

- `column_method` defined through `:` operator.
- `regular_functions` defined through `.` operator.

Both of them are trying to print the `self` object.

```lua
some_table = { value = 'the value' }

function some_table:column_method()
    if self then
        for i, v in pairs(self) do print(i, v) end
    else
        print('the self is nil')
    end
end

function some_table.regular_function()
    if self then
        for i, v in pairs(self) do print(i, v) end
    else
        print('the self is nil')
    end
end
```

First, assign to the `column_method` through `:`:

```lua
some_table:column_method()
```

<!-- md-runner-output:start -->
```text
column_method	function: 0x629463689d60
value	the value
regular_function	function: 0x629463681040

```
<!-- md-runner-output:end -->

This is the regular behaviour of the method. The `self` simply refers to the
`some_table` itself.

However, the same result could be achieved explicitly:

```lua
some_table.column_method(some_table)
```

<!-- md-runner-output:start -->
```text
column_method	function: 0x629463689d60
value	the value
regular_function	function: 0x629463681040

```
<!-- md-runner-output:end -->

And an attempt to call the `regular_function` through the `:` operator:

```lua
some_table:regular_function()
```

<!-- md-runner-output:start -->
```text
the self is nil

```
<!-- md-runner-output:end -->

Even though the function was called with the `:` operator, the `self` argument
cannot be accessed in the function body as it was not defined.

## Metatables/metamethods

Metatables allow you to define how a table behaves under sertain events: how
table would behave if some operator applied to it or some standard functions
expect object to have metatable.

You can create a special table that defines the methods with dedicated names
which determine the table's behaviour.

Use the `setmetatable(<arbitray_table>, <metatable>)` function to attach `<metatable>`
to the `<arbitrary_table>`. After that the `<arbitrary_table>` would behave according
to the rules specified in the `<metatable>`.

The basic metamethods:

| Metamethod   | Triggered by                         |
| ------------ | ------------------------------------ |
| `__index`    | `t[key]` when key is missing         |
| `__newindex` | `t[key] = value` when key is missing |
| `__add`      | `a + b`                              |
| `__sub`      | `a - b`                              |
| `__mul`      | `a * b`                              |
| `__div`      | `a / b`                              |
| `__mod`      | `a % b`                              |
| `__pow`      | `a ^ b`                              |
| `__unm`      | `-a`                                 |
| `__concat`   | `a .. b`                             |
| `__len`      | `#a`                                 |
| `__eq`       | `a == b`                             |
| `__lt`       | `a < b`                              |
| `__le`       | `a <= b`                             |
| `__call`     | `a(...)`                             |
| `__tostring` | `tostring(a)`                        |
| `__pairs`    | `pairs(a)`                           |
| `__ipairs`   | `ipairs(a)` (Lua 5.2 only)           |

Check description in the [corresponding section](https://www.lua.org/manual/5.5/manual.html#2.4) of the official documentation.

**Note** a metatable is not equivalent to a *class* in typical object-oriented
programming languages. A table with an attached metatable does not automatically
inherit the fields defined in that metatable. The metatable is a separate table
that can be accessed using the **`getmetable`** function.

---

Consider the basic properties of the metatable by simple example. The following
code defines the table which have `__tostring` metamethod defined in it:

```lua
mt = {}

function mt:__tostring(i)
    return 'hello'
end
```

Setting the `mt` as metatable for the new `table1`:

```lua
table1 = setmetatable({ 10, 20, 30 }, mt)
print(table1)
```

<!-- md-runner-output:start -->
```text
hello

```
<!-- md-runner-output:end -->

The text representation of the `table1` corresponds to the behaviour defined in
it's metatable.

Although table don't have corresponding method:

```lua
table1:__tostring()
```

<!-- md-runner-output:start -->
```text
[string "<md-runner>"]:1: attempt to call a nil value (method '__tostring')
stack traceback:
	[string "<md-runner>"]:1: in main chunk
	[C]: in global 'xpcall'
	(command line):37: in main chunk
	[C]: in ?

[error]
lua execution exited with status 1
```
<!-- md-runner-output:end -->

It can be accessed by obtaining the object's metatable and makind a direct call
to it:

```lua
val = getmetatable(table1):__tostring()
print(val)
```

<!-- md-runner-output:start -->
```text
hello

```
<!-- md-runner-output:end -->
