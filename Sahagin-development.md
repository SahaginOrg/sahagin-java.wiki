## Basic architecture

Sahagin can handle various programming languages and test frameworks in a unified way.

<img src="https://raw.github.com/wiki/sahaginOrg/sahagin-java/images/SahaginArchitecture.jpg" height="500px"/>

The Sahagin runtime library for each language and frameworks generate specified format intermediate data, and sahagin.jar generates HTML report from the data.

Currently, only Java Sahagin runtime library is implemented in the sahagin.jar.

### sahagin.jar

sahagin.jar inclues Java runtime library and report generator.

- If executes test code with sahagin.jar javaagent command line argument, the intermediate data and HTML report are generated.
- If set true to the sahagin.yml entry common > runTestOnly, and execute test code with sahagin.jar javaagent command line argument, only the intermediate data is generated. HTML report is not generated.



### Jenkins Sahagin Plug-in