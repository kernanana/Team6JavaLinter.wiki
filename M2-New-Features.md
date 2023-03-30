## New Check Features

###### Data Class Bad Code Smell

In this milestone, users have the option to lint for data classes. Data classes flagged by the Linter are classes that:
- only contain fields and crude getter/setter methods for accessing them. Our definition of getter/setter methods are definied in Chapter 3 of the [ASM 4.0 manual](https://asm.ow2.io/asm4-guide.pdf).
- only contain fields