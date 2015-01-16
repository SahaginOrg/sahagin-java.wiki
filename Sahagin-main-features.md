## What is Sahagin

The short answer is, "The tool which generates readable tabular test result report from the Selenium WebDriver test programs whose method definitions are annotated with the descriptions".

Although there are many tabular test script maintenance tools such as Selenium IDE, Sahagin is characteristic in that it make a test script readable without losing the "flexible descriptive power" and the "maintainability" provided by the programming language as much as possible.

Let's dig in with some examples.

## If you adopt page object pattern

If you use WebDriver, it is recommended to create a class for each web page and define all page actions on it to reduce the cost of test script maintenance. This design pattern is called [page object pattern](https://code.google.com/p/selenium/wiki/PageObjects), and this is popular in test automation.

If you adopt this pattern, add @TestDoc annotation and description to each method defined on each page class.

```Java
@Page("Contact page")
public class ContactPage {
    private WebDriver wd;
 
    public ContactPage(WebDriver wd) {
        this.wd = wd;
    }
	
    @TestDoc("set name '{name}'")
    public void setName(String name) {
        wd.findElement(By.name("your-name")).clear();
        wd.findElement(By.name("your-name")).sendKeys(name);
    }
 
    ...
 
    @TestDoc("send inquiry")
    public void send() {
        wd.findElement(By.cssSelector(
                "input.wpcf7-submit")).click();
    }
}
```

Use the page class in test script to interact with the web pages.

```Java
@Test
public void inquiryTest_1() {
    wd.get("http://www-demo.trident-qa.com/en/contact/");
    ContactPage contact = new ContactPage(wd);
    contact.setName("test user");
    contact.setMail("***@***.com");
    contact.setOrganization("TRIDENT Inc.");
    contact.setSubject("test");
    contact.setMessage("this is test inquiry");
    contact.send();
}
```

After executing the test, the HTML report is generated.

![img](images/HTMLReport1.jpg)

## If you use WebDriver commands directly

Sahagin automatically adds description to the basic operations such as click or sendKeys. You don't need to add @TestDoc annotations to these operations.

```Java
@Test
public void inquiryTest_2() {
    wd.get("http://www-demo.trident-qa.com/en/contact/");
    wd.findElement(By.name("your-name")).clear();
    wd.findElement(By.name("your-name")).sendKeys("test user");
    wd.findElement(By.name("your-email")).clear();
    wd.findElement(By.name("your-email")).sendKeys("***@***.com");
    wd.findElement(By.name("your-organization")).clear();
    wd.findElement(By.name("your-organization")).sendKeys("TRIDENT Inc.");
    wd.findElement(By.name("your-subject")).clear();
    wd.findElement(By.name("your-subject")).sendKeys("test");
    wd.findElement(By.name("your-message")).clear();
    wd.findElement(By.name("your-message")).sendKeys("this is test inquiry");
    wd.findElement(By.cssSelector("input.wpcf7-submit")).click();
}
```

![img](images/HTMLReport2.jpg)
