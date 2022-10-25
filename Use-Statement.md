`use` statement allows importing external definition to current source, allowing end users to easily import desired functionality with one statement. It can be used to:
* Import code-defined definitions, like Among Default Library
* Import scripts written by users

Implementation of `use` statement could vary between projects, and it is provider's responsibility to document behavior of the details.

# `use` Statement
Code below shows example of `use` statement.
```
use among
```

`use` statement requires one value, matching after `use` keyword to end of the line or before next comma(`,`). The value can be quoted or not. The value should be primitive.

quoted or not, the value is the same.
```
use among
use "among"
```

# Behavior on Importing
Code below shows an actual definition being imported and used.

```
// we assume this environment enables us to import user-written scripts with simple filename.
// file a.among
macro a: Hello!

// file b.among
use a

( a )  // "Hello!"
```

`use` statement imports only the definitions - macros and operators. Any values defined in imported script will be ignored.

```
// file a.among
macro a: Hello!

( a )

// file b.among
use a

( a, a )
```

Two files will have values equal to following code.
```
// file a.among
Hello!

// file b.among
[ Hello!, Hello! ]
```

If the environment cannot resolve any definition associated with the value, it will produce an error.
```
use nonexistent  // Error!
```

# `use public`
`use` statement, by default, does not include imported definition to its own definition. It means all the definitions imported inside are private and they will not get propagated into other definitions. Consider the example below.
```
// file a.among
macro innerMacro{}: Inner Macro

// file b.among
use a
innerMacro{}  // "Inner Macro"

// file c.among
use b
innerMacro{}  // innerMacro {}
```

In the example above, `innerMacro` is called in both `b.among` and `c.among`. In `b.among`, the call is successfully resolved, because the source directly imports `a.among`. However `c.among` fails, because the source imports `b.among` which does not include definition of `innerMacro`.

If you want to include definition of `innerMacro` in `b.among`, then one way is to use `use public` statement.

```
// file a.among
macro innerMacro{}: Inner Macro

// file b.among
use public a
innerMacro{}  // "Inner Macro"

// file c.among
use b
innerMacro{}  // "Inner Macro"
```

A `use public` statement has one extra `public` keyword between `use` and definition path. When imported, it will include imported definitions into its own definition.

# Among Default Library

Among provides number of utility libraries, to both demonstrate the capability of language and provide useful tools for end users. The default libraries are present in all of Among projects, regardless of its type.

## Default Operators

```
use default_operators
use default_operator
```

`default_operators` library provides a standard set of operators that cover basic use cases. It is strongly recommended to use this, or similar set of operators based on this set, while expressing mathematical or code-like syntax tree.

**Contents**
```
operator = as right-associative binary(0)
operator || as binary(1)
operator && as binary(2)
operator == as binary(3)
operator != as binary(3)
operator > as binary(4)
operator < as binary(4)
operator >= as binary(4)
operator <= as binary(4)
operator | as binary(5)
operator & as binary(5)
operator + as binary(6)
operator - as binary(6)
operator * as binary(7)
operator / as binary(7)
operator ^ as binary(8)
operator ** as binary(8)
operator + as prefix(11)
operator - as prefix(11)
operator ! as prefix(11)
operator . as binary accessor(12) : ""
```

## Eval

```
use eval
```

`eval` library provides a macro, `eval()`, which evaluates given expression into a value. Also it provides entirety of `default_operators`.

**Contents**
```
use public default_operators

/*
  Evalultes given expression into a value. If the parameter cannot be evaluated, an error is reported.
  This macro is capable of equality checks, arithmetic operations and bool operations.

  Note that the assignment operator (`=`) is considered an equality operator in this context.
*/
macro eval(expr): /* code-defined macro */
```

**Example**
```
eval( 1 + 2 + 3 )  // "6"

eval( 1 + 2 = 3 )  // "true"

macro plusOne(a): ( a + 1 )

eval ( plusOne(3) )  // "4"

eval ( [] == () )  // "true"

eval ( 10-5 == 1+1+1+1+1 )  // "true"
```

## Collections

```
use collections
use collection
```

`collections` library provides tool for accessing and modifying Among collections.

**Contents**
```
operator . as binary accessor(12): ""

/*
  Returns name of collection [self].
*/
fn name: /* code-defined macro */

/*
  Returns copy of collection [self], with name set to [name].
*/
fn named(name): /* code-defined macro */

/*
  Add [value] at the end of list/operation [self].
*/
fn add(value): /* code-defined macro */

/*
  If [self] is object, return copy of [self] with new property associated with key of primitive value [index] to value [value].
  If [self] is list or operation, return copy of [self] with element at index [index] set to value [value]. If given index is out of range, an error is produced. [index] is expected to be an integer value.
*/
fn set(index, value): /* code-defined macro */

/*
  If [self] is object, return the property associated with key of primitive value [index]. If there is no property with given key, an error is produced.
  If [self] is list or operation, return the element at index [index]. If given index is out of range for this collection, an error is produced. [index] is expected to be an integer value.
*/
fn get(index): /* code-defined macro */

/*
  If [self] is object, return the property associated with key of primitive value [index]. If there is no property with given key, [default] is returned.
  If [self] is list or operation, return the element at index [index]. If given index is out of range for this collection, [default] is returned. [index] is expected to be an integer value.
*/
fn getOrDefault(index, default): /* code-defined macro */

/*
  If [self] is object, return copy of [self] with property associated with key of primitive value [index] removed. If there is no property with given key, [self] is returned.
  If [self] is list or operation, return copy of [self] with element at [index] removed. As result, the returned list/operation will have one less elements than before. If given index is out of range for this collection, an error is produced. [index] is expected to be an integer value.
*/
fn remove(index): /* code-defined macro */

/*
  Return size of the collection [self].
*/
fn size: /* code-defined macro */

/*
  Return list of property keys in object [self].
*/
fn keys: /* code-defined macro */

/*
  Return list of property values in object [self].
*/
fn values: /* code-defined macro */

/*
  Return list of properties in object [self]. 
*/
fn properties: /* code-defined macro */

/*
  Return copy of list/operation [self] with elements from list/operation [other] added at the end.
*/
fn concat(other): /* code-defined macro */

/*
  Return copy of object[self] with properties from object [other] merged. If a property with same key is both present in [self] and [other], property in [self] will be kept.
*/
fn merge(other): /* code-defined macro */
```

**Example**
```
( [a, b, c].named(alphabets) )  // alphabets [a, b, c]
( {x:1, y:1}.named(coords) )  // coords {x:1, y:2}

( collection [a, b, c].name )  // collection

( [a, b, c].size )  // 3
( {x:1, y:2}.size )  // 2

( {x:1, y:2}.keys )  // [x, y]
( {x:1, y:2}.values )  // [1, 2]
( {x:1, y:2}.properties )  // [[x, 1], [y, 2]]

( [a, b, c].concat([d, e, f]) )  // [a, b, c, d, e, f]
( {a:1, b:2, c:3}.merge({d:4, e:5, f:6, a:7}) )  // {a:1, b:2, c:3, d:4, e:5, f:6}

( [a].get(0) )  // a
( {x:1}.get(x) )  // 1
( [a].getOrDefault(0, default) )  // a
( [a].getOrDefault(1, default) )  // default
( {x:1}.getOrDefault(x, default) )  // 1
( {x:1}.getOrDefault(y, default) )  // default

( [a].add(b).add(c) )  // [a, b, c]

( {}.set(0, first).set(1, second) )  // {0:first, 1:second}
( [a, b].set(0, first).set(1, second) )  // [first, second]

( [a, b].remove(1) )  // [a]
```

## Format
```
use format
```

`format` library provides simple string formatting feature using macro system.

**Contents**
```
operator % as binary(0.5): format

/*
  Apply format to template [format] with [argument].

  When format is called, the first occurrence of `{}` will be replaced with [argument].

    ex) format("{} chickens", 12)  // "12 chickens"
  
  Supplying multiple arguments is possible by passing list/operation to [argument].
  If done so, each `{}` in [format] will be consecutively applied.

    ex) format("{} chickens, {} cows", [12, 8])  // "12 chickens, 8 cows"

  Oversupplied arguments do nothing. If `{}` is encountered after all arguments have been used, it is not replaced.

    ex) format("{} chickens", [12, 8])  // "12 chickens"
    ex) format("{} chickens, {} cows, {} sheep", [12, 8])  // "12 chickens, 8 cows, {} sheep"

  Alternatively, you may specify argument index inside `{}`. Index starts from 0, obviously.
  Invalid index, or index outside argument range is not replaced.

    ex) format("{1} chickens, {2} cows", [0, 10, 20])  // "10 chickens, 20 cows"

  Format macro can also receive object as argument. If done so, `{}` will not be replaced automatically. Instead a property key should be specified inside `{}`.
  Nonexistent property key is not replaced.

    ex) format("{chicken} chickens, {cow} cows, {sheep} sheep", {chicken:12, cow:8, sheep:2})  // "12 chickens, 8 cows, 2 sheep"

  `{{}}` can be used to write `{}`.

    ex) format("{{}}")  // "{}"

  Using `}` as a part of index is possible with escape sequences. But since the `\` is read after Among's own escape sequence have been applied, the backslash should be written as `\\``.

    ex) format("{\\}}", { "}": 1 })  // "1"

  Using `\` as a part of index is also possible, although it's kind of, uh, yeah.

    ex) format("{\\\\}", { \\: 1 })  // "1"
*/
macro format(format, argument = []): /* code-defined macro */
```

**Example**
```
( "x:{}, y:{}" % [1, 2] )  // x:1, y:2
( "x:{0}, y:{1}, xy:{0}{1}" % [1, 2] )  // x:1, y:2, xy:12
( "x:{x}, y:{y}" % {x:1, y:2} )  // x:1, y:2

// Same thing can be written with plain macro call too
format( "x:{}, y:{}", [1, 2] )
format( "x:{0}, y:{1}, xy:{0}{1}", [1, 2] )
format( "x:{x}, y:{y}", {x:1, y:2} )

( ( "{{}}{{}}" ) % sus )  // "{}{}"

( "{} {} {}" % a )  // "a {} {}"
( "{0} {} {0} {}" % a )  // "a a a {}"
```
