## Bad Code Smell 1 - Temporary Field
###### Description  
The subject, observer, concSubject, and concObserver fields in ObserverPattern check are ClassAdapter instance variables that are only set in certain circumstances. When not set, they are null objects without a legitimate home that are checked for in the conditional statements (line 46 & 58).

###### Before Refactoring Snippet:
![BeforeTempField](https://user-images.githubusercontent.com/84500350/233226861-20cb283a-a7fa-4248-90fd-9909bc62c660.PNG)

###### Solution
Extract class will be used here to give the variables a legitimate home instead. The new class created is named NullAdapter and its superclass now has an isAnObserver() method to check it is the "Null Object." Since the null conditional statement is used to call a method not belonging to ClassAdapter, Introducing a Null Object here would not help to get rid of the conditional.

###### After Refactoring
![AfterTempField](https://user-images.githubusercontent.com/84500350/233230869-6f824ce5-6f9d-4ad6-9071-b580b5246128.PNG)

###### Test Cases  
The existing test cases in ObserverPatternTests ensure that the former functionality is still present.  



## Bad Code Smell 2 - Code Duplication
###### Description  
Many tests in this project contained code duplication which bloats the code and makes it much longer than needed.

###### Before Refactoring Snipped:
![image](https://user-images.githubusercontent.com/80486801/233316728-43806005-bfca-4cc7-9102-5515043d48c4.png)
![image](https://user-images.githubusercontent.com/80486801/233318976-31532586-8871-4a48-a526-110852a3390e.png)

###### Solution
Extracting methods where the code duplication occurred fixed the problem. The JUnit @BeforeEach annotation was also used to extract duplicated setup code from multiple tests.

###### After Refactoring
![image](https://user-images.githubusercontent.com/80486801/233318141-01610fe3-2e07-472a-94c3-84fe2019f352.png)
![image](https://user-images.githubusercontent.com/80486801/233319103-75c88a1b-674f-4e7b-9ee8-abf81a0cf735.png)

###### Test Cases  
All relevant test cases still passed after the refactor.

## Bad Code Smell 3 - Long Methods
###### Description   
The PlantClassUMLParser had a few methods that were still quite long and doing quite more than they should have been.

###### Before Refactoring Snipped:
![Long Method-before1](https://user-images.githubusercontent.com/73717973/233454358-cd188805-c0b2-47a1-a745-df1e9618b1c2.jpg)
![Long Method-before2](https://user-images.githubusercontent.com/73717973/233454401-7c8d4b46-b82c-40b4-8345-b2f4b55d239d.jpg)

###### Solution
 To remedy the long methods, numerous new methods were extracted out of the large parseUML method to ensure that the size of parseUML was small and only doing the one thing it needed to do: parse the UML.

###### After Refactoring  
![Long Method-after](https://user-images.githubusercontent.com/73717973/233454444-bca22f1c-ebc9-4aec-a44f-aaede410495c.jpg)

###### Test Cases  
 The existing test cases created for this milestone and previous ones ensured that the functionality of PlantClassUMLParser did not change.  


## Integration Test - Linter Class
###### Description
While the program had many tests for the individual tests, it did not have one for the Linter class itself. Thus an integration test was needed in order to test the Linter and all of the pieces it used.

###### Code Snippet
![image](https://user-images.githubusercontent.com/80486801/233321892-4b66972e-4078-47dd-9aa1-23dcb6872281.png)

# Test Case Refactorings

## Test Refactor 1 - Duplication between Tests  
###### Description   
Throughout most of our tests for our checks, there was a large amount of code duplication between tests mainly involved with the test setup.    

###### Before Refactoring Snippet:
![DuplicateCode-Before](https://user-images.githubusercontent.com/73717973/233454501-dc671712-75e5-40ef-91bd-2b1a90935f16.jpg)

###### Solution
 To resolve the code duplication, a new setUpCheckData method was extracted from the duplicated code to allow the tests to make a call to the new method without having to duplicate the 3+ lines of code in each check test.  

###### After Refactoring
![DuplicateCode-After](https://user-images.githubusercontent.com/73717973/233454519-a5a79d2d-3c26-4b75-b3d2-3a8ae308117f.jpg)


## Test Refactor 2 - Too Many Asserts
###### Description  
Throughout some of our tests, there were multiple instances of too many asserts being made, indicating the test was doing too much or asserting things were true or false that didn’t necessarily apply to the test.  

###### Before Refactoring Snippet:
![TooManyAsserts-Before](https://user-images.githubusercontent.com/73717973/233454553-f569be3c-8ba1-44ee-a86d-30146e2b71d9.jpg)

###### Solution
 To fix this, the asserts that weren’t entirely relevant to the test at hand were removed, i.e. an assert to ensure the check name was correct in the linter. Additionally, to fix the large number of asserts in some tests, they were reformulated to assert throughout a loop rather than numerous duplicated calls to assertTrue.

###### After Refactoring  
![TooManyAsserts-After](https://user-images.githubusercontent.com/73717973/233454564-139cc59e-0296-48da-9d38-099e7f6b9873.jpg)

## Test Refactor 3 - Invisible Test Fixture
###### Description
The setUpCheckData() method is used to give properties to the CheckData class without being readily viewable to the tester in case it fails. The invisible setup instantiates variables that are not important for this test and fill it with too much information, but are needed to be for the code to compile.

###### Before Refactoring Snippet
![InvisibleSetUp](https://user-images.githubusercontent.com/84500350/233458218-2f4dd774-b357-4025-8411-d3061a3be12c.PNG)

###### Solution
A polymorphic call seam was introduced to get rid of the invisible set up. The seam was created by creating an interface called CheckDataInterface for the existing CheckData class so that a MockCheckData class could be used for testing. The parameters of checks were changed from CheckData to CheckDataInterface -- CheckData is used in production code, but MockCheckData is used for testing. The MockCheckData class handles the initialization of variables that was previously in the invisible set up.

###### After Refactoring Original Snippet
![AfterInvisibleSetUp](https://user-images.githubusercontent.com/84500350/233467037-35644d68-c2dd-4e7d-9903-55195dd7e40a.PNG)
###### Refactoring to incorporate a Polymorphic Call Seam
![PolymorphicCallSeam](https://user-images.githubusercontent.com/84500350/233467925-18102a42-e731-4031-b528-3539dc7c4d0e.PNG)
###### Test Cases
The existing test cases in ObserverPatternTests ensure that the former functionality is still present.  

## Test Refactor 4 - Too Many Asserts  
###### Description
Proportionally, there are too many asserts in these Test Classes for their size. Upon failure, it will be difficult to tell the exact reason for the test's existence and will make readability difficult when refactoring.

###### Before Refactoring Snippet
![BeforeTooManyAsserts](https://user-images.githubusercontent.com/84500350/233450823-c6586a5a-6351-4968-83b2-1027a926a331.PNG)

###### Solution
Asserts that were not necessary (not increasing code coverage) were removed since they were cluttering readability. Asserts that were leftover were put into smaller, separate tests. By focusing on testing the most important functionality of a system and breaking tests into smaller, more focused tests, equal code coverage was achieved with fewer assertions.

###### After Refactoring
![AfterTooManyAsserts](https://user-images.githubusercontent.com/84500350/233452979-d94eae8b-4737-4a72-8e06-81c7a9aabbdc.PNG)
![AfterTooManyAsserts2](https://user-images.githubusercontent.com/84500350/233452935-87f51d8f-f2c5-499d-a618-079962791493.PNG)

###### Test Cases
Both existing and new tests in Singleton pattern tests:
- EagerSingletonTest_hasPassedIsTrue
- EagerSingletonTest_DisplayLineWhenFound
- LazySingletonTest_hasPassedIsTrue
- LazySingletonTest_DisplayLineWhenFound





