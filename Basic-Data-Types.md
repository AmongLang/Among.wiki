The syntax for basic data types in Among is similar to that of JSON. In fact, not only being similar to it in general, Among is syntactic superset of JSON: any valid JSON script describes identical data as Among script.

I do not expect anyone reading this to be entirely unacquainted on JSON, so this documentation will only briefly touch on core idea.

# Among Values

Values in Among are consist of 4 types:

* Object,
* List,
* Operations,
* and Primitives.

## Objects

Objects are block of data denoted with curly braces (`{}`). It describes an unordered, unique set of strings(called keys) each mapped to a value. A key-value pair is called property.

```

```

`:` is used to separate key and value. Line breaks are used to separate each properties. Alternatively, you can use `,` between properties.

```

```

Of course, using both is also allowed.

```

```

## Lists



## Operations



## Primitives



## Named Collections



# Root