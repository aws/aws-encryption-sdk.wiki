# `::`
Used to separate a quantifier from a definition.

####### Related
* [`exists`](#exists)
* [`forall`](#forall)
* [`map`](#map)
* [`set`](#set)

# `?`
Indicates if a value is of a specific type, returning `true` if so.

## Examples
```dafny
datatype AorB = A | B
var example := A;
assert example.A?;
```
## Related
* [`datatype`](#datatype)

# `datatype`
Creates a new datatype. It is used to create enums and record/struct types and cannot be `null`.

## Examples
```dafny
datatype NumberRecord = NumberRecord(intField: int, strField: string)
var threeRecord := NumberRecord(3, "three");
```
## Links
* [Reference Manual](https://dafny-lang.github.io/dafny/DafnyRef/DafnyRef#181-inductive-datatypes)

# `forall`
`forall` evaluates an expression for each value provided.

## Examples
## Related
## Links
* [Reference Manual](https://dafny-lang.github.io/dafny/DafnyRef/DafnyRef#sec-forall-statement)

# `map`
Defines a mapping (ie hashmap, dictionary, etc).

## Examples
## Related
## Links
* [Reference Manual](https://dafny-lang.github.io/dafny/DafnyRef/DafnyRef#sec-map-comprehension-expression)

# `set`
Defines a set.

## Examples
## Related
## Links