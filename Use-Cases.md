## Use Case 1
Name: Lint Java Program

Actor: Software Engineer

Description: Software Engineer checks for good design of their java program

Preconditions:
User has run linter program in command line.

Postconditions:
Results have been printed to the console

Basic Flow:
1. System prompts user with a list of checks they can perform
2. User selects checks they would like to perform
3. System prompts user if they would like to generate a UML
4. User selects whether they would like to generate a UML
5. System prompts user for filepath of there .class files
6. User enters filepath
7. System displays results of checks

Alternate Flow:

Step 2: User selects Single Responsibility Check
- a. System prompts user to select maximum methods
- b. User enters maximum methods
Resume Basic Flow at Step 3

Step 2: User selects Poor Naming Convention Check
a. System prompts user if they would like to auto-correct the names of the classes, methods, and fields
b. User enters answer
Resume Basic Flow at Step 3

Step 4: User answers that they would like to generate an UML
a. System prompts for output directory of UML
b. User enters output directory
Resume Basic Flow at Step 5

Alternate Flow 2:

Step 0: User fills out config.yaml with:  
* a. directory tag: indicating the path to the files to run checks on  
* b. checks tag: indicates which checks to run  

Step 1. System prompts user with a list of checks they can perform  
Step 2. User selects checks they would like to perform  
Step 3. System prompts user if they would like to generate a UML  
Step 4. User selects whether they would like to generate a UML  
Resume Basic Flow at Step 7  
