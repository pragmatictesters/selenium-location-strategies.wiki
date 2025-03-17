

## Introduction
In Selenium test automation, locating web elements efficiently is crucial for building robust and maintainable test scripts. While most engineers are familiar with common strategies such as `By.id()`, `By.name()`, `By.xpath()`, and `By.cssSelector()`, there are some lesser-known approaches that can significantly enhance flexibility and efficiency.

One such hidden gem in Selenium’s support classes is `ByIdOrName`, which attempts to find an element by its ID first and falls back to the name attribute if the ID is not found. This powerful strategy is not widely used, making it one of Selenium’s best-kept secrets.

Additionally, we can extend this concept by creating custom location strategies, like `ByCssOrXpath`, to improve element-finding flexibility. In this document, we will discuss both strategies in detail.

---

## Using ByIdOrName
The `ByIdOrName` locator strategy searches for an element using the ID first, and if not found, it attempts to find it by the name attribute. This is especially useful when working with dynamically generated elements that might have either attribute.

### Example Usage
```java
WebElement element = driver.findElement(new ByIdOrName("username"));
element.sendKeys("admin");
```

### Source Code
```java
public class ByIdOrName extends By implements Serializable {
    private final By idFinder;
    private final By nameFinder;

    public ByIdOrName(String idOrName) {
        this.idFinder = By.id(idOrName);
        this.nameFinder = By.name(idOrName);
    }

    public WebElement findElement(SearchContext context) {
        try {
            return this.idFinder.findElement(context);
        } catch (NoSuchElementException e) {
            return this.nameFinder.findElement(context);
        }
    }
}
```

---

## Creating Custom Location Strategies
Inspired by the `ByIdOrName` approach, we can create custom strategies such as `ByCssOrXpath`, which combines the flexibility of CSS selectors with the versatility of XPath.

### Custom Locator: ByCssOrXpath
The `ByCssOrXpath` strategy tries to locate elements using a CSS selector first and, if unsuccessful, falls back to an XPath expression.

### Example Usage
```java
WebElement element = driver.findElement(new ByCssOrXpath(".login-btn, //button[@class='login-btn']"));
element.click();
```

### Custom Implementation
```java
public class ByCssOrXpath extends By {
    private final By cssFinder;
    private final By xpathFinder;

    public ByCssOrXpath(String cssOrXpath) {
        this.cssFinder = By.cssSelector(cssOrXpath);
        this.xpathFinder = By.xpath(cssOrXpath);
    }

    public WebElement findElement(SearchContext context) {
        try {
            return this.cssFinder.findElement(context);
        } catch (NoSuchElementException e) {
            return this.xpathFinder.findElement(context);
        }
    }
}
```

---

## Conclusion
Using advanced location strategies like `ByIdOrName` and custom approaches like `ByCssOrXpath` can make your test automation scripts more resilient and adaptable. Leveraging these strategies not only improves element-finding efficiency but also simplifies maintenance in the long run.

