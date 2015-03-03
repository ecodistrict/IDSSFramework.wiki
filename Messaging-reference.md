This is a really dry summary of the messages we send. You may also want to read a [[Basic conversation example]].

## Messages



## Web-friendly strings

In almost every message, there are strings used as identifier (usually named `moduleId`, `kpiId`, etc). These should in all cases be [valid CSS2 identifiers](http://www.w3.org/TR/CSS21/grammar.html#scanner) AND [valid HTML4 identifiers](http://www.w3.org/TR/html4/types.html#type-id), because they are used in the dashboard web application to form CSS class names, HTML tag attributes, etc.

The same rule holds for the keys used in [[Input specifications]].

In conclusion, id and key strings should start with a lowercase letter `[a-z]` and may be followed by any number of letters, digits `[0-9]`, hyphens `-` and  underscores `_`. In other words, they should match the regex `^[a-z][a-z0-9-_]*$`.

* **Do**: `foo`, `foo-bar-123`, `baz__33`, `a1`.
* **Don't**: `FooBar`, `foo bar`, `_baz`, `1a`.