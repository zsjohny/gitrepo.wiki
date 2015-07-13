
# Introduction

[Clean Code: A Handbook of Agile Software Craftsmanship](http://www.amazon.com/Clean-Code-Handbook-Software-Craftsmanship/dp/0132350882)A book written by Robert C. Martin. There are about 30 episode of videos on this same topic. In the videos, "Uncle Bob" explains the concepts using a very interesting way.


# Episodes 

## Episode 1 

Your messy code can kill your company. Once code is written, people spent much more time in reading it and understanding it than writing. So be nice to yourself, your colleagues and your company, try to make your code readable understandable. 

** Clean code should always read like well written proses. **


# Episode 2 -- names
* names shall reveal the intents, always choose a name to communicating your intents.
* names shall avoid disinformation, and says what it means
* use pronounceable names 
* avoid encodings, no psz, m_, i_
* variable scope rule
    * use shorter variable name in a short scope 
    * use longer variable name in a longer scope 
* function scope rule
    * use shorter function name in a longer scope 
    * use longer function name in a shorter scope 
* class scope rule == function scope rule
** any fool can write program computer can understand **
** the real cost of software is Maintenance, try to make your code easy to read, easy to understand **

# Episode 3 -- functions
* function size rule: function is small
* extract till you drop 
    * the class hide in long functions 
* a function shall do one thing.
    * how to judge whether a function is doing only one thing? If you can extract the function, then the function is violating the rule. 

