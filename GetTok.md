# Description
Used to separate the strings, by defining the separator in the function, and the position of the word(s) in the string where being checked.
***
## Parameters
* `string` - This is the string where you want to check and separate the values.
* `separator` - This is a string separating the word(s) in the parent string, i.e., the one referred to above.
* `n` - This is the position of the word in `string` to be separated.
* `...` - This refers to infinite `n`. Not to be added as `...` while using the function.
***
## Function
```squirrel
function GetTok(string, separator, n, ...)
{
    local m = vargv.len() > 0 ? vargv[0] : n,
    tokenized = split(string, separator),
    text = "";
    if (n > tokenized.len() || n < 1) return null;
    for (; n <= m; n++)
    {
        text += text == "" ? tokenized[n-1] : separator + tokenized[n-1];
    }
    return text;
}
```