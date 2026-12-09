
# syntax
This language's syntax is newline and space sensitive. Symbols must be seperated by a space in order to be read propperly. And lines must be seperated by a newline.
All lines are made up of commands and arguemnets. Commands are single symbols.
# comments
a `.` at the start of a line makes everything after it get ingored. You cannot add a comment after a line. this will cause unpredictable behaviour <br>
```
. this is a comment!
. this is one too!

.this comment does not work... there needs to be a space between "." and "this"
```









. [$name]   tag to be jumped to
. [:]       put image
. [~]       icon image. If you put a period after it, it'll remove the icon from the next texts.
.           Icon image will automatically be removed whenever a goto happens (including picking from options)
. [@]       put background image
. ["]       puts a new textbox into the column
. [\]       allows you to have text on multiple lines, but still in the same textbox (quality of life thing)
. [#, *]    [#]s introduce a block of numbered options. These options are inclosed in brackets and marked by [*]s
.           | # (
.           |     * $option_a ~ image.png          : first option
.           |     * $option_b ~ something_else.png : second one...
.           |     * $option_c ~ .                  : don't choose me...
.           | )
. [>]       goto
. [+]       increment a variable (if it doesn't exist it'll be made)
. [-]       decrement a variable (if it doesn't exist it'll be made)
. [!]       do the next line only if the variable is equal to  0 (default value is 0)
. [?]       don't do the next line if the variable is equal to 0  (default value is 0)
.           when skipping over a block of options, it will have a special condition to make sure to skip over
.           whole block. over just skipping over the line that itroduces it
. [{ ... }] outside function call...
.           most outside function calls that will interact with the column will clear what they put into it
.           like after a fight or after buying something, it'll clear that entry
. [%]       wait time in seconds
