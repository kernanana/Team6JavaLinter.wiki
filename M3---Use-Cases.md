## Use Case 2
Name: Lint Java Program

Actor: Software Engineer

Description: Software Engineer checks for good design of their java program

Preconditions:
User has run linter program.

Postconditions:
Results have been printed to the console

Basic Flow:
1. System prompts user with what form of UI they would like to use  
* GUI  
* Console  
2. User selects the GUI
3. User selects which checks they would like to perform
4. User selects to confirm checks they've selected
5. User enters filepath to .class files
6. User selects to run the Linter
7. System prompts user if they would like to save the linter output to a text file
8. User selects whether they would like to save the linter output
9. System prompts user if they would like to generate a UML
10. User selects whether they would like to generate a UML
11. System displays results of checks

Alternate Flow:

Step 3: User selects Single Responsibility Check  
Step 6.1: System prompts user to select maximum methods  
Step 6.2: User enters maximum methods  
Resume Basic Flow at Step 7  

Step 3: User selects Poor Naming Convention Check  
Step 6.1: System prompts user if they would like to auto-correct the names of the classes, methods, and fields  
Step 6.2: User enters answer  
Resume Basic Flow at Step 7  

Step 10.1: User answers that they would like to generate an UML  
Step 10.2: System prompts for output directory of UML  
Step 10.3: User enters output directory  
Resume Basic Flow at Step 11  

Alternate Flow 2:

Step 0: User fills out config.yaml with:  
* a. directory tag: indicating the path to the files to run checks on  
* b. checks tag: indicates which checks to run  

Step 1. System prompts user with a list of checks they can perform    
Step 2. User selects checks they would like to perform    
Step 4. User selects to confirm checks they've selected  
Resume Basic Flow at Step 6

Alternate Flow 3:  

Step 5: User selects to lookup a directory containing .class files  
Step 5.1: User finds and selects a directory containing .class files  
Resume Basic Flow at Step 6
