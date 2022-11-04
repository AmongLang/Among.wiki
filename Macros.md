Macro is a replacement-based mapping that transforms a set of data input to a certain value. Using macro can benefit users by improving code readability, eliminating redundant declarations and encapsulating structural elements.

# Defining Macro

You can define a macro using top level statement `macro`.

```
macro myMacro: My Macro!
```

A macro statement consists of three parts - `macro` keyword to start the statement, a **signature**(name), and a **value**. `:` is used to divide signature from value.

Similar to the name of named collections, the name of the macro must be one word.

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

Macro signature can have a type specified after the name. Each type represents type of the value macro targets.

```
macro myMacro: My Primitive Macro!
macro myMacro{}: My Object Macro!
macro myMacro[]: My List Macro!
macro myMacro(): My Operation Macro!
```

Each type of macro is used as below.

```
{
  m1: myMacro  // My Primitive Macro!
  m2: myMacro {}  // My Object Macro!
  m3: myMacro []  // My List Macro!
  m4: myMacro ()  // My Operation Macro!
}
```

If a value or name is quoted, it is excluded from macros.

```
{
  Macro: myMacro  // My Macro!
  Not Macro: "myMacro"  // myMacro
}
```

Macros are effective after they have been declared. As such, values before declaration is not affected by the macro.

```
myMacro  // myMacro
macro myMacro: My Macro!
myMacro  // My Macro!
```

Macro can be used inside other macro. Make sure the former is defined before the latter.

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
macro macroWithParameter(param): [ Macro, param ]

{
  M1: macroWithParameter(1)  // [ Macro, 1 ]
  M2: macroWithParameter(2)  // [ Macro, 2 ]
}
```

Primitive value identical to parameter name is considered a reference to the parameter. Quoted primitives are an exception; they cannot be parameter references.

```
macro m(p): [
  p
  \p
  "p"
]
```

* `p` is a valid parameter reference.
* `\p` is also a valid parameter reference.
* `"p"` is a literal value of `$p`.

Using the macro will yield these results.

```
m(Hello)
/*
[
  Hello
  Hello
  p
]
*/
```

Names of named collection can be a target for replacement. For collection names, a primitive value is expected. Same rules apply for referencing parameters.

```
macro obj(name): name {}

obj(ABC)  // ABC {}
obj({})  // Error!
```

Targeting property key as parameter reference is **not** supported. It might be implemented later, with possible expansion of macro functionality. But as of now, it is not possible to target and replace property keys.

```
macro m(key): { key: Value }
m(K)  // { key: Value }
```

## Optional Parameter

An optional parameter defines a fallback option for unspecified parameter. Normally, when one of more parameter is unspecified, it produces an error.

```
macro word(name, singular = true): Word {
  Name: name
  Singular: singular
}

word(hat)  // singular = true
word(shirt)  // singular = true
word(pants, false)  // singular = false
word(shoes, false)  // singular = false
```

## Parameter Rules

All the examples for macro parameter has been using Operations, but it does not mean parameter is only available for Operation macros.

You can also use Objects or Lists to provide parameter to their respective type of macros. But, due to the difference between Objects and Lists, they have different rules around how does the parameter gets passed, what is valid and what is not, etc.

* For Objects, parameters are passed by name; like the example below.

  ```
  macro m{a, b, c}: Macro [a, b, c]
  m{
    a: A
    b: B
    c: C
  }
  ```

  As Object themselves are unordered, declaration order of the parameters do not affect the result.
* For Lists (and Operations), parameters are passed by index; like the example below.

  ```
  macro m[a, b, c]: Macro [a, b, c]
  m[A, B, C]  // First element gets passed to first parameter, second one goes to second parameter, and so on
  ```

  As Lists are ordered, changing declaration order can affect the result. Additionally, all optional parameters in the macro should be positioned at the end of the parameter list. Not doing so will produce an error.

  ```
  macro m[a=default, b]: Error!
  ```

## Macro Overloading

Macros can be "overloaded" based on parameters. Each macro type has distinct rule for overloading.

* For constant macros, since it lacks parameter, it is impossible to overload it. Attempting to re-define the macro with identical signature will overwrite preexisting macro and produce a warning.

  ```
  macro m: m1
  macro m: m2 // << Warning
  ```
* For object macros, overloading is done by number of matching parameters; meaning whenever an object matches macro signature, the macro containing the most match is applied.
  If there are two or more matches, it will produce an error. If none of the macros match the parameter, it will produce an error.

  ```
  macro m{a} : m1
  macro m{b} : m2

  m{a:1} // m1
  m{b:2} // m2
  // m{c:3} // Error!
  // m{a:1, b:2} // Error!

  macro m{a, b} : m3

  m{a:1, b:2} // m3
  ```

  Macro is overwritten when parameter of the new macro exactly matches the preexisting macro, ignoring default values.
  ```
  macro m{a} : m1
  macro m{a} : m2  // overwrites
  macro m{a = default} : m3  // overwrites
  ```
* For list/operation macros, similar to object macros, overloading is done by number of matching parameters.
  If there are two or more matches, it will produce an error. If none of the macros match the parameter, it will produce an error.
  ```
  macro m[a]: m1
  macro m[a, b]: m2

  m[1]  // m1
  m[1, 2]  // m2
  m[1, 2, unused]  // m2
  ```

  Macro is overwritten when number of both required/optional parameter matches the preexisting macro.
  ```
  macro m[a, b = default]: m1
  macro m[c, d = default]: m2  // overwrites
  macro m[e, f]: m3  // does not overwrite
  ```

# Un-defining

Removing the macro definition can be done by `undef` statement.

```
macro m(a): Macro [ a ]
m(a)  // Macro [ a ]
undef macro m()
m(a)  // m [ a ]
```

Note the lack of values and parameters - they are not a part of the signature.

Other types of macro can be un-defined by similar way.

```
undef macro m
undef macro m{}
undef macro m[]
```