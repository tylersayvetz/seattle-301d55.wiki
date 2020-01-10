startsWith() returns a boolean.

Regex is a utility that allows us to select a piece of a string. 

Regular expression: is the unit of code that allows regex to search a string. It is the INPUT in the regex equation.

. selects all characters.
\w selects all words, separated by spaces.
[a-h] selects all characters that fall between a and h on the alphabet. NOT the uft-8 / 16 encoding.
\d selects all digits.

## Use
### `string.prototype.test(<regex expression here>);`

Returns boolean. "Does it exist?"
### `string.prototype.match(<regex expression here>);`

Returns array of the strings "Give me all of the instances where this string exists
### `string.prototype.replace(<regex expression here>, '-<string here>-');`


