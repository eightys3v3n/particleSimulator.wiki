parse.{c,h}pp contains the following functions. contains functions to parse strings that are project independant.

* struct [[FindResult|findResultStructure]]{} contains position and length.
* bool [[isNumber|isNumberFunction]](char character) returns true if character is [0-9]
* bool [[isLetter|isLetterFunction]](char character) returns true if character is [a-zA-Z]
* [[FindResult|findResultStructure]] [[find|findFunction]](std::string source, std::string pattern) returns the [[FindResult|findResultStructure]] of the pattern string inside the source string. basically just a replacement for std::string.find() in standard c++ because i dislike the standard one.