## Bad Code Smell 1 - Temporary Field
###### Description  
The subject, observer, concSubject, and concObserver fields in ObserverPattern check are ClassAdapter instance variables that are only set in certain circumstances. When not set, they are null objects without a legitimate home that are checked for in the conditional statements (line 46 & 58).

###### Before Refactoring Snipped:
![BeforeTempField](https://user-images.githubusercontent.com/84500350/233226861-20cb283a-a7fa-4248-90fd-9909bc62c660.PNG)
![image](https://user-images.githubusercontent.com/80486801/233318976-31532586-8871-4a48-a526-110852a3390e.png)


###### Solution
Extract class will be used here to give the variables a legitimate home instead. The new class created is named NullAdapter and its superclass now has an isAnObserver() method to check it is the "Null Object." Since the null conditional statement is used to call a method not belonging to ClassAdapter, Introducing a Null Object here would not help to get rid of the conditional.

###### After Refactoring
![AfterTempField](https://user-images.githubusercontent.com/84500350/233230869-6f824ce5-6f9d-4ad6-9071-b580b5246128.PNG)
![image](https://user-images.githubusercontent.com/80486801/233319103-75c88a1b-674f-4e7b-9ee8-abf81a0cf735.png)

###### Test Cases  
The test cases still passed 