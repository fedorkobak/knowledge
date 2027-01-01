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

# Patterns

Lua offers its own language for patterns. Although it is highly inspired by the
POSIX implementation, it does not provide the same possibilities. It is simplier
and more minimalist, which corresponds to the sprit of Lua.

## Character classes

A character class is a section of the pattern that defines a group of symbols.

Built-in character classes are:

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
character classes inside square brackets. A character class defined in this
way is called a *char-set*.

There usage of the uppercase symbols in built-in character classes means the
complement of the corresponding class (all symbols that are not present in
the class).

---

The following example shows how to extract all substrings that have not numbers
characters (`%D` complement to the digits), exept 5.

```lua
pattern = '%-([%D5]+)%-'
str = '-hello-12345-5555-'

for s in str:gmatch(pattern) do
    print(s)
end
```

<!-- md-runner-output:start -->
```text
hello
5555

```
<!-- md-runner-output:end -->

This condition is satisfied through creating a custom character class that adds
the symbol `5` to `%D`.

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

## Modifiers

Modifiers specify how many times the preceding character class can occur in the
string being searched.

The table of the lua modifiers:

| Modifier | Number of occurrences | Matching behavior |
|---|---|---|
| `+` | One or more | Greedy |
| `*` | Zero or more | Greedy |
| `-` | Zero or more | Non-greedy |
| `?` | Zero or one | Greedy |

---

Consider the example that explains the idea of modifiers:

```lua
str = 'the pattern: to be processed'

print(str:gsub('%a', 'word'))
print(str:gsub('%a+', 'word'))
```

<!-- md-runner-output:start -->
```text
wordwordword wordwordwordwordwordwordword: wordword wordword wordwordwordwordwordwordwordwordword	23
word word: word word word	5

```
<!-- md-runner-output:end -->

The first `gsub` replaces each letter with `word`, while the second uses the `+`
modifier ot match one or more conscutive letters.

## Frontier

The frontier pattern matches an empty string (i.e. the position between
characters), where the previous symbol matches a specified char-set, but the
previous symbol does not.

The fronttier pattern is defined as follows: `%f[<char set>]`. This matches the
places in the string where the first symbol corresponds to the `<char set>` and
the second does not.

---

The following example shows the usage of the `%f[%d]` to detect the first place
where previous character is not digit and the next is:

```lua
str = 'w!o,r;d123'

ans = str:match('^.+%f[%d]')
print(ans)
```

<!-- md-runner-output:start -->
```text
w!o,r;d

```
<!-- md-runner-output:end -->

## Captures

The **captures** allow you to specify in patterns sections that corresond to some
sections of the subject strings.

The `string.match` and string `string.gmatch` functions would return multiple
values output. Each returned value corresponds to a capture in the pattern.

Also capture can be referenced within the pattern itself to match a subsequent
occurence of the same sequence of the characters in the subject string.

In `string.gsub`, captures can be referenced within the replacement string. Each
capture reference is replaced with the substring mached by the corresponding capture.

---

The following example shows how the fields of a Markdown table can be parced,
with each position between the `|` delimiters being capturated:

```lua
str = [[
|Minsk|Belarus|2M|
|Moskow|Russia|15M|
]]

lines = str:gmatch('|([^|]+)|([^|]+)|([^|]+)|\n')
for city, country, population in lines do
    print(city, country, population)
end
```

<!-- md-runner-output:start -->
```text
Minsk	Belarus	2M
Moskow	Russia	15M

```
<!-- md-runner-output:end -->
