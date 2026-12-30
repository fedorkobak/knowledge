# Patterns

Lua offers its own language for patterns. Although it is highly inspired by the
POSIX implementation, it does not provide the same possibilities. It is simplier
and more minimalist, which corresponds to the sprit of Lua.

## Character classes

A character class is a section of the pattern that defines a group of symbols.

The character classes are:

| Pattern | Description                        |
| ------- | ---------------------------------- |
| `.`     | All characters                     |
| `%a`    | Letters                            |
| `%c`    | Control characters                 |
| `%d`    | Digits                             |
| `%g`    | Printable characters except spaces |
| `%l`    | Lower-case letters                 |
| `%p`    | Punctuation characters             |
| `%s`    | Space characters                   |
| `%u`    | Upper-case letters                 |
| `%w`    | Alphanumeric characters            |
| `%x`    | Hexadecimal digits                 |

Custom character classes could be defined by counting characters and other
character classes inside square brackets.

## Escape character `%`

In lua patterns, the `%` character plays the role of an escape character. Any
character written after `%` changes its meaning within the pattern.

---

Consider the example of extracting all numbers follwed by the symbol `%` and
closed by the symbol `.`.

As both symbols have a special mening, to correct interpretation they have to be
escaped by the `%` symbol in the pattern:

```lua
str = 'value1 100%. value2 90%. value3 110%.'
for i in str:gmatch('%d+%%%.') do
    print(i)
end
```

<!-- md-runner-output:start -->
```text
100%.
90%.
110%.

```
<!-- md-runner-output:end -->

