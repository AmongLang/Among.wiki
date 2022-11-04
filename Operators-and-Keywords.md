Operators and Keywords are special notations only available inside Operations. Although the applicable situations are niche, it provides powerful tool for expressing code-like data, or simply making tree structures more easily readable to humans.

This chapter is going to get a bit _programmatic_. Buckle up I guess.

# What's Operator?

An Operator is a symbol denoting some kind of operation: like `+` to addition, `-` to subtraction and so on. A Keyword means similar thing in this context, but it's a whole word rather than a symbol (like `not`, `and` etc.). Both operators and keywords become generic 'operations' after being fully parsed(_tokenized_, to be exact), and have no meaningful differences afterwards.

# Defining Operator

An Operator or Keyword can be defined with `operator` and `keyword` statement respectively.

```
operator + as binary
keyword not as prefix
```

Once defined, they can be used inside Operations.

```
(a + b)  // Using binary operator
(not true)  // Using prefix keyword
```

The resulting data will look like this:

```
+ [a, b]
not [true]
```

What the hell are these? Well, it's called syntax tree - a tree structure where each node describes each unit operations. The top one represents `+` operation with parameter of `a` and `b`, and the bottom one represents `not` operation with parameter of `true`.

When the operation is chained, the resulting syntax tree is also chained. Each operation is always evaluated as left-to-right order.

```
(a + b + c)  // + [+ [a, b], c]
```

Keep in mind that Among doesn't know what these operations really mean; all it does is turning linear expression into syntax tree. It is library provider's responsibility to document about available operations.

## Operation Types

Operation Types define the way operator/keyword is used. There are currently 3 types.
* `binary` operators, also known as infix operators, require an input before the operator and another input after the operator.

  ```
  ( a + b )
  ```

  The resulting syntax tree looks like this.

  ```
  + [ a, b ]
  ```
* `prefix` operators require an input after the operator.

  ```
  ( -a )
  ```

  The resulting syntax tree looks like this.

  ```
  - [ a ]
  ```
* `postfix` operators require an input before the operator.

  ```
  ( a-- )
  ```

  The resulting syntax tree looks like this.

  ```
  -- [ a ]
  ```

## How Operators get parsed

As you expect, whitespaces between values and operators do not make difference in result.

```
operator + as binary
( a+b+c, a + b + c )  // same
```

However, keywords are affected by whitespaces.

```
operator is as binary
( bismuth, b is muth )  // NOT same
```

If an operator and a keyword shares same starting letter, keyword takes priority.

```
operator ! as postfix
keyword !is as binary
keyword is as binary
( a !is b, a! is b )  // [!is [a, b], is [! [a], b]
```

If an operator is a part of another operator, the longest one takes priority. Same thing goes to keywords.

```
operator - as binary
operator -- as prefix and postfix
( a --- b ) // a -- - b
```

# Multi-Type Operators

Operators with different types can share the same signature. For declaring multi-type operators, you may chain each declaration with `and`.

```
operator + as binary and prefix

( a+b, +a )

operator ++ as prefix and postfix

( ++a, a++ )
```

Note that, due to difficulty in parsing (and possible ambiguity), defining both `binary` and `postfix` is not possible; attempting to do so will instead produce an error.

# Operator Priority

Operator Priority dictates which operation happens before others. Consider this example:

```
operator + as binary
operator / as binary

( 1 + 3 / 5 )
```

We expect `3 / 5` to be executed first, then the result to be added to `1`. But Among, not interested in petty human being's assumptions, says otherwise.

```
/ [ + [1, 3], 5 ]
```

That's incorrect because `+` is inside `/`, indicating the result of `+` is used as `/`'s parameter. Essentially it produces this:

```
( (1 + 3) / 5 )
```

You can specify priority to avoid these issues.

```
operator + as binary(1)
operator / as binary(2)

( 1 + 3 / 5 )  // + [ 1, / [3, 5] ]
```

At the end of type declaration, you may specify priority encased with `()`. The value inside parenthesis should be a number. Operator with lower priorities will be positioned closer to root in syntax tree, essentially making the operation run later.

## Default Operator Priority

If unspecified, operator's priority will be set to default value. Default value varies with type 
 and property of the operator.
* For binary operators, the default priority is **9**.
* For postfix operators, the default priority is **10**.
* For prefix operators, the default priority is **11**.
* And, for right-associative binary operators (which will be explained later), the default priority is **0**.

# Comboing Operator with Macros

Operators are another form of expressing simple operations. As such, normal operation macros can be used with operators.

```
operator + as binary
macro +(a, b): {
  Operation: Addition
  Parameters: [a, b]
}

( 1 + 2 )
// Will produce the result below
{
  Operation: Addition
  Parameters: [1, 2]
}
```

# Operator Alias

Let's say, for the sake of this argument, you are using `--` prefix/postfix. They are both unary operations, and they behave differently when placed before/after the argument. One slight problem, you cannot differentiate between prefix and postfix usage.
```
define -- as prefix and postfix
( --a, a-- )  // [ -- [ a ], -- [ a ] ]
```

It seems like this language sucks ass and I am a sussy baka. While such claim might be true, at least the problem above has a solution. You can provide **alias** to the operator.

Alias is an optional primitive value for operator. When specified, resulting operation of the operator will have its alias as operation name, as opposed to inheriting operator name directly.
```
define -- as prefix: --pre
define -- as postfix: --post
( --a, a-- )  // [ --pre [ a ], --post [ a ] ]
```

# Associativity

Associativity dictates 'direction' of a binary operator chain. Consider this example.
```
( a + b + c )
```

Normal human being will expect the code to be evaluated as such:
1. `a + b` is performed.
2. The result of the first operation is then added with `c`.

As such, we call `+` operator a *left-associative operator*. Because it's read from left.

Same thing cannot be said to some operators, however. Consider this example. (`=` refers to assignment operator here, not equality)
```
( a = b = c )
```

1. `a = b` evaluates, assigning value `b` to `a`.
2. Then, `c` is assigned to, uh, somewhere.

In this case, a normal standard not-psychopath human being will expect the code to be grouped like such.
```
( a = (b = c) )
```

These kind of behavior is called *right-associativity*. Operators that behave this way, like assignment operators, are called *right-associative operator*s. I am not aware of non-assignment operators that have this kind of behavior.

Anyways, Among supports both type of associativity.

```
operator = as right-associative binary
operator + as left-associative binary  // 'left-associative' is redundant, binary operators are by default left-associative.
( a = b = c )  // = [ a, = [ b, c ] ]
( a + b + c )  // + [ + [ a, b ], c ]
```

# Accessor

Some binary operators do not express an operation on its own. Instead they are a part of other operations. Okay this text doesn't help explaining accessors at all. Forget it. Here is an example of access operation (`.`).

```
operator . as binary
( 1.toString() )
```

The easy answer for Among is parsing the code as such,
```
. [ 1, toString [] ]
```

which is kind of undesirable. It does not represent the real operation ( `toString()` call for value `1` ) and there is no way to meaningfully utilize macros.

Accessors are special property for binary operators for expressing "call" style operations like above. By flagging the `.` operator as `accessor`, the parser can distinguish access and calls from normal operations, and produce better representation accordingly.
```
operator . as binary accessor
( 1.toString() )  // .toString [ 1, [] ]
```

Here's a few more examples using various other value types.
```
// For primitive access, an unary operation with 'self' value is constructed.
( 1.access )  // .access [ 1 ]

// For collection access (calls), a binary operation with 'self' and 'arguments'(unnamed copy of the access collection) is constructed.
( 1.call() )  // .call [ 1, [] ]
( 1.call(a, b, c) )  // .call [ 1, [a, b, c] ]
( 1.call{} )  // .call [ 1, {} ]
( 1.call{a:1, b:2} )  // .call [ 1, {a:1, b:2} ]

( 1."" )  // . [ 1 ]
( 1.() )  // . [ 1, [] ]
```

As you have observed, the resulting operation have either `{operator}{primitive value}`(on primitive access) or `{operator}{collection name}`(on collection call) as their name. The operator part is affected by alias, which means you can do cool things like this.
```
operator . as binary accessor: among

( sus." us" )  // among us [ sus ]

undef operator .

operator . as binary accessor: ""  // you can use empty alias to completely remove the operator part.

( 1.toString() )  // toString [ 1, [] ]
```

## Function Macros

Yes, 'access operations' can be integrated with macros too. But they cannot be used with ordinary macros, due to their peculiar structures. Instead, a special type of macro must be used.

```
operator . as binary accessor
operator * as binary

fn .sq(): ( self * self )

( 1.sq() )  // * [ 1, 1 ]
```

Like normal macros, other types of function macro is also possible.

```
fn .access: Access
fn .objFn{}: Object Function
fn .listFn[]: List Function
fn .operFn(): Operation Function

( 1.access )
( 1.objFn{} )
( 1.listFn[] )
( 1.operFn() )
```

Regardless of the type, parameter `self` is always present and represents the value function is called from. Attempting to declare `self` parameter will produce an error.
```
fn func(self): ...  // Error!
```

Removing function macro is done with `undef fn` statement.
```
fn func(): ...
undef fn func()
```

# Numbers

Numbers in operators are parsed with special rules, in order to provide more intuitive and easy way to write expressions with numbers. Snippet below shows various numbers.
```
( 1 )  // "1"
( 0.5 )  // "0.5"
( 12345.67890 )  // "12345.67890"
```

Numbers are either:
* One or more number characters (0-9), written without whitespaces between.
  ```
  0
  0123
  69420
  ```
* One or more number characters (0-9), then a dot (.), followed by one or more number characters (0-9), all written without whitespaces between.
  ```
  0.0
  1234.567
  3.14159
  ```

If a number is identified, all operator characters and keyword characters inside number are ignored. For example, dot (.) in the number above will not produce access operation.

If a non-number character is connected to number, or a whitespace is inserted in number, it is no longer considered a number and normal operator parsing will take place. Consider the example below.
```
( 12345.67890 )  // "12345.67890"

( a12345.67890 )  // .67890 [ a12345 ]
( 12345.67890a )  // .67890a [ 12345 ]

( 12345. 67890 )  // .67890 [ 12345 ]
```

# Default Operators

Among provides a standard set of operators that cover basic use cases. It is strongly recommended to use this, or similar set of operators based on this set, while expressing mathematical or code-like syntax tree.

```
use default_operators

( a^2 = b^2 + c^2 )
( !x.isPrime() && y != 10 * z )
```

Here's a comprehensive list of all default operators and its properties.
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

# Un-defining Operators

Removing operator is done with `undef operator` for operators, and `undef keyword` for keywords.
```
operator + as binary
operator as as binary
undef operator +
undef keyword as
```

# Possible Failure Modes on Operator Declaration

Operator registration can fail when certain other operators are present. If operator registration fails, it will be reported as an error.

Possible failure modes on operator declaration include:
* Same name is used on both operator and keyword.
* Another operator/keyword with same name and type is already present.
* An operator/keyword is both defined as binary and postfix.
* A priority of operator/keyword is already occupied by other operators/keywords with different type. For example, you can't register prefix operator on priority 0 if there's already a binary operator with priority 0.
* A priority of binary operator/keyword is already occupied by other binary operator/keyword with different associativity.

In any case above, the registration fails.