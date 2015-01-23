## Basic architecture

Sahagin can handle various programming languages and test frameworks in a unified way.

<img src="https://raw.github.com/wiki/sahaginOrg/sahagin-java/images/SahaginArchitecture.jpg" height="450px"/>

The Sahagin runtime library for each language and test frameworks generate specified format intermediate data, and sahagin.jar or sahagin-standalone.jar generates HTML report from the data.

Currently, Sahagin runtime library is implemented only for Java.

### sahagin.jar

sahagin.jar inclues Java runtime library and report generator.

- If executes test code with sahagin.jar javaagent command line argument, the intermediate data and HTML report are generated.
- If set true to the common > runTestOnly entry of sahagin.yml, and execute test code with sahagin.jar javaagent command line argument, only the intermediate data is generated. HTML report is not generated.

### sahagin-standalone.jar

sahagin-standalone.jar is standalone executable jar to generate HTML report. This jar is intended to be used mainly with the Sahagin runtime libraries other than Java.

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
formatVersion: <version number>
rootMethodTable:
  methods:
  - <Method definition>
  - <Method definition>
  - ...
subMethodTable:
  methods:
  - <Method definition>
  - <Method definition>
  - ...
rootClassTable:
  classes:
  - <Class definition>
  - <Class definition>
  - ...
subClassTable:
  classes:
  - <Class definition>
  - <Class definition>
  - ...
```

|key|detail|
| ------------- | ------------- |
|*formatVersion*|The format specification version number of this YAML file.<br>Usually, this number is the same as the version number of Sahagin release the format specification change has been introduced.<ul><li>**type:** string</li><li>**required:** Yes</li></ul>|
|*rootMethodTable*|In Sahagin, test method is called "root method", which means the root element of the SrcTree tree structure, and "rootMethodTable" contains all root method definitions.The definition of the test method varies with the test framework. For example, method annotated with @Test annotation is regarded as test method for JUnit4.<ul><li>**type:** map</li><li>**required:** No</li></ul>|
|*subMethodTable*|The method which is marked as TestDoc (For example, annotated with @TestDoc annotation in Java. This depends on the implementation of the Sahagin runtime library) and not root method is called "sub method".<ul><li>**type:** map</li><li>**required:** No</li></ul>|
|*rootClassTable*|The class or interface which has root method is called "root class".<ul><li>**type:** map</li><li>**required:** No</li></ul>|
|*subClassTable*|The class or interface which has sub method but does not have any root method is called "sub class".<ul><li>**type:** map</li><li>**required:** No</li></ul>|

If **required** value is "No", the entry can be omitted and the value can be null.

If a method on a superclass is overridden on the subclass of the superclass, both the overridden method and the overriding method must be included in the method table, and both the superclass and subclass must be included in the class table. If the superclass is extended but the method is not overridden, only the overriding method on subclass must be included in the method table.

### Class definition in SrcTree

```yaml
key: <class key (unique)>
qname: <qualified class name (unique)>
type: <class type>
testDoc: <class description>
methodKeys: <method keys>
```

|entry|description|
| ------------- | ------------- |
|*key*|Unique key for this class (or interface). This key is arbitrary, but must be unique in all root classes and sub classes.<ul><li>**type:** string</li><li>**required:** Yes</li></ul>|
|*qname*|Qualified name of this class (or interface).<br>Qualified name has a format `<dot separated package name or namespace>.<simple class name>`. Package name or namespace part varies with programming language and test framework.<br>Qualified name of the class must be unique in all root classes and sub classes.<ul><li>**type:** string</li><li>**required:** Yes</li></ul>|
|*type*|<dl><dt>"page"</dt><dd>This class is marked as Page by @Page annotation or any other marker.</dd><dt>"class"</dt><dd>Other.</dd></dl>If this class is not marked but the superclass is marked, use the superclass marker as the one of this class.<ul><li>**type:** string ("page" or "class")</li><li>**required:** No</li><li>**default:** "class"</li></ul>|
|*testDoc*|Description of this class specified by the TestDoc or Page marker.<br>If this class is not marked but the superclass is marked, use the superclass marker as the one of this class (But this behaviour is not implemented yet even on Java Sahagin runtime library. See [#3](/SahaginOrg/sahagin-java/issues/3)).<ul><li>**type:** string</li><li>**required:** No</li></ul>|
|*methodKeys*|Unique key list of the all methods defined on this class.<br>This list does not include the methods defined on the superclass of this class.<ul><li>**type:** string list</li><li>**required:** No</li></ul>|

### Method definition in SrcTree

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
  - ...
```

|entry|description|
| ------------- | ------------- |
|*classKey*|Unique key of the class on which this method is defined.<ul><li>**type:** string</li><li>**required:** Yes</li></ul>|
|*key*|Unique key for this method. This key is arbitrary, but must be unique in all root methods and sub methods.<ul><li>**type:** string</li><li>**required:** Yes</li></ul>|
|*name*|Non-qualified simple name of this method.<br>This name is not always unique, especially in case method overload.<ul><li>**type:** string</li><li>**required:** Yes</li></ul>|
|*testDoc*|Description of this method specified by the TestDoc marker.<br>If this method is not marked but the super method is marked, use the super method marker as the one of this method (But this behaviour is not implemented yet even on Java Sahagin runtime library. See [#3](/SahaginOrg/sahagin-java/issues/3)).<ul><li>**type:** string</li><li>**required:** No</li></ul>|
|*capture*|Screen capture setting.<br>Screen capture is taken when sub method call has finished or when test has failed.<dl><dt>"thisLine"</dt><dd>Screen capture is not taken while stepping into the method body except error screen capture. Error screen capture should be taken even while stepping into the "thisLine" method.</dd><dt>"stepIn"</dt><dd>Screen capture is taken even while stepping into the method body. If you want to take screen capture recursively, specify "stepIn" for each method call step.</dd></dl><ul><li>**type:** string ("thisLine" or "stepIn")</li><li>**required:** No</li><li>**default:** "thisLine" is default since taking too many screen captures makes test slower.</li></ul>|
|*argVariables*|List of the argument variable name of this method.<ul><li>**type:** string list</li><li>**required:** No</li></ul>|
|*codeBody*|List of the method body code line. Source code comment is not included.<ul><li>**type:** map list</li><li>**required:** No</li></ul>|

Methods in SrcTree always must be linked to some Class, and even if target programming language or test framework does not have the concept of the class, some pseudo class definition must be required according to the namespace or the directory hierarchy. This specification is mainly for the interoperability with Jenkins JUnit output XML format.

### CodeLine definition in SrcTree

Each code line for single statement.

```yaml
startLine: <code start line number>
endLine: <code end line number>
code: <Code definition>
```

|entry|description|
| ------------- | ------------- |
|*startLine*|Star source code line number of this code line. This number starts with 1.<ul><li>**type:** integer</li><li>**required:** Yes</li></ul>|
|*endLine*|End source code line number of this code line. If a statement is multi-line statement, the CodeLine for this statement is single CodeLine, and the startLine and the endLine are different.<ul><li>**type:** integer</li><li>**required:** Yes</li></ul>|
|*code*|The actual content of this code line.<ul><li>**type:** map</li><li>**required:** Yes</li></ul>|

### Code definition in SrcTree

```yaml
original: <original source code>
type: <code line type>
```

|entry|description|
| ------------- | ------------- |
|*original*|Original source code.<ul><li>**type:** string</li><li>**required:** Yes</li></ul>|
|*type*|<dl><dt>"string"</dt><dd>String literal such as "ABC".</dd><dt>"method"</dt><dd>Invocation of sub method.</dd><dt>"arg"</dt><dd>Reference to the argument of the method this code body belongs to.</dd><dt>"unknown"</dt><dd>Other.</dd></dl><ul><li>**type:** string ("string" or "method" or "arg" or "unknown")</li><li>**required:** Yes</li></ul>|

### "string" type Code additional definition

If type of Code definition is "string", the definition has the below entries in addition to the standard Code definition entries.

```yaml
value: <string value>
```

|entry|description|
| ------------- | ------------- |
|*value*|The string value this string literal represents.<ul><li>**type:** string</li><li>**required:** Yes</li></ul>|

### "method" type Code additional definition

If type of Code definition is "method", the definition has the below entries in addition to the standard Code definition entries.

```yaml
methodKey: <string value>
args:
- <Code definition>
- <Code definition>
- ...
thisInstance: <Code definition>
```

|entry|description|
| ------------- | ------------- |
|*methodKey*|Unique key of the invoked sub method.<ul><li>**type:** string</li><li>**required:** Yes</li></ul>|
|*args*|Code definition list of the argument of this method invocation.<ul><li>**type:** map list</li><li>**required:** No</li></ul>|
|*thisInstance*|Code definition of the instance which invokes this method. If this method is static method and invoked with the class name, "thisInstance" represents the class name. If this method is invoked without any instance or class name, "thisInstance" value is null.<ul><li>**type:** map</li><li>**required:** No</li></ul>|

### "arg" type Code additional definition

If type of Code definition is "arg", the definition has the below entries in addition to the standard Code definition entries.

```yaml
argIndex: <method argument index>
```

|entry|description|
| ------------- | ------------- |
|*argIndex*|Index of the method argument this Code definition represents. The index number starts with 0.<ul><li>**type:** integer</li><li>**required:** Yes</li></ul>|

### RunResults

RunResults consist of many YAML files and parent directories containing the files. The directory structure is as below:

```
<RunResults top dir>
 |
 +-- <qualified root class name dir>
 |  |
 |  +-- <simple root method name YAML file>
 |  +-- <simple root method name YAML file>
 |  +-- ...
 |
 +-- <qualified root class name dir>
 |  |
 |  +-- ...
 ...
```

Each YAML file represents the test method run result. The YAML file for the not executed or skipped test is not required.
 
### Root method name YAML file for RunResults

YAML format for the root method name file is as below:

```yaml
formatVersion: <version number>
rootMethodKey: <method key>
runFailures:
- <RunFailure definition>
- <RunFailure definition>
- ...
lineScreenCaptures:
- <LineScreenCapture definition>
- <LineScreenCapture definition>
- ...
```

|entry|description|
| ------------- | ------------- |
|*formatVersion*|The format specification version number of this YAML file.<br>See the one of SrcTree definition for detail.<ul><li>**type:** string</li><li>**required:** Yes</li></ul>|
|*rootMethodKey*|Unique key of the executed root method.<ul><li>**type:** string</li><li>**required:** Yes</li></ul>|
|*runFailures*|List of run failure information such as the error message and the error line. Currently, the length of this list must be 1 or 0. (multiple failures are not supported yet)<ul><li>**type:** map list</li><li>**required:** No</li></ul>|
|*lineScreenCaptures*|List of screen capture files and code line informations.<br>This includes run failure screen capture information.<ul><li>**type:** map list</li><li>**required:** No</li></ul>|

### RunFailure definition in RunResults

```yaml
message: <error message>
stackTrace: <error stack trace string>
stackLines:
- <StackLine definition>
- <StackLine definition>
- ...
```

|entry|description|
| ------------- | ------------- |
|*message*|Error message string for this run failure.<ul><li>**type:** string</li><li>**required:** No</li></ul>|
|*stackTrace*|Stack trace string for this run failure.<br>The format of this string is arbitrary.<ul><li>**type:** string</li><li>**required:** No</li></ul>|
|*stackLines*|Structured stack trace information of this run failure.<br>The top element of this list represents the stack top code line, which is most recently called code line.<br>If some lines in the failure stack trace do not exist in SrcTree (this is often the case), they are ignored or skipped, and only lines which exist in SrcTree are added to "stackLines".<ul><li>**type:** map list</li><li>**required:** No</li></ul>|

### LineScreenCapture definition in RunResults

LineScreenCapture is the pair of the screen capture file path and code line the screen capture has been taken.

```yaml
path: <path to screen capture file>
stackLines:
- <StackLine definition>
- <StackLine definition>
- ...
```

|entry|description|
| ------------- | ------------- |
|*path*|Absolute path to screen capture file. Don't specify relative path since RunResults directory can be moved or copied.<ul><li>**type:** string</li><li>**required:** Yes</li></ul>|
|*stackLines*|Structured stack trace information for the code line this screen capture has been taken.<br>The top element of this list represents the stack top code line, which is most recently called code line.<br>If some lines in the stack trace do not exist in SrcTree (this is often the case), these lines are ignored or skipped, and only lines which exist in SrcTree are added to "stackLines".<ul><li>**type:** map list</li><li>**required:** Yes</li></ul>|

### StackLine definition in RunResults

StackLine is the code line for the method body specified by the method key and its code body index.

```yaml
methodKey: <method key>
codeBodyIndex: <method code body index>
line: <code line number>
```

|entry|description|
| ------------- | ------------- |
|*methodKey*|Unique key of the method whose code body contains this StackLine.<ul><li>**type:** string</li><li>**required:** Yes</li></ul>|
|*codeBodyIndex*|The method code body index for this StackLine.<ul><li>**type:** integer</li><li>**required:** Yes</li></ul>|
|*line*|Source code line number of this StackLine. This number starts with 1.<ul><li>**type:** integer</li><li>**required:** Yes</li></ul>|

### SrcTree and RunResults example