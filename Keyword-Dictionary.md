# `::`
Used in several contexts to separate bound variables from the body of the definition.

## Related
* [`exists`](#exists)
* [`forall`](#forall)
* [`map`](#map)
* [`set`](#set)

# `?`
Indicates if a value is of a specific type, returning `true` if so. `?` is as a quasi-optional indicator:
* For datatypes, it can be used to determine if the datatype is a specific value type.
* For classes and traits, it means the type can be the class/trait _or_ `null`. 

## Examples
```dafny
datatype AorB = A | B
var example := A;
assert example.A?;

class C {}
var cls1: C  := new C();
var cls2: C? := null;
```
## Related
* [`class`](#class)
* [`datatype`](#datatype)
* [`trait`](#trait)

# `datatype`
Creates a new datatype. It is used to create enums and record/struct types and cannot be `null`.

## Examples
```dafny
datatype NumberRecord = NumberRecord(intField: int, strField: string)
var threeRecord := NumberRecord(3, "three");
```
## Links
* [Reference Manual](https://dafny-lang.github.io/dafny/DafnyRef/DafnyRef#181-inductive-datatypes)

# `exists`
## Links
* * [Dafny Power Users: Comprehensions](http://leino.science/papers/krml267.html#sec-proof-features)

# `forall`
`forall` evaluates an expression for each value provided.

## Examples
## Related
## Links
* [Reference Manual](https://dafny-lang.github.io/dafny/DafnyRef/DafnyRef#sec-forall-statement)
* [Dafny Power Users: Comprehensions](http://leino.science/papers/krml267.html#sec-proof-features)

# `map`
Defines a mapping (ie hashmap, dictionary, etc).

## Examples
## Related
## Links
* [Reference Manual](https://dafny-lang.github.io/dafny/DafnyRef/DafnyRef#sec-map-comprehension-expression)
* [Dafny Power Users: Comprehensions](http://leino.science/papers/krml267.html#sec-sets-and-maps)

# `set`
Defines a set.

## Examples
## Related
## Links
* [Dafny Power Users: Comprehensions](http://leino.science/papers/krml267.html#sec-sets-and-maps)