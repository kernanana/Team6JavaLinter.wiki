

# Architectural Drivers

  

## **Design Purpose**

Based on the original intent of CSSE374, our linter is designed for the use of our client Dr. Yiji who is a professor of CSSE374 at Rose-Hulman Institute of Technology. In CSSE375, the goal is to refactor the codebase for readability and the work of future features easier. Our main goals will be to:

*   Refactor Bad Code Smells
    
*   Maintain a functional product with flexible design for future iterations

*   Quickly create new features to gain feedback
    
We will focus on sticking to these goals to avoid feature creep.

Though linters are very common and necessary for almost all text editor products, a design linter is yet to be heard of on the market, so we are working in the novel domain. In doing so, we will be creating a mainly greenfield system.
  

## **Quality Attributes**

For this iteration, the quality attributes are categorized as nonfunctional requirements below:


Category: Performance, Usability

* Learnability: New users will be able to configure and use the software within 30 minutes 
* Latency: System will be designed to evaluate one design at a time. The linter will return an output in less than 15 seconds.

  

## **Primary Functionality**

As of March 31st, 2023, features are not comprehensive

As a design linter, the functional goal of our program is to flag bad code smells, stylistic design errors, suspicious constructs when given a Java Project. The main goal of this program is to help software engineers create good Java design by flagging suspicious areas for reconsideration. Additionally the program could be used as a supplementary tool for Software Design graders – primarily to direct a graders attention to areas of suspicion.

  

Features besides Linter Checks

*   UI component
    
*   Compile a list of design patterns identified

*   PlantUML class diagram generation   

*   Output report as a txt file
  

## **Architectural Concerns**

*   breaking up the features amongst our team
*   displaying the issues our linter detects
*   designing the UI

  

## **Constraints**

technical constraint: 
* We are required to use Java
* We are required to use GitHub
* We are required to keep documentation for grading purposes


non-technical: 
* Team members must contribute equally
* Document all features/sources/refactorings (GitWiki for Graders and Google Drive for Developers)
* Flexible to using another library in place of ASM

## **Reference Architectures**
Rich Client Reference Architecture
