XPath (XML Path Language) is a powerful syntax for locating elements within an XML or HTML document. It is commonly used in Selenium test automation to identify elements accurately. Mastering XPath helps automation engineers create more robust and maintainable test scripts.


![](http://pragmatictestlabs.com/wp-content/uploads/2018/05/Mastering-XPath-Cover-Image.png)


### Types of XPath
1. **Absolute XPath:** Starts with `/` to follow a complete path from the root element.
    - Example: `/html/body/div/div/div[2]/div[1]/div/div/form/div[2]/input`
2. **Relative XPath:** Starts with `//` to search anywhere in the document.
  - 2.1 **Exact XPath:** Also starts with `//`, Locating elements using their unique combination of tag name, attributes, values, and inner text. This approach is simple and highly effective when the target element has distinct identifying characteristics. Exact XPath is resilient to structural changes on the web page, making it more reliable for test automation

---


#### 📝 **HTML Snippet**
```html
<input class="input_error form_input" placeholder="Password" type="password" data-test="password" id="password" name="password">
```

---

## Locating Elements by Tag Name
- **Syntax:** `//tagname`
- **Example:** `//input`

---

## Locating Elements with Attribute and Value
- **Syntax:** `//*[@attribute='value']`
- **Example:** `//*[@data-test='password']`

---

## Locating Elements with Tag Name and Attribute
- **Syntax:** `//tagname[@attribute='value']`
- **Example:** `//input[@data-test='password']`

---

## Locating Elements with Multiple Attributes
- **Syntax:** `//tagname[@attribute1='value1'][@attribute2='value2']`
- **Example:** `//input[@data-test='password'][@id='password']`

---

## Locating Elements with Exact Visible Text

```html
<button class="btn" onclick="showAlert('success')">Show Success Alert</button>
```
- **Syntax:** `//tagname[text()='exact-text']`
- **Example:** `//button[text()='Show Success Alert']`

---

## Locating Elements with Partial Visible Text
- **Syntax:** `//tagname[contains(text(), 'partial-text')]`
- **Example:** `//button[contains(text(), 'Alert')]`

---

## Locating Elements with Prefix of the Visible Text
- **Syntax:** `//tagname[starts-with(text(), 'prefix-of-the-text')]`
- **Example:** `//button[starts-with(text(), 'Show Success')]`

---

> **Note:** The `ends-with()` function is not supported in XPath 1.0, which is commonly used in Selenium WebDriver. It is available in XPath 2.0 and later versions. However, since most browsers and Selenium implementations support only XPath 1.0, you can use the `contains()` function combined with string length to mimic an `ends-with()` check.

Here’s the formatted section with consistent styling:

---

## 🔍 **Locating Elements with Dynamic Attribute Values**
- **Description:** This technique is useful when only a part of the attribute value remains constant while the rest may change dynamically. We use the fixed or non-changing part to locate the element.

---

### 🔧 **Using Partial Attribute Value with `contains()`**
- **Syntax:** `//tagName[contains(@attributeName, 'substring')]`
- **Example:** `//input[contains(@data-test, 'pass')]` - Locates the input element with a data-test attribute containing "pass".


- **Syntax:** `//*[contains(@attributeName, 'substring')]`
- **Example:** `//*[contains(@class, 'input_error')]` - Locates any element with a class containing "input_error".

---

### 🚀 **Using Prefix of Attribute Value with `starts-with()`**
- **Syntax:** `//tagName[starts-with(@attributeName, 'prefix')]`
- **Example:** `//input[starts-with(@id, 'user-')]` - Locates an input element whose ID starts with "user-".


- **Syntax:** `//*[starts-with(@name, 'login')]`
- **Example:** `//*[starts-with(@name, 'login')]` - Locates any element whose name starts with "login".

---

### 🗺️ **Locating Elements by Position**

When multiple elements match the given XPath expression, you can use position-based syntax to locate a specific element explicitly. This approach is useful when selecting an element from a list or a group of similar elements.

---

#### 📝 **Syntax:**
- `Xpath[n]` or `Xpath[position()=n]` - Selects the **n-th** element.
- `Xpath[position()>n]` - Selects elements with a position **greater than n**.
- `Xpath[last()]` - Selects the **last** element.
- `Xpath[last()-n]` - Selects the **n-th element from the end**.

---

#### 💡 **Examples:**
- `//h2[@class='product-title'][2]` - Selects the second product title.
- `(//span[@class='price'])[last()]` - Selects the last price element.
- `(//h2[@class='product-title'])[position()>1]` - Selects all titles after the first.
- `(//li[@class='menu-item'])[last()-1]` - Selects the second-to-last menu item.

---


## 🔍 **Selecting Several Paths**
- **Description:** This technique is useful when you want to select multiple paths or elements from different locations in the document in a single XPath expression. The `|` operator allows you to combine different paths to select elements simultaneously.

---

### 🔧 **Using the `|` Operator**
- **Syntax:** `//path1 | //path2 | //path3`
- **Example:** `//div[@class='inventory_item_price'] | //button[@class='btn_inventory']` - Selects all `div` elements with the class `inventory_item_price` **or** all `button` elements with the class `btn_inventory`.
