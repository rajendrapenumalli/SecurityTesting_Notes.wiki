* \Q and \E are respectively the start and end of a literal string in a regex literal; they instruct the regex engine to not interpret the text in between those two "markers" as regexes.

* For instance, in order to match two stars, you could have this in your regex:
```
\Q**\E
```
#### Quotation
* \	Nothing, but quotes the following character
* \Q	Nothing, but quotes all characters until \E
* \E	Nothing, but ends quoting started by \Q

### Example
```
\Qhttp://demo.testfire.net\logout.aspx\E
\Qhttp://demo.testfire.net\E
```

### References
https://docs.oracle.com/javase/7/docs/api/java/util/regex/Pattern.html