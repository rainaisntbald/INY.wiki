This page covers the specification for INY's configuration format.

## Configuration and Entries

A configuration is the root section containing key/value entries. An empty configuration file is valid.

Configurations are stored as InyConfig, which is an extension of an InySection.

```
name: "Example"
enabled: true
attempts: 3
```

Bare keys match `[A-Za-z_][A-Za-z0-9_-]*`. Quoted keys and keys containing dots are not supported.

Duplicate keys throw an error when parsed and are not supported.

Entries must be separated by a line boundary. A `#` starts a comment through the end of its line. Indentation and comments do not affect structure.

```
enabled: true # inline comment
```

Leading whitespace is ignored. It may improve readability, but it does not affect how the configuration is parsed.

## Scalar Values

Scalar values are simple values that have a dedicated internal representation in INY. INY supports:
- Quoted strings
- Non-quoted strings
- Arbitrary-precision integers
- Arbitrary-precision decimals
- `true` and `false`
- `null`

```
quoted: "hello world"
bare: production
integer: 9000000000
decimal: 12.50
exponent: 1.25e3
enabled: true
optional: null
```

Quoted strings support escape characters and Unicode.

Integers and Decimals remain exact in the parsed model, and are converted when the value is retrieved. Any restriction on size is a Java type restriction, not imposed by Iny. You can use BigInteger and BigDecimal to maintain arbitrary-precision if necessary.

## Lists

Lists can be represented as both dashed lists and inline lists.

### Inline Lists

An inline list must start on the same line as the key and separator:

```
key: ["one", "two"] # Valid
key:
  ["one", "two"] # Invalid
```

However, inline lists can stretch over several lines after this:

```
key: [
  "one",
  "two"
] # Valid
```

Inline lists contain comma-separated values, which can be:
- Scalar values
- Sublists, dashed or inline
- Sections
- Factories, providers, or runnables.

Mixed-type lists are supported:

```
mixed_list: [
  1,
  "string",

  ["nested lists", ["very nested lists"]],

  - "dashed"
  - "list",

  {
    inner: "sections"
  },

  namespace:key("parameter")
]
```

Empty lists are supported:

```
empty_list: []
```

Trailing commas are not supported:

```
trailing: [
  "one",
  "two",
] # Not valid
```

### Dashed Lists

A dashed list begins after a key and line boundary. Every item uses a dash as the first non-whitespace token on its line:

```
dashed_list:
  - "first_value"
  - 2
```

Indentation is for visual purposes only. These items are supported:
- `- value` adds a scalar value
- `- namespace:key(args...)` adds a factory, provider, or runnable
- `- { ... }` adds a section
- `- [...]` adds a sublist value formatted as an inline list
- A stand alone `-` introduces a sublist formatted as a dashed list, though it does not support repeated nesting

An example of 2 equivalent nested dash lists:
```
list_one: # Parses as [[1, 2], [3, 4]]
  -
    - 1
    - 2
  -
    - 3
    - 4

list_two: # Also parses as [[1, 2], [3, 4]]
  -
  - 1
  - 2
  -
  - 3
  - 4
```

Nesting multiple times is not supported in dashed lists.

Empty lists are also not supported in dashed lists:

```
empty: # Invalid
  -
```

Lists that could be nested multiple times or may be empty should be formatted as [inline lists](#Inline-Lists).

## Sections

Subsections of the root section are defined using braces. The separator (":") before a section may be omitted.

All of these forms are valid and equivalent:
```
section_one {
  key: "value"
}
section_two: {
  key: "value"
}
section_three:
{
  key: "value"
}
```

Sections can be empty.
```
empty_section: {}
```

## Factories, Providers, and Runnables

A namespaced identifier followed by parentheses is a call, which is the format used by factories, providers, and runnables:

```
spawn: minecraft:location("world", 10, 64, -20)
```

Namespaces match `[a-z0-9][a-z0-9_.-]*`. The value after the colon is a lowercase path using letters, digits, `_`, `-`, `.`, or `/`; it cannot end in `/` or contain `//`.

Calls accept zero or more comma-separated values. Arguments may be scalars, `null`, sections, lists, or nested calls:

```
empty: example:empty()

nested: example:outer(
  example:inner(0, 64, 0),
  example:inner(20, 80, 20)
)

wrapped: example:wrapper({
  name: "inside"
})
```

Newlines may appear between arguments. Trailing commas are not supported.

A namespaced value is treated as a call only when a valid identifier is followed by `(`. Calls are parsed without calling the underlying factory, provider, or runnable, and are only resolved during runtime.

## Paths

Java lookups navigate nested sections with dotted paths:

```iny
server {
  limits {
    players: 100
  }
}
```

The `players` value above is addressed from the root as `server.limits.players`. Each path segment follows the same bare-key rule as file keys. Empty segments, surrounding whitespace, quoted segments, and escaped dots are not supported.

Dotted paths are an API feature, not key syntax: dots cannot appear inside an INY key.

## Structural line rules

A scalar must appear on the same line as its key and the colon separator

```iny
name: "example"
```

If a value begins on a later line, it must be structural: a braced section or a dash list:

```iny
settings:
  {
    enabled: true
  }

labels:
  - "one"
  - "two"
```

This rule prevents a missing scalar value from accidentally consuming the next key.

Both LF and CRLF line endings are accepted.

## Parsing

Parsing is fail-fast, and does not attempt to recover from an error.