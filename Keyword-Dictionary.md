# `->`
Indicates a _total function_. The base form for a function type. It does not permit the functions to have `requires` or `reads` clauses as part of the function definition.

## Related
* [`-->`](#-->)
* [`~>`](#~>)

# Links
* [AST Source](https://github.com/dafny-lang/dafny/blob/ebd37a868b74263f8e96a4762b11cb2a0b2298e2/Source/Dafny/AST/DafnyAst.cs#L2488-L2490)

# `-->`
Indicates a _partial function_. This is similar to a _total function_ but allows `requires` clauses as part of the function definition.

## Related
* [`->`](#->)
* [`~>`](#~>)

# Links
* [AST Source](https://github.com/dafny-lang/dafny/blob/ebd37a868b74263f8e96a4762b11cb2a0b2298e2/Source/Dafny/AST/DafnyAst.cs#L2488-L2490)

# `:-`
The _elephant operator_. This is used as a short-circuiting exception/error/option operator.
It indicates that the left side will have a value upon completion _or_ the operator will return
from the current scope with an exception/error/failure state. This can be used with multiple returns as well.
This operator will work as intended when the first of the multiple returns is a supporting type.

In practice, this can be used much like an exception.

```dafny
method GetInt() returns (ret: Result<int, string>) {
    // ...
}

method GetNumbers() returns (ret: Result<int, string>, y: float, z: string) {
    // ...
}

method Caller() returns (result: Result<bool, string>) {
    var intValue :- GetInt();
    var intValue, floatValue, stringValue :- GetNumbers();
    
    return Success(intValue == floatValue);
}
```

## Links
* [Reference Manual](https://dafny-lang.github.io/dafny/DafnyRef/DafnyRef#sec-update-failure)

# `::`
Used in several contexts to separate bound variables from the body of the definition.

## Related
* [`exists`](#exists)
* [`forall`](#forall)
* [`map`](#map)
* [`set`](#set)

# `:opaque`
Opaque is an attribute that can be attached to a function to indicate to the verifier to not try and peek inside, but rather take its specification at face value.

# `?`
`?` is as a quasi-optional indicator:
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

# `~>`
Indicates an _any function_. This is similar to the _total_ and _partial functions_ but allows both `requires` and `reads` clauses as part of the function definition.

## Related
* [`->`](#->)
* [`-->`](#-->)

# Links
* [AST Source](https://github.com/dafny-lang/dafny/blob/ebd37a868b74263f8e96a4762b11cb2a0b2298e2/Source/Dafny/AST/DafnyAst.cs#L2488-L2490)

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