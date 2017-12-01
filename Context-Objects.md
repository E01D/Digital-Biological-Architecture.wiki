# Introduction

# Pattern

## When and When Not to Use

Need to pass around security information

## Dos and Dont's
* Do not pass around huge objects that require a large amount of instantiation to use.  

## Alternatives
* Do not use them at all
* Pass around just an long identifier 
* Store on the thread (not recommended)
* Place the context on all created objects that get passed around that need them (not recommended)


# References
* [Pass Around Ginormous Context Objects](http://misko.hevery.com/2008/10/27/pass-around-ginormous-context-objects/)
* [Context Object - A Design Pattern for Efficient Information Sharing across Multiple System Layers](https://www.dre.vanderbilt.edu/~schmidt/PDF/Context-Object-Pattern.pdf)