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
macro eval(expr): Stub /* code-defined macro */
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