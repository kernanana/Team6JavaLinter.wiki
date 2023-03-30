## New NonCheck Features

#### Output as txt File

The Use Case now has an extra step where the system asks the user if they would like the output to be saved as a txt file (yes/no). If yes, the output txt will be saved in the ../src/ directory.

## New Check Features

#### Data Class Bad Code Smell

In this milestone, users have the option to lint for data classes. Data classes flagged by the Linter are classes that:
- only contain fields and crude getter/setter methods for accessing them. Our definition of getter/setter methods in bytecode are defined in Chapter 3 of the [ASM 4.0 manual](https://asm.ow2.io/asm4-guide.pdf).
- only contain fields

#### Observer Pattern Detector
In this milestone, users have the option to lint for the observer pattern. Projects that implement an observer pattern would have an object that watches the state of another object.