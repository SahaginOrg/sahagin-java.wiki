Sahagin's all configurations are centralized on YAML format configuration file called "sahagin.yml".

## File location

By default, sahagin.yml is assumed to exist on the test execution current directory, that is, Java project root directory.

If you want to change the directory path to sahagin.yml or file name itself:

- Specify the path to Sahagin configuration file by -javaagent option.
  ```
  -javaagent:<path to sahagin.jar>=<path to Sahagin configuration file>
  ```

- In addition to the -javaagent option, if you use Jenkins Sahagin plug-in, you need to specify the path to Sahagin configuration file by Post-build Action **Publish Sahagin HTML report** configuration.

## YAML structure

Configuration YAML structure is as below:

```yaml
common:
  reportOutputDir: <report directory>
  reportIntermediateDataDir: <intermediate data directory>
  userLocale: <locale value>
  runTestOnly: <report generate flag>
java:
  testDir: <test code root directory>
  adapters: <adapter class names>
```

Sahagin configuration file is intended to be used by all language [Sahagin runtime libraries](Basic architecture).
- **common** key configurations are used for all languages.
- **java** key configurations are only used for Java Sahagin runtime library.

### common key entries

|key|detail|
| ------------- | ------------- |
|*reportOutputDir*|Path to the HTML report output root directory. This path is absolute path or relative path from this YAML file.<ul><li>**type:** string</li><li>**required:** No</li><li>**default:** "sahagin-report"</li></ul>|
|*reportIntermediateDataDir*|Path to the [Sahagin intermediate data](Basic architecture) root directory. This path is absolute path or relative path from this YAML file.<ul><li>**type:** string</li><li>**required:** No</li><li>**default:** "sahagin-intermediate-data"</li></ul>|
|*userLocale*|Locale used in the report.<dl><dt>"system"</dt><dd>Decide locale from the system locale.</dd><dt>"en-US"</dt><dd>Use en-US locale.</dd><dt>"ja-JP"</dt><dd>Use ja-JP locale.</dd></dl><ul><li>**type:** string ("system" or "en-US" or "ja-JP")</li><li>**required:** No</li><li>**default:** "system"</li></ul>|
|*runTestOnly*|Used only for sahagin.jar. If true, sahagin.jara does not generate HTML report, only generates intermediate data. See [[Basic architecture]] for detail.<ul><li>**type:** boolean</li><li>**required:** No</li><li>**default:** false</li></ul>|

### java key entries

|key|detail|
| ------------- | ------------- |
|*testDir*|Path to the root directory of test Java files.<br>All test methods and methods annotated by @TestDoc must be located under this directory.<br>This path is absolute path or relative path from this YAML file.<ul><li>**type:** string</li><li>**required:** Yes</li></ul>|
|*adapters*|Qualified class names of the adapters required when you use various test frameworks.<br>You don't need to set any adapter when you use JUnit4 and Selenium WebDriver, since the adapters for these frameworks are automatically set to Sahagin.<br>Other framework requires some adapter. For examlpe, if you use [Fluentlenium](https://github.com/FluentLenium/FluentLenium) with Sahagin, you need to set "org.sahagin.runlib.external.adapter.fluentlenium.FluentleniumAdapter".<br>You can also set any [[Adapter]] you created.<ul><li>**type:** string list</li><li>**required:** No</li></ul>|
