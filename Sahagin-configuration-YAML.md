Sahagin's all configurations are centralized on YAML format configuration file called "sahagin.yml".

## File location

By default, sahagin.yml is assumed to exist on the test execution current directory. In the case of Java or Groovy, this is project root directory.

If you want to change the directory path to sahagin.yml or file name itself, specify the path to Sahagin configuration file by `sahagin.configPath` system property as JVM argument.

If you use Maven, add maven-surefire-plugin argLine:

```xml
<build>
  <plugins>
    <plugin>
      <groupId>org.apache.maven.plugins</groupId>
      <artifactId>maven-surefire-plugin</artifactId>
      <configuration>
        <argLine>
          -Dsahagin.configPath={path to Sahagin configuration file}
        </argLine>
      </configuration>
    </plugin>
  </plugins>
</build>
```

If you use Gradle, add systemProperty value:

```Groovy
test {
  systemProperty 'sahagin.configPath', 'path to Sahagin configuration file'
}
```

If you use sahagin.jar file directly, add JVM argument:

```
-Dsahagin.configPath=<path to Sahagin configuration file>
```

In addition to the system property, if you use Jenkins Sahagin plug-in, you need to specify the path to Sahagin configuration file by Post-build Action **Publish Sahagin HTML report** configuration.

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
  testFramework: <test framework name>
groovy:
  testDir: <test code root directory>
  testFramework: <test framework name>
```

Sahagin configuration file is intended to be used by all language [Sahagin runtime libraries](Basic architecture).
- **common** key configurations are used for all languages.
- **java** key configurations are only used for Sahagin-Java runtime library.
- **groovy** key configurations are only used for Sahagin-Groovy runtime library.

### common key entries

|key|detail|
| ------------- | ------------- |
|*reportOutputDir*|Path to the HTML report output root directory. This path is absolute path or relative path from this YAML file.<ul><li>**type:** string</li><li>**required:** No</li><li>**default:** "sahagin-report"</li></ul>|
|*reportIntermediateDataDir*|Path to the [Sahagin intermediate data](Basic architecture) root directory. This path is absolute path or relative path from this YAML file.<ul><li>**type:** string</li><li>**required:** No</li><li>**default:** "sahagin-intermediate-data"</li></ul>|
|*userLocale*|Locale used in the report.<dl><dt>"system"</dt><dd>Decide locale from the system locale.</dd><dt>"en-US"</dt><dd>Use en-US locale.</dd><dt>"ja-JP"</dt><dd>Use ja-JP locale.</dd></dl><ul><li>**type:** string ("system" or "en-US" or "ja-JP")</li><li>**required:** No</li><li>**default:** "system"</li></ul>|
|*runTestOnly*|Used only for sahagin.jar or sahagin-groovy.jar. If true, sahagin.jar (or sahagin-groovy.jar) does not generate HTML report, only generates intermediate data. See [[Basic architecture]] for detail.<ul><li>**type:** boolean</li><li>**required:** No</li><li>**default:** false</li></ul>|

### java key entries

|key|detail|
| ------------- | ------------- |
|*testDir*|Path to the root directory of test Java files.<br>All test methods and methods annotated by @TestDoc must be located under this directory.<br>This path is absolute path or relative path from this YAML file.<ul><li>**type:** string</li><li>**required:** Yes for Sahagin-Java</li></ul>|
|*testFramework*|Sahagin assumes tests are executed by this test framework. Be aware of the case difference of values.<dl><dt>"jUnit4"</dt><dd>Assume all tests are executed by JUnit4.</dd><dt>"jUnit3"</dt><dd>Assume all tests are executed by JUnit3.</dd><dt>"testNG"</dt><dd>Assume all tests are executed by TestNG.</dd></dl><ul><li>**type:** string</li><li>**required:** No</li><li>**default:** "jUnit4"</li></ul>|

### groovy key entries

|key|detail|
| ------------- | ------------- |
|*testDir*|Path to the root directory of test Groovy files.<br>All test methods and methods annotated by @TestDoc must be located under this directory.<br>This path is absolute path or relative path from this YAML file.<ul><li>**type:** string</li><li>**required:** Yes for Sahagin-Groovy</li></ul>|
|*testFramework*|Sahagin assumes tests are executed by this test framework. Be aware of the case difference of values.<dl><dt>"jUnit4"</dt><dd>Assume all tests are executed by JUnit4.</dd><dt>"spock"</dt><dd>Assume all tests are executed by Spock.</dd></dl><ul><li>**type:** string</li><li>**required:** No</li><li>**default:** "spock"</li></ul>|