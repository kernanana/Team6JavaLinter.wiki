## Bad Code Smell 1 - Temporary Field
###### Description  
The subject, observer, concSubject, and concObserver fields in ObserverPattern check are ClassAdapter instance variables that are only set in certain circumstances. When not set, they are null objects without a legitimate home that are checked for in the conditional statements (line 46 & 58).

###### Before Refactoring Snipped:
![BeforeTempField](https://user-images.githubusercontent.com/84500350/233226861-20cb283a-a7fa-4248-90fd-9909bc62c660.PNG)

###### Solution
 The Introduce Null Object solution will be used to create a legitimate null object instead of keeping the instance variables uninstantiated. In doing so, code will be pulled into their respective classes to eliminate the conditional.

###### Test Cases  
The existing test cases for the program ensure that the former functionality is still present.  