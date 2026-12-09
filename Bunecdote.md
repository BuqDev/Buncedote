
# syntax
This language's syntax is newline and space sensitive. Symbols must be seperated by a space in order to be read propperly. And lines must be seperated by a newline.
All lines are made up of commands and arguemnets. Commands are single symbols. <br>
<br>
Lines are run one by one and the program halts when it reaches the end of the file
# comments
symbol: `.` <br>
a `.` at the start of a line makes everything after it get ingored. You cannot add a comment after a line. this will cause unpredictable behaviour <br>
```
. this is a comment!
. this is one too!

.this comment does not work... there needs to be a space between "." and "this"
```
# tags
symbol: `$` <br>
tags are points in the code that you can jump to either by using `>`. Or by prompting the user with multiple choices. <br>
They are declared without spaces using the `$` symbol.
```
$my_tag

" i know a song to get on everybody's nerves
% .5
" everybody's nerves
% .5

. v go to statement
> $my_tag
```
# putting images
symbol: `:` <br>
the `:` symbol is used to put an image in the center column. After that symbol you type out the 
file path of the image you want. Starting from the
.exe file itself.
```
: spooky_image.png

. can also look in a sub-folder
: images/even_spookier_image.png
```
# background images
symbol: `@` <br>
These are done the same as putting images. 
# add text
symbol: `"` <br>
This symbol is for adding text to the center column. 
# append text
symbol: `\` <br>
This symbol appends text to the previous text box. This allows for delayed sentances and also lets
you have sentances on multiple lines for visual clarity when scripting
# set name 
symbol: `~` <br>
this adds a smaller peice of text above the next piece of text that will be printed.
```
~ evil guy
" muahaha im eeeevil!
% .5
\ listen to my evil plan, normal dan!!!

~ normal dan
" can you just not?
```
# multiple choices
symbols: `# (` ... `)`, `*` <br>
declaring multiple choice options stops the program untill the user clicks one of the options. Declaring
these options also uses multiple symbols.
```
" hey there! what drink would you like?
# (
  * $picked_ale     ~ . : ale
  * $picked_juice   ~ . : juice
  * $picked_water   ~ . : water
  * $picked_nothing ~ . : i don't want anything
)
$picked_ale
  . do something here...
  > $end
$picked_juice
  . do something here...
  > $end
$picked_water
  . do something here...
  > $end
$picked_nothing
  . do something here...
  > $end

$end
```
# wait seconds
symbol: `%` <br>
this symbol lets you pause the process for a number of seconds. This can be in decimal too
```
. wait half a second
% .5
```
# goto statement
symbol: `>` <br>
this is used to jump to a tag declared somewhere in the script. Tags are searched for from the start of 
the script to the bottom. An error occurring when no tag is found.
# increment variable
symbol: `+` <br>
this is used to increment a variable by 1. Variables do not need to be declared as they are automatically
created whenever referenced or affected. <br>
if a variable exceeds 65,535 it then loops back around to 0.
```
+ my_variable
+ a_different_variable!
```
# decrement variable
symbol: `-` <br>
this is used to decrement a variable by 1. Variables do not need to be declared as they are automatically
created whenever referenced or affected. <br>
a variable cannot be negative, if the program negates a 0 it will loop back to the biggest possible value,
65,535.
```
- my_variable
- a_different_variable!
```
# do if not greater then 0
symbol: `!`
this symbol will skip the next line from being run if the variable given is greater then 0.

```
+ foo
! foo
" this line will be skipped, as 'foo' is greater then 0.

- foo
! foo
" this line will be read out! as 'foo' is now 0.
```

# do if greater then 0
symbol: `!`
this symbol will skip the next line from being run if the variable given is 0.

```
! bar
" this line will be skipped, as 'bar' is 0.

+ bar
! bar
" this line will be read out! as 'foo' is now greater then 0.
```
# external function calls
symbols: `{` ... `}` <br>
these are calls to gdscript itself. Functions you make before building the game to assist or add custom functionality that
would be difficult to create with only the scripting language. An external function call is surrounded by curly brackets
and the name of the function is the first item. The rest is arguements that can be passed to the external function <br>
This functionality is useful when cloning this engine and adding your own external functions.
```
. these externs are not in the engine currently.
{ set_random my_var }
$ start
" this line will be printed a random number of times!
- my_var
! my_var
> $start
" finished

{ list_character_data john }
```
