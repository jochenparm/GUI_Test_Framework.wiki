# Layered Framework Architecture

![Layered architecture](http://i.imgur.com/0Hzl8P8.png)

Principle:  
The architecture of the test framework is layered and consists of 3 horizontal and one vertical layers.  

Horizontal layers:

1. [Automation Tool Layer][AutomationToolLayerLink]

2. [Application Testing Interface (ATI) Layer][ATILayerLink]

    * [Functional Library Sublayer][FunctionalLibrarySublayerLink]

    * [UI Map Sublayer][UIMapSublayerLink]

3. [Test Script Layer][TestScriptLayerLink]

Vertical layer:

1. [Framework Utilities Layer][FrameworkUtilitiesLayerLink]
 
These layers of abstraction in the architecture separate responsibilities, give flexibility to the framework and greatly reduce the maintenance and refactoring effort.

As long as we create implementation-agnostic interfaces between the different layers, the underlying implementation of each one can be completely overhauled without impacting the others.  
This gives us the flexibility to, for example, swap out the 3rd party automation tool with a completely different one or something that was developed in-house with relative ease.  
It also means that, in case of a significant change in UI of the SUT (system-under-test), we'd only have to refactor the UI Map sublayer while the business logic of the test scripts can remain untouched.

Initially, designing the framework in these different layers might seem like too large of a development effort.  
However, it is often the absence of a proper layered architecture that results in the stereotypically hard to maintain automated GUI test suite that gets abandoned in the midst of an ongoing project.  

It might sometimes tempting to break the insulation between these layers over the course of a project yet developers should refrain from doing so as it will greatly increase the maintenance effort of the test suite over time.  
Investing development effort in keeping these layers properly separated will pay off in the long term.  

[AutomationToolLayerLink]: https://github.com/jochenparm/GUI_Test_Framework/wiki/Automation-tool-layer
[ATILayerLink]: https://github.com/jochenparm/GUI_Test_Framework/wiki/Application-Testing-Interface-Layer
[TestScriptLayerLink]: https://github.com/jochenparm/GUI_Test_Framework/wiki/Test-Script-Layer
[FunctionalLibrarySublayerLink]: https://github.com/jochenparm/GUI_Test_Framework/wiki/Functional-Library-Sublayer
[UIMapSublayerLink]: https://github.com/jochenparm/GUI_Test_Framework/wiki/UI-Map-Sublayer
[FrameworkUtilitiesLayerLink]: https://github.com/jochenparm/GUI_Test_Framework/wiki/Framework-Utilities-Layer