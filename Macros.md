Macro is a replacement-based mapping that transforms a set of data input to certain value. Using macro can benefit users by improving code readability, eliminating redundant declarations and encapsulating structural elements to minimum.

# Defining Macro

You can define a macro using top level statement `macro`.

```
macro myMacro: My Macro!
```

Macro statement is consist of three parts - `macro` keyword to start the statement, a **signature**(name), and a **value**. `:` is used to divide signature from value.

Similar to the name of named collections, the name of the macro must consist of one word.

After defining the macro, you can use the macro by simply typing data identical to the signature.

```
{
  Macro: myMacro
}
```

Upon reading, it will be automatically transformed into the code below.

```
{
  Macro: My Macro!
}
```

Macro signature can have type specified along with the name. Doing so changes target for the macro to replace; see the example below.

```
macro myMacro: My Primitive Macro!
macro myMacro{}: My Object Macro!
macro myMacro[]: My List Macro!
macro myMacro(): My Operation Macro!
```

Each type of macro is used like example below.

```
{
  m1: myMacro  // My Primitive Macro!
  m2: myMacro {}  // My Object Macro!
  m3: myMacro []  // My List Macro!
  m4: myMacro ()  // My Operation Macro!
}
```

If a value or name is declared using quotation marks (`"` or `'`), it is excluded from macro search.

```
{
  Macro: myMacro  // My Macro!
  Not Macro: "myMacro"  // myMacro
}
```

Macro can be used inside other macro. Make sure the macro to be used is already defined.

```
macro m1: Macro
macro m2: Nested Macro [ m1 ]  // Nested Macro [ Macro ]
```

This doesn't mean macros can reference themselves.
```
macro nope: [ nope ]
[ nope ]  // [ [ nope ] ]
```

# Parameters

Not just being simple replacement, macro can accept value inputs and incorporate them into the output value. Value input for macro is called a **parameter**.

```
macro macroWithParameter(param): [ Macro, $param ]

{
  M1: macroWithParameter(1)  // [ Macro, 1 ]
  M2: macroWithParameter(2)  // [ Macro, 2 ]
}
```

Parameter reference inside macro value is done with prefix `$`. Example below shows some possible interactions with the prefix.

```
macro m(p): [
  p
  $p
  \$p
  $\p
  "$p"
  $"p"
  $missing
]
```

* `p` is a literal value of `p`.
* `$p` is a valid parameter reference.
* `\$p` doesn't start with `$`, so it's not a parameter reference.
* `$\p` both start with `$` and have literal value of `p`, so it is a valid parameter reference.
* Although it start with `$`, quoted values are exception to parameter refernce; `"$p"` is a literal value of `$p`.
* `$"p"` is a really confusing way of writing literal value of `$\"p\"`.
* `$missing` is a parameter reference, but since it's not mapped to any parameter, it is treated as a literal value of `$missing`.

Using the macro will yield these results.

```
m(Hello)
/*
[
  p
  Hello
  $p
  Hello
  $p
  $"p"
  $missing
]
*/
```

Names of named collection can be a target for replacement. For collection names, a primitive value is expected. Same rules apply for referencing parameters.

```
macro obj(name): $name {}

obj(ABC)  // ABC {}
```

Only one thing is not supported - that is, targeting property key as parameter reference. It might be implemented later, with possible expansion of macro functionality. But as of now, it is not possible to target and replace property keys.

```
macro m(key): { $key: Value }
m(K)  // { $key: Value }
```

## Optional Parameter

Optional parameter defines a fallback option for unspecified parameter. Normally, when the value is unspecified, it will produce an error.

```
macro word(name, singular = true): Word {
  Name: $name
  Singular: $singular
}

word(hat)  // singular = true
word(shirt)  // singular = true
word(pants, false)  // singular = true
word(shoes, false)  // singular = true
```

## Parameter Rules

All the examples for macro parameter has been using Operations, but it does not mean parameter is only available to Operations.

You can also use Objects or Lists to provide parameter to their respective type of macros. But, due to the difference between Objects and Lists, they have different rules around how does the parameter gets passed, what is valid and what is not, etc.

* For Objects, parameters are passed by name; like the example below.

  ```
  macro m{a, b, c}: Macro [$a, $b, $c]
  m{
    a: A
    b: B
    c: C
  }
  ```

  As Object themselves are unordered, declaration order of the parameters do not affect the result.
* For Lists (and Operations), parameters are passed by index; like the example below.

  ```
  macro m[a, b, c]: Macro [$a, $b, $c]
  m[A, B, C]  // First element gets passed to first parameter, second one goes to second parameter, and so on
  ```

  As Lists are ordered, changing declaration order can affect the result. Additionally, all optional parameters in the macro should be positioned at the end of the parameter list. Not doing so will produce an error.

  ```
  macro m[a=default, b]: Error!
  ```

## Macro Overloading?

As mentioned above, macro signature consist of name and type. It means it is impossible to "overload" the macro - one signature cannot have two or more macros associated.

# Re-defining and Un-defining

If macros are defined using `macro` statement, and previously defined macro with the same signature are present, the newly defined one will overwrite the other.

Just removing the macro definition is done by `undef` statement.

```
macro m(a): Macro [ $a ]
m(a)  // Macro [ a ]
undef macro m()
m(a)  // m [ a ]
```

Notice the lack of values and parameters - they are not a part of the signature.

Other types of macro can be un-defined by similar way.

```
undef macro m
undef macro m{}
undef macro m[]
```