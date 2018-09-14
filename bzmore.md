### Command name: bzmore  


### Command options: 
* s
* =
* i/extr
* in
* :q

### Options description:
***

**s** 

When the prompt --More--(Next file: file) is printed, this command causes bzmore to skip the next file and continue.  

***

**=**

Display the current line number. 

***

**i/expr**

search for the i-th occurrence of the regular expression expr. If the pattern is not found, bzmore goes on to the next file (if any). Otherwise, a screenful is displayed, starting two lines before the place where the expression was found. The user's erase and kill characters may be used to edit the regular expression. Erasing back past the first column cancels the search command.  

***

**in**

search for the i-th occurrence of the last regular expression entered.  

***

**:q or :Q** 

quit reading the current file; go on to the next (if any) (same as q or Q).