## Summary

Sahagin intermediate data consists of **SrcTree** and **RunResults** and screen capture files.

- **SrcTree** is single YAML file which represents test code architecture. This tree does not include any runtime information, and can be generated statically from the test code.
- **RunResults** are YAML files which represent the run time information of each test method such as screen capture path, error stack lines, and so on.
- Screen capture files are run time screen capture files linked from RunResults.

Intermediate data directory structure is as below:

```
<report intermediate data dir>/
 |
 +-- runResults/
 |   |
 |   ...
 |
 +-- captures/
 |   |
 |   ...
 |
 +-- srcTree
```

## SrcTree and RunResults example

JUnit test code:
```Java
package test;

import org.junit.Before;
import org.junit.Test;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.firefox.FirefoxDriver;
import org.sahagin.runlib.external.TestDoc;
import org.sahagin.runlib.external.adapter.webdriver.WebDriverAdapter;

public class SampleTest {
    WebDriver driver;
    
    @Before
    public void setUp() {
        driver = new FirefoxDriver();
        WebDriverAdapter.setAdapter(driver);
    }
    
    @TestDoc("go to page '{url}'")
    public void goToUrl(String url) {
        driver.get(url);        
    }

    @Test
    public void test() {
        goToUrl("http://***.com");
    }
}
```

Intermediate data directory:
```
<report intermediate data dir>/
 |
 +-- runResults/
 |   |
 |   +-- test.SampleTest/
 |      |
 |      +-- test
 |
 +-- captures/
 |   |
 |   +-- test.SampleTest/
 |      |
 |      +-- test/
 |         |
 |         +-- 001.png
 |
 +-- srcTree
```

YAML file "srcTree":
```yaml
formatVersion: '0.4'
rootMethodTable:
  methods:
  - classKey: Ltest/SampleTest;
    key: Ltest/SampleTest;.test()V
    name: test
    codeBody:
    - startLine: 26
      endLine: 26
      code:
        original: goToUrl("http://www.trident-qa.com");
        type: method
        methodKey: Ltest/SampleTest;.goToUrl(Ljava/lang/String;)V
        args:
        - original: '"http://***.com"'
          type: string
          value: 'http://***.com'
subMethodTable:
  methods:
  - classKey: Ltest/SampleTest;
    key: Ltest/SampleTest;.goToUrl(Ljava/lang/String;)V
    name: goToUrl
    testDoc: go to page '{url}'
    argVariables: [url]
    codeBody:
    - startLine: 21
      endLine: 21
      code:
        original: driver.get(url);
        type: method
        methodKey: _Additional_org.openqa.selenium.WebDriver.get
        args:
        - original: url
          type: arg
          argIndex: 0
        thisInstance:
          original: driver
          type: unknown
  - classKey: _Additional_org.openqa.selenium.WebDriver
    key: _Additional_org.openqa.selenium.WebDriver.get
    name: get
    testDoc: '「{0}」にページ遷移'
rootClassTable:
  classes:
  - key: Ltest/SampleTest;
    qname: test.SampleTest
    methodKeys: [Ltest/SampleTest;.test()V, Ltest/SampleTest;.goToUrl(Ljava/lang/String;)V]
subClassTable:
  classes:
  - key: _Additional_org.openqa.selenium.WebDriver
    qname: org.openqa.selenium.WebDriver
```

YAML file "test":
```yaml
formatVersion: '0.4'
rootMethodKey: Ltest/SampleTest;.test()V
lineScreenCaptures:
- path: '/ ... /captures/test.SampleTest/test/001.png'
  stackLines:
  - methodKey: Ltest/SampleTest;.test()V
    codeBodyIndex: 0
    line: 26
```

## Detailed specification

- [[SrcTree]]
- [[RunResults]]