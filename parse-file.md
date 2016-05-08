parse.{c,h}pp contains the following functions. contains functions to parse strings that are project independant.

* struct [[FindResult|findResult-structure]]{} contains position and length.
* bool [[isNumber|isNumber-function]](char character) returns true if character is [0-9]
* bool [[isLetter|isLetter-function]](char character) returns true if character is [a-zA-Z]
* [[FindResult|findResult-structure]] [[find|find-function]](std::string source, std::string pattern) returns the [[FindResult|findResult-structure]] of the pattern string inside the source string. basically just a replacement for std::string.find() in standard c++ because i dislike the standard one.