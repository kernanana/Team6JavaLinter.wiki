## Bad Code Smell 7: Long Parameter List

###### Description
The method ‘autocorrect()’ in NamingConventionAutoCorrect has a long list of parameters as inputs. 
###### Before refactoring snippet:
![Smell7](https://user-images.githubusercontent.com/84500350/228916096-adaac440-1dec-4719-add4-c5446c94cd30.png)

###### After refactoring snippet:
![solution7](https://user-images.githubusercontent.com/84500350/228916236-1830ccc6-1764-4000-b756-894f65412180.png)

###### Solution:
The initial parameter list for autocorrect() was made up of too many disparate subparts that were related by being bad names that needed to be changed. These subparts could be combined into one object that preserved the data and could be managed all at once.

Instead of a long list of parameters, a single AutoCorrectDataHolder parameter replaces most of them – extra functionality was added to AutoCorrectDataHolder to prevent it from becoming a data class code smell. To keep functionality, classes will now need to load information in the AutoCorrectDataHolder before calling autocorrect(). 
Test Cases:
Test Cases in NamingConventionAutoCorrectTests:
nothingToAutoCorrect()
badClassNameToAutoCorrect()
badFields_Methods_FINALs_Autocorrect()

## Bad Code Smell 8: Data Class

###### Description
The UserOptions and Presentation Information classes exhibit the ‘data class’ bad code smell with no only public variables and no methods.

###### Before refactoring snippet:
![smell8](https://user-images.githubusercontent.com/84500350/228917845-25d7a960-1a25-4ddc-993f-c2248a662e55.PNG)

###### After refactoring snippet:
![solution8](https://user-images.githubusercontent.com/84500350/228918309-89d933da-da08-4097-93af-342e779909a2.PNG)

###### Solution:
Since ‘PresentationInformation’ is a data class with only fields with public access the remedy is to examine client usage patterns and make ‘PresentationInformation’ responsible for some of its behaviors. To do so, methods that use ‘PresentationInformation’ behavior were added as shown above. An example on how client usage was refactored is shown below. Additionally, public methods were converted into private methods with getters and setters to access this field data. Overall, this refactoring enforces higher cohesion and encapsulation in our code.

###### Example of Client Refactoring
![clientsmell8](https://user-images.githubusercontent.com/84500350/228918770-2fa15f88-c236-4520-b970-f5d708b88a5a.PNG)

is transformed into

![solution8](https://user-images.githubusercontent.com/84500350/228918747-0e755476-4ac7-4fe8-8224-9d0f51a25575.PNG)

###### Test Cases:
All Test Cases in PresentationTests

## Bad Code Smell 9: Lazy Class
###### Description
The SourceStringReaderCreator is an extremely lazy class where its class is responsible for one method one line long; it is one less method call away from being the speculative generality code smell. The class is rarely used (its method is called once), is not responsible for anything, and does not have anything planned for it as a result of ambitious design – it ends up cluttering the readability and operating memory of the code instead.

###### Before refactoring snippet:
Lazy Class

![smell9](https://user-images.githubusercontent.com/84500350/228919632-c9f19f63-0c7a-4629-9188-81bbcf6df882.PNG)

Client calling Lazy Class

![clientsmell9](https://user-images.githubusercontent.com/84500350/228919649-bcb86dbe-2cc3-46fe-8852-81e08bd98520.PNG)

After refactoring snippet:

![solution9](https://user-images.githubusercontent.com/84500350/228920423-8ca9cb9c-b81b-4071-afdf-563c12cf054c.PNG)

Inline Class: Lazy Class is collapsed into its Caller


Solution:
By collapsing the logic of SourceStringReaderCreator into PlantUMLSourceStringReader, we are using the Inline Class solution to address this Lazy Class. The original SourceStringReaderCreator has been deleted to free up operating memory on the running machine and bandwidth in the mind of the developer.
Test Cases:
All Test Cases in UMLParserTest


