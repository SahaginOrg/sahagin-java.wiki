Sahagin's all configurations are centralized on YAML format configuration file called "sahagin.yml".

### File location

By default, sahagin.yml is assumed to exist on the test execution current directory, that is, Java project root directory.

If you want to change the directory path to sahagin.yml or file name itself:

- Specify the path to Sahagin configuration file by -javaagent option.
  ```
  -javaagent:<path to sahagin.jar>=<path to Sahagin configuration file>
  ```

- In addition to the -javaagent option, if you use Jenkins Sahagin plug-in, you need to specify the path to Sahagin configuration file by Post-build Action **Publish Sahagin HTML report** configuration.

### YAML structure

Configuration YAML structure is as below:

```yaml
java:
  testDir: <test code root directory>
  adapters: <adapter class names>
common:
  reportIntermediateDataDir: <intermediate data directory>
  reportOutputDir: <report directory>
  runTestOnly: <report generate flag>
  userLocale: <locale value>
```

Sahagin configuration file is intended to be used by all language Sahagin runtime libraries.**common** key configurations are used for all languages, and **java** key configurations are only used for Java Sahagin runtime library.

|key|detail|
| ------------- | ------------- |
|*formatVersion*|The format specification version number of this YAML file.<br>Usually, this number is the same as the version number of Sahagin release the format specification change has been introduced.<ul><li>**type:** string</li><li>**required:** Yes</li></ul>|
