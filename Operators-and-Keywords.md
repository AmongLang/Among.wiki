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

## Difference between Keyword and Operator

# Operator Priority

# Multi-type Operators

# Comboing Operator with Macros

# Default Operators

# Un-defining Macros

# Possible Failure Modes on Operator Defining