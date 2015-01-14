##Text Files
  * Document files
  * Code
  * Log files
  * Linux Configuration files
  * CSV, XML, JSON datafiles

###Handling files and directories on Linux
  * `ls`
  * `cd`
  * `touch`
  * `mkdir`
  * `rm`
  * `cat`
  * `head`
  * `tail`
  * `find`
  * `grep`

###Getting help on linux terminal
  * `tab-completion`
  * `help or -h or --help`
  * `man`
  * `info`
  * `apropos`
  * `whatis`
  * `which`
  * `whereis`

##UNIX Pipe
You can connect two commands together so that the output from one program becomes the input of the next program. 
Ref `tee` command.

##Unix [`find`](http://www.gnu.org/software/findutils/manual/html_mono/find.html#find-Expressions) command

##Unix [`grep`](http://unixhelp.ed.ac.uk/CGI/man-cgi?grep) command

##Regular Expression
  * A regular expression is either some plain text (a word, for example) and/or special characters used for pattern matching.

  * #####Literal Characters and Special Characters
    * The simplest regex consists of only literal characters. 
    * `/abc/` is a perfectly valid regex matching all occurences of string "abc" in text
    * Certain characters have special meanings in a regex and have to be escaped.

  * #####Non-Printable Characters
    * Non-printable characters such as control characters and special spacing or line break characters are easier to enter using control character escapes or hexadecimal escapes.
    * Such as `\t`, `\n`, `\v`, `\r`, etc

  * #####Character Classes or Character Sets
    * A character class or character set matches a single character out of several possible characters
    * Character class consists of individual characters and/or ranges of characters
    * Character classes can be negated

  * #####Shorthand Character Classes
    * Shorthand character classes allow you to use common sets of characters quickly.
    * `\w` matches all alphanumeric characters including _ underscore.
    * `\b` matches word boundary
    * `\d` matches any digit 0-9
    * `\s` any whitespace character
    * Negative classes for all listed above, find them.

  * #####The Dot
    * The dot matches any character except line break.
    * Similar to `[^\n]` in linux environment.

  * #####Anchors
    * They do not match any characters, but rather a position. 
    * Anchors to match at the start and end of the subject string=> `\A` `\z`
    * Anchors to match at the start and end of each line=> `^` `$`

  * #####Word Boundaries
    * Anchors that match at the start of a word and/or the end of a word.
    * `\b` `\B` 

  * #####Alternation
  By separating different sub-regexes with vertical bars, you can tell the regex engine to attempt them from left to right, and return success as soon as one of them can be matched.

  * #####Optional Items
    * A token can be marked as optional using a ? after the token.
    * `colou?r`

  * #####Repetition Using Various Quantifiers
    Three styles of operators, the star(*), the plus(+), and curly braces{}, allow you to repeat an item zero or more times, once or more, or an arbitrary number of times.

  * #####Grouping
    * By placing parentheses around part of the regex, you tell the engine to treat that part as a single item when applying quantifiers or to group alternatives together.
    *Parentheses also create capturing groups allow you to reuse the text matched by part of the regex.

  * #####Backreferences
  Backreferences to capturing groups match the same text that was previously matched by that capturing group, allowing you to match patterns of repeated text.

  * #####Named Groups and Backreferences
  Regular expressions that have multiple groups are much easier to read and maintain if you use named capturing groups and named backreferences.


##Searching Text files

##Validating Email Address

##Validating IP Addrress

##Samples
* `seriali[sz]e` locate the same word spelled two ways
* `^[ \t]+|[ \t]+$` matches excess whitespace at the beginning or end of a line
* `^[+-]?(\d+\.?\d*|\.\d+)([eE][+-]?\d+)?$` matches any numeral

##Ref:
* [RubyCore](http://www.ruby-doc.org/core-2.2.0/Regexp.html)
* [Rubular](http://rubular.com)
* [RegexOne](http://regexone.com)
* [RegexInfo](http://www.regular-expressions.info)