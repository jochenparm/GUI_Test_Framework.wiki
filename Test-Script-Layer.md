# Test Script Layer

![Test Script Layer](http://i.imgur.com/PYcB92A.png)

Principle:  
The responsibility of the test script layer is to outline specific inputs and expected outputs for each test case.  

A properly designed and implemented ATI layer should result in quite brief and clean test scripts.  
In the ideal situation, the test script layer only contains data unique to each test case.  
As a result, test scripts rely only on the interface of the ATI and utility layers and this minimizes the refactoring effort in between different releases of the SUT.