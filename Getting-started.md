## 1. sahagin.jar dependency and JVM argument setting

### If you use Maven

Add dependency to your pom.xml file and add test execution JVM argument.

```xml
  <properties>
    <!-- use the current latest version --> 
    <sahagin.version>0.3</sahagin.version>
  </properties>
  ...
  <dependencies>
    <dependency>
      <groupId>org.sahagin</groupId>  
       <artifactId>sahagin</artifactId>  
       <version>${sahagin.version}</version> 
    </dependency>
  </dependencies>
  ...
  <plugins>
    <plugin>
      <groupId>org.apache.maven.plugins</groupId>
      <artifactId>maven-surefire-plugin</artifactId>
      <version>2.18(or any other version)</version>
      <configuration>
        <argLine>
          -javaagent:${settings.localRepository}/org/sahagin/sahagin/${sahagin.version}/sahagin-${sahagin.version}.jar
        </argLine>
      </configuration>
    </plugin>
  </plugins>
```

### If you use Gradle
Add dependency to your build.gradle file and add test execution JVM argument.

```groovy
// use the current latest version
def sahaginVersion = '0.3'

...

dependencies {
    compile 'org.sahagin:sahagin:' + sahaginVersion
}

...

test {
    doFirst {
        // search sahagin jar file in the local cache
        def sahaginJar = project.configurations.testCompile.find {
            it.name == 'sahagin-' + sahaginVersion + '.jar'
        }
        jvmArgs '-javaagent:' + sahaginJar
    }
}

```

### If you use jar file directory
Download sahagin-0.3.zip from [here](https://github.com/SahaginOrg/sahagin-java/releases) and add all jar files in the zip file to the Java class path.

You must add JVM argument "-javaagent:\<path to sahagin.jar\>" when you run JUnit tests.

## 2. Add annotations
Add @Page annotations to your page object class declarations, and add @TestDoc annotations to your page object methods or any other methods.

```java
import org.sahagin.runlib.external.Page;
import org.sahagin.runlib.external.TestDoc;

@Page("Contact page")
public class ContactPage {
    
    @TestDoc("set name '{name}'")
    public void setName(String user) {
        ....
    }
    
    @TestDoc("name")
    public String getName() {
        ....
    }

    @TestDoc("set mail address '{0}'")
    public void setMain(String email) {
        ....
    }

    ....
}
```

- Methods or classes without the annotations are also displayed on the Sahagin report, so you don't need to add the annotations to all your classes and methods.
- Use {parameter name} or {parameter index start from 0} to include method argument information in @TestDoc
- @TestDoc description of the get methods such as "getName" method should be noun such as "name" rather than verb such as "get name". Then, "assertEquals(contactPage.getName(), 'user A')" becomes "check that name equals to 'user A'", for example.

## 3. Add single statement to the test set up method

Set a WebDriver instance used to take screen captures.

Set up WebDriver instance used in each test to WebDriverAdapter.setAdapter method on JUnit @Before method or other test set up method.

```java
import org.sahagin.runlib.external.adapter.webdriver.WebDriverAdapter;

public class SampleTest {

  @Before
  public void setUp() {
      wd = new FirefoxDriver();
      WebDriverAdapter.setAdapter(wd);
      ...
  }
}
```

This instance is used to take screen captures.

## 4. Create configuration file sahagin.yml
Create a file "sahagin.yml" on the Java project root directory.

Then change the "testDir" value to the directory your test files are located.

```yaml
# Sahagin configuration file written by YAML style.

java:
  # Root directory of test Java files
  # (absolute path or relative path from this YAML file).
  # All methods and classes annotated by @Page or @TestDoc 
  # must be located under this directory.
  testDir: src/test/java
```

## 5. Run test and generate report
Run your JUnit tests.

### If you use Maven

Run "mvn test" with your pom.xml.

Note that Maven executes only tests whose file names are "Test*.java" or "*Test.java" or "*TestCase.java" by default.

### If you use Gradle

Run "gradle test" with your build.gradle.

### If you use jar file directory

Run test with the javaagent argument.

### Test result report

The HTML report sahagin-rerpot/index.html is generated on the sahagin.yml directory after the test run.

<!-- <p><a href="https://raw.github.com/wiki/sahaginOrg/sahagin-java/images/SahaginEclipseProject.jpg"><img src="https://raw.github.com/wiki/sahaginOrg/sahagin-java/images/SahaginEclipseProject.jpg" align="left" height="300px" /></a></p> -->

## 6. Set up Jenkins plug-in

1. Open **Manage Jenkins** > **Manage Plugins** > **Available**
2. Find **Sahagin Plugin** and install it. The latest version of the plugin is 0.2.5
3. Restart Jenkins.
4. Open project configuration page.
5. Add Post-build Action **Publish Sahagin HTML report**.
6. If you have added Post-build Action **Publish JUnit test result report**, add Additional test report feature **Add Sahagin test report link to each test result**.
7. Run your JUnit tests on Jenkins with your pom.xml or build.gradle.
8. You will find Sahagin HTML report link on the project test result.