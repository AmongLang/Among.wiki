Operators and Keywords are special notations only available inside Operations.  Although it's niche, it provides powerful tool for expressing code-like structure of the data.

Buckle up. It's going to get a bit 'programmatic'.

# What's Operator?

An Operator is a symbol denothing some kind of operation: like + to addition, - to subtraction and so on. A Keyword means similar thing in this context, but it's a whole word rather than a symbol (like `not`, `and` or something). The difference between operator and keyword becomes null after it is fully parsed("tokenized", to be exact), and have no meaningful differences afterwards.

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

Operation Types define the way operator/keyword is used. There are cureently 3 types.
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

As you expect, whitespaces between values and operators do not make diffference in result.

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

If an operator is a part of another operator, the longest one takes priority. This behavior is known as maximum munch rule. Same thing goes to keywords.

```
operator - as binary
operator -- as prefix
operator -- as postfix
( a --- b ) // a -- - b
```

# Multi-Type Operators

Operators with different types can share the same signature.

```
operator + as binary
operator + as prefix

( a+b, +a )

operator ++ as prefix
operator ++ as postfix

( ++a, a++ )
```

Note that, due to possible ambiguity for some cases, defining both `binary` and `postfix` is not possible; attempting to do so will instead produce an error.

# Operator Priority

Operator Priority dictates which operation happens before others. Consider this example:

```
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
operator + as binary: 1
operator / as binary: 2

( 1 + 3 / 5 )  // + [ 1, / [3, 5] ]
```

At the end of declaration, you may specify a priority(number) after `:`.

Operator with lower priorities will be positioned closer to root in syntax tree, essentially making the operation run later.

# Comboing Operator with Macros

Operators are another form of expressing operations. As such, normal operation macros can be used with operators.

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
  Parameters: [a, b]
}
```

# Default Operators

Among provides a standard set of operators that cover most possible use cases. It is strongly recommended to use this, or similar set of operators based on this set.

```
use among/default_operators

( a^2 = b^2 + c^2 )
( !a.isPrime() && b != 10 * a )
```

# Un-defining Macros

# Possible Failure Modes on Operator Declaration