The syntax for basic data types in Among is similar to that of JSON. In fact, not only being similar, Among is syntactic superset of JSON: any valid JSON script describes identical data as Among script.

I do not expect anyone reading this to be entirely unacquainted on JSON, so this documentation will only briefly touch on the core idea.

# Among Values

Values in Among consist of 4 types:

* Object,
* List,
* Operations,
* and Primitives.

## Objects

An Object is a block of data denoted with curly braces (`{}`). It describes an unordered, unique set of strings(called keys) each mapped to a value. A key-value pair is called a property.

```
{
  Name: John Doe
  Age: 42
}
```

`:` is used to separate key and value. Line breaks are used to separate each property. Alternatively, you can use `,` between properties.

```
{ Name: John Doe, Age: 42 }
```

Of course, using both is also allowed.

```
{
  Name: John Doe,
  Age: 42
  , Gender: Male // This is also valid, but please don't actually write this 😛
}
```

## Lists

A List is a block of data denoted with brackets (`[]`). It describes an ordered sequence of values. Each value is called an element.

```
[
  John
  Doe
]
```

Like in Objects, the elements can be divided by either line breaks or `,`.

```
[
  A
  B,
  C
  , D
]
```

## Operations

An Operation is an alternative syntax for describing Lists. It shares the same property with List - they both describe an ordered list of values. Each value in Operation is called a term, as opposed to elements in List.

Operations are denoted using parenthesis (`()`). Each term is divided by either line breaks or `,`.

```
(
  John
  Doe
)
```

As mentioned, Operation is just an _alternative syntax_ for List. All Operations are converted into Lists during compile process, and have no differences afterwards.

It means a majority of Operations can be written using List. For example, the data above is identical to that of the first example for List.

Operations have multiple differences compared to lists:
* Operations start with '(' and end with ')', obviously.
* Each term's string value must be one word; in List, you can write this,
  ```
  [ John Doe ]
  ```
  Which will be read as a single-element list with value of "John Doe". However, if you write the same code with Operation,
  ```
  ( John Doe )
  ```
  It will be read as two terms with each "John" and "Doe" as value, and then throw an error because these terms weren't divided with `,`.
* Unary(single-term) operations will be collapsed into its child element. For example, the code below,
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

  Keep in mind only single-term operations are affected.

  ```
  ()  // []
  (A)  // A
  (A, B)  // [A, B]
  ```

Operation is certainly a strange one. You might wonder why it is even called operations. If it's just an alternative syntax for list, why not use list? Well, we didn't talked about key feature of Operations yet, which is not present in common lists. It's called [[Operators and Keywords]]. It's kind of difficult to explain all of them in this paragraph, so there's an entire chapter for them. If you are reading this first time, don't worry. It'll show up later.

## Primitives

Primitive is a string data. The values used in previous examples, such as `John Doe` or `42` are all primitives.

```
John Doe
42
```

Alternatively, primitives can be "quoted" - wrapped inside either double or single quotation marks (`"` or `'`). Quoted or unquoted, it represents the same value.

```
// Three primitives below are all equal
John Doe
"John Doe"
'John Doe'
```

### Escape Sequences

Some characters cannot be used in unquoted primitives, notably `,`, `{`, `}`, `(`, `)`, `[` and `]`. Line breaks also cannot be used. In Operations, you can't even use whitespaces.

Quoted primitives can solve these issues, but they introduces a new unusable character - The quote itself.

Using backspace, you can solve the problem on both scenario.

```
And I think to myself\, \"What a wonderful world!\"
"And I think to myself, \”What a wonderful world!\""
// Bear in mind that this example has a way to write it without using escapes
'And I think to myself, "What a wonderful world!"'
```

An escape sequence consist of a backspace(`\`) and trailing characters. Some characters produce different, special character other than escaped ones. Below is a list of possible operations with escaped sequence; note that everything is case-sensitive.
* `\b`: A backspace is produced. (U+08)
* `\f`: A form feed is produced. (U+0C)
* `\n`: A newline is produced. (U+0A)
* `\r`: A carriage return is produced. (U+0D)
* `\t`: A tab is produced. (U+09)
* `\uxxxx`: A specified unicode char is produced. The value provided should be 4 digits of hexadecimals.
* `\Uxxxxxx`: A specified unicode char is produced. The value provided should be 6 digits of hexadecimals.
  Characters that go outside of unicode definition (above 10FFFF) will throw a compilation error.
* `\` + line break: A backspace immediately followed by line break is skipped entirely; it essentially does not exist. For example, the code below produces `JohnDoe`.

  ```
  John\
  Doe
  ```
* In any other cases, the trailing character is returned. The character is considered as a part of value or name rather than functional characters.
  ```
  [\]]  // An array with one element with value of "]"
  10\(Ten\) apples  // 10(Ten) apples
  Escaping \\ itself  // Escaping \ itself
  \// Escaping comments?  // // Escaping comments?
  ```

Escape sequences can be applied not just in values, but in property keys, names and operation terms as well. Virtually it is applicable in every places where a literal value is involved.

## Named Collections

Enough talking about boring JSON derivative syntax, let's talk about the actual new part.

Collections (Object, List and Operation) can have a name associated with them. A name is specified just before the collection. Snippet below shows examples of named collections.

```
MyObject {
  P1: Property 1
}
MyList [
  Element 1
]
MyOperation (
  "Term 1"
)
```

Names can either be quoted or not. If not quoted, it's read in a way similar to primitive values. But instead of line breaks, it stops at the start of the collection.

Note that named collections inside operation should have one-word names, due to the way values are read in operations.

```
( my object {} )  // Error!
```

The correct way to write the example above is this.

```
( "my object" {} )
```

Using an empty value as named collection is equivalent to not specifying the name.

```
// Two collections are identical to eachother
{}
"" {}
```

Named unary operations are not subjected to collapsing. This exception also applies to named operations with empty name (`""`).

```
f(x)  // f [x]
"" (x)  // [x]
```

**Please note that you cannot insert line break between name and collection.** As line breaks have syntactic meaning in Among, inserting lines will create a value and an unnamed collection.

```
// Be careful when writing something like this
name  // This is a value
{  // This is an unnamed object

}
```

## Collection Inside Collection

So far, all the examples had at most one object at a time. But you can do more than just writing some values inside a collection.

Objects, Lists and Operations can be nested inside them.

```
{
  Nested Object: {
    Nested Property: Value
  }
}
```

# Comments

A comment is a part of a script excluded from compilation. Presence of comment does not make a difference in resulting data.

Line comments are denoted with `//`. Line comments mark residing line as comment, starting from `//` to end of the line.

```
{  // This is object
  P1: Property 1  // This is property
}
```

Block comments are opened with `/*`. It marks any line of code starting from `/*` to `*/`.

```
/*
This is block comment
Code written here won't get compiled
{
  Name: John Doe
}
*/

{
  Name: Jane Doe
}
```

One interesting application with comments is using escape sequence. Although it is not read as literal, it can be used to skip newlines and block closures.

```
// Two-line comments, or something\
I don't have any suitable name to describe this

/* Escaping block closure \*/
You can also do it like this *\/
The comment gets closed in this line */
```

# Root

Root is a starting point of all Among source file. A root can have any amount of values.

```
{  // First element
  Name: John Doe
  Age: 42
}
Alphabets [ A, B, C, D, E ]  // Second element
The G is silent.  // Third element
```

Separation between each value can be done with either line breaks or a comma(`,`).

```
{ Name: John Doe, Age: 42 }, Alphabets [ A, B, C, D, E ], The G is silent.

{ Name: John Doe, Age: 42 },
Alphabets [ A, B, C, D, E ],
The G is silent.
```

Or you can skip separation completely and make an among lasagna. Go nuts I guess.

```
{Name:John Doe,Age:42}Alphabets[A,B,C,D,E]The G is silent.
```

Along with values, a root can have **top-level statements**. Top level statements do not get parsed into objects, instead they perform a specific action, like registering a macro or importing external definitions.
Top level statements are identified by their starting word. Types of top level statements include:
* `macro`/`fn`: Macro definition.
* `operator`/`keyword`: Operator/Keyword definition.
* `undef` statement.
* `use` statement.

In contrast to values, each statement **must** be separated from other statements/values by line breaks or a comma(`,`).