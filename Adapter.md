Java Sahagin runtime library adopts the **Adapter** architecture, which separates the test framework (such as JUnit, TestNG, etc) specific logic and the GUI test framework (such as WebDriver, etc) specific logic to the adapter logic, and makes it easy to support frameworks.

Other language runtime libraries not necessarily have to adopt this architecture, but we recommend to adopt this for the architecture consistency of all languages runtime libraries.


<img src="https://raw.github.com/wiki/sahaginOrg/sahagin-java/images/SahaginArchitecture.jpg" height="450px"/>

[[/images/SahaginArchitecture.jpg]]

<img src="http://blog.trident-qa.com/wp-content/uploads/sites/2/2014/12/SahaginEclipseProject-300x268.jpg" height="450px"/>