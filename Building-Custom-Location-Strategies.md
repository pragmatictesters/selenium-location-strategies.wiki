

### 🚀 **Introduction**
Custom location strategies are essential when existing location strategies (like `id`, `name`, `className`, `tagName`, `CSS`, and `XPath`) do not meet the specific requirements of your test automation. These strategies allow you to simplify complex element identification and make your test scripts more readable and maintainable.

Creating custom location strategies is beneficial when:
- You frequently need to identify elements by partial or dynamic text.
- You want to avoid writing complex XPath expressions.
- You need a unique way to locate elements that is not supported out-of-the-box by Selenium.

---

### 📝 **Steps to Create a Custom Location Strategy**
1. **Create a New Class that Extends `By`:** Extend the Selenium `By` class to define your custom location strategy.
2. **Define the Required Parameters:** Pass the values needed to locate the element (e.g., text, attribute name, or value).
3. **Override the `findElements` Method:** Implement the logic to locate elements using `findElements` with XPath or CSS selectors.
4. **Return the Located Elements:** Return the list of elements located by your custom strategy.

---

### ✨ **Custom Location Strategy Examples**

#### 📝 **Locate Elements by Exact Text (Inner Text)**
- **Description:** Locates elements by matching the exact visible text.
- **Syntax:** `//*[text()='VisibleText']`
- **Example:**
```java
public class ByText extends By {
    private final String visibleText;

    public ByText(String visibleText) {
        this.visibleText = visibleText;
    }

    @Override
    public List<WebElement> findElements(SearchContext webDriver) {
        return webDriver.findElements(By.xpath(String.format("//*[text()='%s']", visibleText)));
    }
}
```

---

#### 📝 **Locate Elements by Partial Text (Inner Text)**
- **Description:** Locates elements by partially matching the visible text.
- **Syntax:** `//*[contains(text(), 'PartialText')]`
- **Example:**
```java
public class ByPartialText extends By {
    private final String partialText;

    public ByPartialText(String partialText) {
        this.partialText = partialText;
    }

    @Override
    public List<WebElement> findElements(SearchContext webDriver) {
        String xpath = String.format(
            "//*[contains(text(),'%s')" +
            " and (self::a or self::button or self::input or self::textarea or self::select or " +
            "(self::div and @onclick) or (self::span and @onclick))]",
            partialText
        );
        return webDriver.findElements(By.xpath(xpath));
    }
}
```

---

#### 📝 **Locate Elements by Attribute and Value**
- **Description:** Locates elements based on a specific attribute and its value.
- **Syntax:** `//tagName[@attribute='value']`
- **Example:**
```java
public class ByAttributeValue extends By {
    private final String attributeName;
    private final String attributeValue;

    public ByAttributeValue(String attributeName, String attributeValue) {
        this.attributeName = attributeName;
        this.attributeValue = attributeValue;
    }

    @Override
    public List<WebElement> findElements(SearchContext webDriver) {
        return webDriver.findElements(By.cssSelector(String.format("[%s='%s']", attributeName, attributeValue)));
    }
}
```

---

### 💡 **Best Practices**
1. Use custom location strategies only when existing ones are insufficient.
2. Keep your custom strategies simple and reusable.
3. Document your strategies well to make them easy to understand and maintain.

By creating custom location strategies, you can reduce complexity in XPath expressions, improve code readability, and achieve more dynamic and robust test automation.
