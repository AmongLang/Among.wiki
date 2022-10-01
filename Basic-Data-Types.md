The syntax for basic data types in Among is similar to that of JSON. In fact, not only being similar, Among is syntactic superset of JSON: any valid JSON script describes identical data as Among script.

I do not expect anyone reading this to be entirely unacquainted on JSON, so this documentation will only briefly touch on the core idea.

# Among Values

Values in Among are consist of 4 types:

* Object,
* List,
* Operations,
* and Primitives.

## Objects

Objects are block of data denoted with curly braces (`{}`). It describes an unordered, unique set of strings(called keys) each mapped to a value. A key-value pair is called property.

```
{
  Name: John Doe
  Age: 42
}
```

`:` is used to separate key and value. Line breaks are used to separate each properties. Alternatively, you can use `,` between properties.

```
{ Name: John Doe, Age: 42 }
```

Of course, using both is also allowed.

```
{
  Name: John Doe,
  Age: 42
  , Sex: Male // This is also valid, but please don't actually write this 😛
}
```

## Lists

Lists are block of data denoted with brackets (`[]`). It describes an ordered sequence of values. Each value is called an element.

```
[
  John
  Doe
]
```

Like in Objects, the elements can be divided with either line breaks or `,`.

```
[
  A
  B,
  C
  , D
]
```

## Operations

Operations are an alternative syntax for describing Lists. It shares the same property with List - they both describe an ordered list of values. Unlike List, each value in Operation is called a term.

Operations are denoted using parenthesis (`()`).

```
(
  John,
  Doe
)
```

Operations have multiple differences compared to lists:
* Each term in operation must be separated using `,`. Line breaks do not count.
* Each term's string value must consist of one word; in List, you can write this,
  ```
  [ John Doe ]
  ```
  Which will be read as a single-element list with value of "John Doe". However, if you write the same code with Operation,
  ```
  ( John Doe )
  ```
  It will be read as two terms with each "John" and "Doe" as value, and then throw an error because these terms weren't divided using `,`.
* Single-element operations will be collapsed into its child element. For example, the code below,
  ```
  ( 42 )
  ```
  Will produce the same result as the code below.
  ```
  42
  ```
  It affects all operations regardless of how many times they are nested.
  ```
  (((((42)))))  // It's just 42
  ```

  Operations are certainly a strange one. You might wonder why they are even called operations. If they are just an alternative syntax for lists, why not use lists? Well, we didn't talked about key feature of Operations yet, which provides unique set of features that expands capability of general purpose data notation for Among language. It's called Operators and Keywords. It's so complicated that we decided to made an entire page for them. If you are reading this first time, don't worry. It'll show up again later.

## Primitives

Primitive is a string data. The values used in previous examples, such as `John Doe` or `42` are all primitives.

```
John Doe
42
```

Alternatively, primitives can be wrapped with either double or single quotation marks (`"` or `'`). Regardless of the usage of quotes, the values are the same.

```
// Three primitives below are all equal
John Doe
"John Doe"
'John Doe'
```

### Escapes

Some characters cannot be used in unquoted primitives, notably `,`, `{`, `}`, `(`, `)`, `t` and `]`. Line breaks also cannot be used. In Operations, you can't even use whitespaces.

Quoted primitives can solve these issues, but they introduces a new unusable character - The quote itself.

Todo

## Named Collections



# Root