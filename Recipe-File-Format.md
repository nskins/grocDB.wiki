## Recipe File Format

All recipe files must conform to the following format:

```
<recipe name>

<servings>

<category> <quantity> <unit> <ingredient name>
<category> <quantity> <unit> <ingredient name>
...
<category> <quantity> <unit> <ingredient name>

<directions>

```

__recipe name__ is a descriptive name for your recipe. Whitespace is allowed.

__servings__ is the number of servings that the recipe makes. An integer.

__category__ is the location in which __ingredient name__ is found in the grocery store. Whitespace is not allowed.

__quantity__ is the amount in __unit__ needed of __ingredient name__. A floating-point number.

__unit__ provides meaning to __quantity__. Whitespace is not allowed.

__ingredient name__ is the name of the ingredient. Whitespace is allowed.

__directions__ is a multi-line description of the directions to prepare/cook the recipe. The first line must be "Directions". The following lines may be any additional information needed.
