## Basic architecture

Sahagin can handle various programming languages and test frameworks in a unified way.

<img src="https://raw.github.com/wiki/sahaginOrg/sahagin-java/images/SahaginArchitecture.jpg" height="450px"/>

The Sahagin runtime library for each language and frameworks generate specified format intermediate data, and sahagin.jar or sahagin-standalone.jar generates HTML report from the data.

Currently, Sahagin runtime library except for Java is not implemented yet.

### sahagin.jar

sahagin.jar inclues Java runtime library and report generator.

- If executes test code with sahagin.jar javaagent command line argument, the intermediate data and HTML report are generated.
- If set true to the common > runTestOnly entry of sahagin.yml, and execute test code with sahagin.jar javaagent command line argument, only the intermediate data is generated. HTML report is not generated.

### sahagin-standalone.jar

sahagin-standalone.jar is standalone executable jar to generate HTML report. This jar is intended to be used mainly with the runtime libraries other than Java.

### Jenkins Sahagin Plug-in

This plug-in generates HTML report from the intermediate data, and adds the link to the HTML report to the Jenkins build result page.

This means that if you run test with sahagin.jar and Jenkins Sahagin plug-in, HTML report generating operation is executed twice. If you feel this is wasteful, skip sahagin.jar HTML report generation by specifying runTestOnly flag in sahagin.yml.

## intermediate data format

The intermediate data consists of "SrcTree" and "RunResults".

- "SrcTree" is single YAML file which represents test code architecture. This tree does not include any runtime information, and can be generated statically from the test code.
- "RunResults" are YAML files which represent the run time information of each test method such as screen capture path, error stack lines, and so on.

### SrcTree

SrcTree YAML format is as below:

```yaml
formatVersion: <Version number>
rootMethodTable:
  methods:
  - <Method definition>
  - <Method definition>
  ...
subMethodTable:
  methods:
  - <Method definition>
  - <Method definition>
  ...
rootClassTable:
  classes:
  - <Class definition>
  - <Class definition>
  ...
subClassTable:
  - <Class definition>
  - <Class definition>
  ...
```

- **formatVersion**  
  The intermediate data is not for persistence, and its format specification and related logics can be changed without backward compatibility. "formatVersion" represents the format specification version number of this YAML file. Usually, this number is the same as the version number of Sahagin release this format change has been introduced.
- **rootMethodTable**   
  In Sahagin, test method is called "root method", which means the root element of the SrcTree tree structure, and "rootMethodTable" contains all root method definitions. The definition of the test method varies with the test framework. For example, method annotated with @Test annotation is regarded as test method for JUnit4.
- **subMethodTable**   
  The method which is annotated with @TestDoc annotation (or any other TestDoc marker. This depends on the implementation of the Sahagin runtime library) and not root method is called "sub method".
- **rootClassTable**   
  The class which has root method is called "root class".
- **subClassTable**   
  The class which has sub method but does not have any root method is called "sub class".

### Class definition in SrcTree

YAML format of Class definition in SrcTree is as below:

```yaml
key: <class key (unique)>
qname: <qualified class name (unique)>
testDoc: <class description>
type: <class type>
methodKeys: <method keys>
```

### Method definition in SrcTree

YAML format of Method definition in SrcTree is as below:

```yaml
classKey: <class key>
key: <method key (unique)>
name: <not qualified method name (non-unique)>
testDoc: <method description>
capture: <capture style>
argVariables: <argument variable names>
codeBody:
  - <CodeLine definition>
  - <CodeLine definition>
  ...
```

### SrcTree and RunResults example