RunResults is [Sahagin intermediate data](Intermediate data format).
RunResults parent directory name must be "runResults".

## RunResults Definition

RunResults consist of many YAML files. All ancestor files under the RunResults parent directory are handled as YAML files whose contents represent the root method run result. The file for the not executed or skipped test is not required.
 
## Root method run result file

YAML format for the root method run result file is as below:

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
executionTime: <execution time>
```

|key|detail|
| ------------- | ------------- |
|*formatVersion*|The format specification version number of this YAML file.<br>See the one of [SrcTree definition](SrcTree) for detail.<ul><li>**type:** string</li><li>**required:** Yes</li></ul>|
|*rootMethodKey*|Unique key of the executed root method.<ul><li>**type:** string</li><li>**required:** Yes</li></ul>|
|*runFailures*|List of run failure information such as the error message and the error line. Currently, the length of this list must be 1 or 0. (multiple failures are not supported yet)<ul><li>**type:** [RunFailure](#runfailure-definition) list</li><li>**required:** No</li></ul>|
|*lineScreenCaptures*|List of screen capture files and code line informations.<br>This includes run failure screen capture information.<ul><li>**type:** [LineScreenCapture](#linescreencapture-definition) list</li><li>**required:** No</li></ul>|
|*executionTime*|The total millisecond time spent to execute this root method.<ul><li>**type:** integer</li><li>**required:** No (But current Sahagin-Java implementation always requires this entry..)</li></ul>|

## RunFailure definition

```yaml
message: <error message>
stackTrace: <error stack trace string>
stackLines:
- <StackLine definition>
- <StackLine definition>
- ...
```

|key|detail|
| ------------- | ------------- |
|*message*|Error message string for this run failure.<ul><li>**type:** string</li><li>**required:** No</li></ul>|
|*stackTrace*|Stack trace string for this run failure.<br>The format of this string is arbitrary.<ul><li>**type:** string</li><li>**required:** No</li></ul>|
|*stackLines*|Structured stack trace information of this run failure.<br>The top element of this list represents the stack top code line, which is most recently called code line.<br>If some lines in the failure stack trace do not exist in SrcTree (this is often the case), they are ignored or skipped, and only lines which exist in SrcTree are added to "stackLines".<ul><li>**type:** [StackLine](#stackline-definition) list</li><li>**required:** No</li></ul>|

## LineScreenCapture definition

LineScreenCapture is the pair of the screen capture file path and code line the screen capture has been taken.

```yaml
path: <path to screen capture file>
stackLines:
- <StackLine definition>
- <StackLine definition>
- ...
executionTime: <execution time>
```

|key|detail|
| ------------- | ------------- |
|*path*|Absolute path to screen capture file. Don't specify relative path since RunResults directory can be moved or copied.<br>The screen capture should be taken after the code line action has been executed, not before.<ul><li>**type:** string</li><li>**required:** Yes</li></ul>|
|*stackLines*|Structured stack trace information for the code line this screen capture has been taken.<br>The top element of this list represents the stack top code line, which is most recently called code line.<br>If some lines in the stack trace do not exist in SrcTree (this is often the case), these lines are ignored or skipped, and only lines which exist in SrcTree are added to "stackLines".<ul><li>**type:** [StackLine](#stackline-definition) list</li><li>**required:** Yes</li></ul>|
|*executionTime*|The total millisecond time spent to execute this line.<ul><li>**type:** integer</li><li>**required:** No (But current Sahagin-Java implementation always requires this entry..)</li></ul>|

## StackLine definition

StackLine is the code line for the method body specified by the method key and its code body index.

```yaml
methodKey: <method key>
codeBodyIndex: <method code body index>
line: <code line number>
```

|key|detail|
| ------------- | ------------- |
|*methodKey*|Unique key of the method whose code body contains this StackLine.<ul><li>**type:** string</li><li>**required:** Yes</li></ul>|
|*codeBodyIndex*|The method code body index for this StackLine.<ul><li>**type:** integer</li><li>**required:** Yes</li></ul>|
|*line*|Source code line number of this StackLine. This number starts with 1.<ul><li>**type:** integer</li><li>**required:** Yes</li></ul>|