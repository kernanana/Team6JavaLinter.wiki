# Milestone 3 - Testing Plan

## Unit Tests
### AdapterTests
* testLoadBytes()
* testCreatesAdapter()
* testClassAdapterHasAllInfo()

### DataClassTests
* TestDataClasswithGetters()
* TestDataClasswithGettersAndSetters()
* TestDataClasswithOnlyFields()
* TestNotADataClass() 

### DecoratorPatternTests
* hasPattern()
* doesntExtend()
* doesntHaveFieldInstance()

### EqualsHashCodeCheckTests
* hasEqualsNoHashCode()
* hasHashCodeNoEquals()
* hasNeither()
* hasBoth()

### HollywoodPrincipleTests
* testDetectsPattern()
* testDetectsPatternObserver()
* testDetectsMultiplePattern()
* testDetectsNoViolation()

### InformationHidingCheckTests
* dataClassNotFlagged()
* noGetterSetters()
* GetterSetters()

### NamingConventionCheckTests
* badFields_Methods_FINALS()
* allGoodNames()
* badClassName()

### NoFinalizerTests
* testDetectsViolation()
* testDetectsNoViolation()

### ObserverPatternTests
* testCreateObserverPatternDetector()
* testCheckForObserverPattern()
* testCheckForInvalidObserverPattern()

### RedundantInterfaceTests
* testCheckRedundantInterfaceFail()
* testCheckRedundantInterfacePass()

### SingleResponsibilityCheckTests
* properlyFindsMedian()
* canUseSelectedAmount()
* canIdentifyIncorrectClassesWithMedian()
* canIdentifyIncorrectClassesWithSelectedAmount()
* doesNotCountPublicMethods()

### SingletonPatternTest
* noSingletonExists()
* EagerSingletonTest()
* LazySingletonTest()

### StrategyPatternTests
* testCreatesAdapter()
* testDetectsPattern()
* testDetectsNoPattern()

### OutputWriterTests
* TestOutputWriterEmptyString()
* TestOutputWriterPasses()
* TestOutputWriterWithMessage()


## Integration Tests
### LinterTests
* testLinterRedundantInterfaceCheckIntegration()
* testLinterIOException()

### NamingConventionAutoCorrectTests
* nothingToAutoCorrect()
* badClassNameAutoCorrect()
* badFields_Methods_FINALS_Autocorrect()

### PresentationTests
* TestReinitialize()
* TestReset()
* TestCountLines()
* TestIsPresentingCheck()
* TestReturnUIMessage()

### UMLParserTest
* parsesPublicConcreteClassAndMethods()
* parsesAbstractMethodsAndClassesAndPrivateMethodsAndExtensions()
* parsesInterfaceHasAEnumAndFields()
* parsesDependencies()

## Acceptance Tests
Note: Due to acceptance testing not being a focus of this class, our GUI tests are our only set of acceptance tests to ensure that the use cases can be followed.  

### GUITests
* testSetUpGUIFromConfigFile()
* testSelectAllChecksButton()
* testConfirmChecksButton()

