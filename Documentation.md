## Methods:

***

  `WebElement findElement(String cssSelector)` : **use this method if want single element from DOM**

  `List<WebElement> findElements(String cssSelector)` : **use this if you want to find all elements from DOM**
  
  `WebElement findElements(WebElement parent, String cssSelector)` : **use this if you want to find a single elements from parent object DOM**
  
  `List<WebElement> findElements(WebElement parent, String cssSelector)` : **use this if you want to find all elements from parent object DOM.**
  
  `WebElement getShadowElement(WebElement parent,String selector)` : **use this if you want to find a single element from parent DOM.**
  
  `List<WebElement> getAllShadowElement(WebElement parent,String selector)` : **use this if you want to find all elements from parent DOM.**

  `WebElement getParentElement(WebElement element)` : **use this to get the parent element if web element.**
  
  `List<WebElement> getChildElements(WebElement parent)` : use this to get all the child elements of parent element.
  
  `List<WebElement> getSiblingElements(WebElement element)` : **use this to get all adjacent (sibling) elements.**
  
  `WebElement getSiblingElement(WebElement element, String selector)` : **use this to get adjacent(sibling) element using css selector.**
  
  `WebElement getNextSiblingElement(WebElement element)` : **use this to get next adjacent(sibling) element.**
  
  `WebElement getPreviousSiblingElement(WebElement element)` : **use this to get previous adjacent(sibling) element.**
  
  `boolean isVisible(WebElement element)` : **use this if you want to find visibility of element**
  
  `boolean isChecked(WebElement element)` : **use this if you want to check if checkbox is selected.** 
  
  `boolean isDisabled(WebElement element)` : **use this if you want to check if element is disabled.**
  
  `String getAttribute(WebElement element,String attribute)` : **use this if you want to get attribute like aria-selected and other custom attributes of elements.**
  
  `void selectCheckbox(String label)` : **use this to select checkbox element using label.**
  
  `void selectCheckbox(WebElement parentElement, String label)` : **use this to select checkbox element using label.**
  
  `void selectRadio(String label)` : **use this to select radio element using label.**
  
  `void selectRadio(WebElement parentElement, String label)` : **use this to select radio element from parent DOM using label.**
  
  `void selectDropdown(String label)` : **use this to select dropdown list item using label (use this if only one dropdown is present or loaded on UI).**
  
  `void selectDropdown(WebElement parentElement, String label)` : **use this to select dropdown list item from parent DOM using label.**

***

  
### How to use this plugin:
  You will have to dependency in your project.
  
  **Maven**
  ```
  <dependency>
	<groupId>io.github.sukgu</groupId>
	<artifactId>automation</artifactId>
	<version>0.0.9</version>
  <dependency>
  ```
  
  **Gradle**
  ```
  implementation 'io.github.sukgu:automation:0.0.9'
  ```  
  
 You can download the jar file from repository http://central.maven.org/maven2/io/github/sukgu/automation/0.0.9/automation-0.0.9.jar
  
## Selector:
  ###### Examples: 
  for html tag ``` <paper-tab title="Settings"> ```
  You can use this code in your framework to grab the paper-tab element Object.
  ```java
    import io.github.sukgu.*;
	
    Shadow shadow = new Shadow(driver);
    WebElement element = shadow.findElement("paper-tab[title='Settings']");
    List<WebElement> element = shadow.findElements("paper-tab[title='Settings']");
    String text = element.getText();
  ```
  for html tag that resides under a shadow-root dom element ``` <input title="The name of the employee"> ```
  You can use this code in your framework to grab the paper-tab element Object.
  ```java
    import io.github.sukgu.*;
	
    Shadow shadow = new Shadow(driver);
    WebElement element = shadow.findElement("input[title='The name of the employee']");
    String text = element.getText();
  ```
  for html tag that resides under a shadow-root dom element 
  ``` 
  <properties-page id="settingsPage"> 
    <textarea id="textarea">
  </properties-page>
  ```
  You can use this code in your framework to grab the textarea element Object.
  ```java
    import io.github.sukgu.*;

    Shadow shadow = new Shadow(driver);
    WebElement element = shadow.findElement("properties-page#settingsPage>textarea#textarea");
    String text = element.getText();
  ```
  