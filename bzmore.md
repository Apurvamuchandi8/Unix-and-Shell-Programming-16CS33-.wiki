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
![](https://github.com/Apurvamuchandi8/Unix-and-Shell-Programming-16CS33-/blob/master/bzmore%20s.PNG) 

***

**=**

Display the current line number. 
![](https://github.com/Apurvamuchandi8/Unix-and-Shell-Programming-16CS33-/blob/master/bzmore%20%3D.PNG)
***

**i/expr**

Search for the i-th occurrence of the regular expression expr. If the pattern is not found, bzmore goes on to the next file (if any). Otherwise, a screenful is displayed, starting two lines before the place where the expression was found. The user's erase and kill characters may be used to edit the regular expression. Erasing back past the first column cancels the search command.  
![](https://github.com/Apurvamuchandi8/Unix-and-Shell-Programming-16CS33-/blob/master/bzmore%20i.PNG)

***

**in**

Search for the i-th occurrence of the last regular expression entered.  
![](https://github.com/Apurvamuchandi8/Unix-and-Shell-Programming-16CS33-/blob/master/bzmore%20in.PNG)

***

**:q or :Q** 

Quit reading the current file; Go on to the next (if any) (same as q or Q).
![](https://github.com/Apurvamuchandi8/Unix-and-Shell-Programming-16CS33-/blob/master/bzmore%20q.PNG)