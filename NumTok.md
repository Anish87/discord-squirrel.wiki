# Description
Used to separate the strings, regardless of position, by defining the separator in the function.
***
## Parameters
* `string` - This is the string where you want to check and separate the values.
* `separator` - This is a string separating the word(s) in the parent string, i.e., the one referred to above.
***
## Function
```squirrel
function NumTok(string, separator)
{
    local tokenized = split(string, separator);
    return tokenized.len();
}
```