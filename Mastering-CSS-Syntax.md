
![](http://pragmatictestlabs.com/wp-content/uploads/2018/05/Mastering-CSS-Cover-Image.png)


### 🔍 **Locating Elements with Basic Selectors in Selenium WebDriver**

This section covers **basic CSS selectors** for locating elements by ID, class name, and tag name. These selectors are essential for efficient element identification and are widely used in Selenium WebDriver.

Given the following HTML snippet:
```html
<input class="input_error form_input error" type="text" id="user-name" name="user-name">
```

---

#### ✅ **Locating Elements by ID**

- **Syntax:** `#ID`
- **Example:** `#user-name`  
  Locates the element with a **specific ID**. This is one of the most reliable and efficient ways to select elements when the ID is unique.

> 💡 **Usage Tip:** IDs are **unique** in a page, making this selector very efficient for identifying elements.

---
#### ✅ **Locating Elements by Tag Name**

- **Syntax:** `tagname`
- **Example:** `input`

---
#### ✅ **Locating Elements by Tag Name and ID**

- **Syntax:** `tagname#ID`
- **Example:** `input#user-name`  
  Locates an element with a **specific tag name** and **unique ID**.

> 💡 **Usage Tip:** This selector can be useful when there are multiple elements with the same ID but different tag names, offering better precision.

---

#### ✅ **Locating Elements by Class Name**

- **Syntax:** `.classname`
- **Example:** `.input_error`  
  Locates elements with a **specific class name**. Class selectors are often used when elements share styling or behavior.

> 💡 **Usage Tip:** If multiple elements share the same class name, this selector will return **all elements** with that class. Be cautious when using class names that are not unique.

---

#### ✅ **Locating Elements by Tag Name and Class Name**

- **Syntax:** `tagname.classname`
- **Example:** `input.input_error`  
  Locates an element with a **specific tag name** and **class name**. This is useful when multiple elements share the same class name but have different tag names.

> 💡 **Usage Tip:** Helps narrow down element selection when there are multiple elements with the same class name across different tag types (e.g., `div`, `input`).

---

#### ✅ **Locating Elements by Multiple Class Names**

- **Syntax:** `tagname.classname1.classname2`
- **Example:** `input.input_error.error.form_input`  
  Locates an element with **multiple class names**. This allows you to target elements that have multiple classes assigned.

> 💡 **Usage Tip:** Use when elements share **multiple classes**. This is a precise way to target elements that need to match all specified class names.

---

### 💡 **Summary of Basic Syntax**

- **By ID:** `#ID`
- **By Tag Name and ID:** `tagname#ID`
- **By Class Name:** `.classname`
- **By Tag Name and Class Name:** `tagname.classname`
- **By Multiple Class Names:** `tagname.classname1.classname2`

---

### 🔍 **Locating Elements Using CSS Selectors: Child, Descendant, and Sibling Relationships**

This section covers how to locate elements using **CSS selectors** based on their relationship with other elements, such as **children**, **descendants**, and **siblings**. These relationships help you identify elements that are structured within a parent-child hierarchy.

Given the following HTML structure:
```html
<div class="login-box">
  <form>
    <div class="form-group">
      <input class="input_error" placeholder="Username" type="text" data-test="username" id="user-name" name="user-name" value="">
    </div>
    <div class="form-group">
      <input class="input_error" placeholder="Password" type="password" data-test="password" id="password" name="password" value="">
    </div>
    <div class="error-message-container"></div>
    <input type="submit" class="submit-button" data-test="login-button" id="login-button" name="login-button" value="Login">
  </form>
</div>
```

---

#### ✅ **Locating a Direct Child Element**

- **Syntax:** `A > B`
- **Example:** `div.login-box > form`  
  Locates a **direct child** element `form` that is immediately within the parent element `div.login-box`.

> 💡 **Usage Tip:** Use the `>` (child) combinator when you need to select an element that is a direct child of another, avoiding any intermediate nested elements.

---

#### ✅ **Locating Descendant Elements**

- **Syntax:** `A B`
- **Example:** `form input`  
  Locates **all descendant elements** within `form` that are `input` fields. This will select both the **username** and **password** input elements.

> 💡 **Usage Tip:** This is useful for selecting any element that exists anywhere inside a parent element, no matter how deep the element is nested.

---

#### ✅ **Locating the Immediate Sibling Element**

- **Syntax:** `A + B`
- **Example:** `div.error-message-container + input`  
  Locates the **immediate sibling** `input` element that comes directly after `div.error-message-container`. In this case, it selects the **login button**.

> 💡 **Usage Tip:** Use the `+` (adjacent sibling) combinator when you need to select an element that immediately follows another element in the HTML hierarchy.


#### ✅  **Locating the elements with universal character (*)**
- **Syntax:** `A + *`
- **Example:** `div.error-message-container + *`

Locates the immediate sibling of element `div.error-message-container`. 

---
#### ✅ **Locating All Sibling Elements**

- **Syntax:** `A ~ B`
- **Example:** `form ~ input`  
  Locates all **sibling elements** (`input` elements) that are descendants of the same parent `form` as the first `input`. This will select all `input` elements in the form.

> 💡 **Usage Tip:** This selector is helpful when you want to select all sibling elements of a specific type without being restricted to immediate neighbors.

---

### 💡 **Summary of Syntaxes Used**

- **Child:** `A > B`
- **Descendant:** `A B`
- **Immediate Sibling:** `A + B`
- **All Sibling Elements:** `A ~ B`

---

### 🔍 **CSS Attribute Selectors in Selenium WebDriver**

CSS attribute selectors allow you to locate elements based on the presence, exact value, partial match, prefix, suffix, or whole word match of an attribute. These selectors are highly useful for creating robust and dynamic locators in Selenium WebDriver.

Given the following HTML snippet:
```html
<input type="submit" class="submit-button" data-test="login-button" id="login-button" name="login-button" value="Login">
```

---

#### ✅ **Locating elements with an exact attribute value**
- **Syntax:** `tagName[attribute='value']`
- **Example:** `input[id='login-button']` - Locates the login button with the exact ID.
- **Example:** `[name='login-button']`

> 💡 **Usage Tip:** Use this selector when the attribute value is **static and unique**. It ensures precise element identification.

---

#### 🌟 **Locating elements where the attribute is present (regardless of value)**
- **Syntax:** `tagName[attribute]`
- **Example:** `input[name]` - Locates any input element that has a **name** attribute.
- **Example:** `[data-test]` - Locates elements that have the `data-test` attribute, regardless of its value.

> 💡 **Usage Tip:** Ideal when the mere presence of an attribute indicates the element’s role (e.g., `disabled`, `readonly`).

---

#### 🔎 **Locating elements with a partial match of an attribute value**
- **Syntax:** `tagName[attribute*='substring']`
- **Example:** `input[data-test*='but']` - Locates the login button.
- **Example:** `[data-test*='but']`

> 💡 **Usage Tip:** Useful when the attribute value is **dynamic** or partially known. Works well for elements with changing identifiers.

---

#### 🚀 **Locating elements with a prefix match of an attribute value**
- **Syntax:** `tagName[attribute^='prefixOfValue']`
- **Example:** `input[data-test^='login']` - Locates the login button.
- **Example:** `[data-test^='login']`

> 💡 **Usage Tip:** Ideal when attribute values start with a **common prefix** but vary afterward (e.g., dynamic IDs).

---

#### 🔗 **Locating elements with a suffix match of an attribute value**
- **Syntax:** `tagName[attribute$='suffixOfValue']`
- **Example:** `input[data-test$='button']` - Locates the login button.
- **Example:** `[data-test$='button']`

> 💡 **Usage Tip:** Useful when attribute values end with a **consistent suffix**, such as versioned class names or auto-generated IDs.

---

#### 📝 **Locating elements with a matching whole word in an attribute value**
- **Syntax:** `tagName[attribute~='word']`
- **Example:** `input[class~='submit-button']` - Locates the submit button.
- **Example:** `[class~='submit-button']`

> 💡 **Usage Tip:** Useful when attribute values contain **space-separated words**, like CSS classes or multi-valued attributes.

---

#### 🔧 **Combining Multiple Attribute Selectors**
- **Syntax:** `tagName[attribute1='value1'][attribute2='value2']`
- **Example:** `input[type='submit'][class='submit-button']` - Locates the submit button with both the specified type and class.

> 💡 **Usage Tip:** Combine multiple selectors to **narrow down** the search when elements have common attributes.

---

## Locating Elements Ignoring the Case Sensitivity of the Values

* **Syntax**: `tagName[attribute='value' i]`
* **Example**: `input[type='Submit' i]`  
  Locates the `input` element with the `type` attribute set to "Submit" or "submit" (case-insensitive).


---

## Locating Elements Using CSS Pseudo-Classes

CSS pseudo-classes are used to target elements based on their position or relationship within the DOM. These selectors can be very useful in locating elements for test automation.

### 📝 HTML Snippet for Reference
```html
<div class="form-container">
  <form>
    <div class="form-group">
      <input type="text" class="input-field" placeholder="Username" id="username">
    </div>
    <div class="form-group">
      <input type="password" class="input-field" placeholder="Password" id="password">
    </div>
    <div class="form-group">
      <input type="submit" class="submit-button" value="Login">
    </div>
  </form>
</div>
```

---

#### 🔧 **Locating the First Child Element**
- **Syntax:** `tagname:first-child`
- **Example:** `form input:first-child` - Locates the first `input` element within the form.

#### 🔧 **Locating the Last Child Element**
- **Syntax:** `tagname:last-child`
- **Example:** `form input:last-child` - Locates the last `input` element within the form.

#### 🔧 **Locating the nth Child Element**
- **Syntax:** `tagname:nth-child(n)`
- **Example:** `form input:nth-child(2)` - Locates the second `input` element within the form.
- **Example:** `form input:nth-child(odd)` - Locates all odd-numbered `input` elements within the form.

#### 🔧 **Locating the nth-of-type Element**
- **Syntax:** `tagname:nth-of-type(n)`
- **Example:** `form input:nth-of-type(2)` - Locates the second `input` element among the sibling elements of the same type within the form.

#### 🔧 **Locating Elements That Do Not Match a Specific Selector**
- **Syntax:** `tagname:not(selector)`
- **Example:** `form input:not(.submit-button)` - Locates all `input` elements that do not have the class `submit-button`.

---


### Locating Elements with Comma Combinator

* Syntax: `selector1, selector2, selector3`
* Example: `input, button, select`

* Locates all `<input>, <button>, and <select>` elements on the page.
* Example: `.submit-button, .cancel-button`
Locates all elements with either the submit-button or cancel-button class.

---

### **Limitations of CSS Pseudo-Classes in Selenium**

CSS pseudo-classes have certain limitations compared to XPath:
- **Position Dependency:** Pseudo-classes like `:nth-child()` and `:first-child` depend on the order of elements in the DOM. If the page structure changes, these selectors may become unreliable.
- **Limited Context:** CSS pseudo-classes are mostly limited to selecting elements based on their order or specific pseudo-state, while XPath can traverse the DOM to select elements relative to others (e.g., parent-child relationships, preceding-sibling, etc.).

---


## 📌 Locating Elements by Text: Why CSS Selectors Can't Do It

CSS selectors **cannot directly locate elements based on visible text or inner text**. They are purely attribute-based and lack the ability to access text content. If you need to locate elements by their visible text, use **XPath** instead.

### ✅ Using XPath to Locate Elements by Text
To find an element with exact text:
```java
WebElement element = driver.findElement(By.xpath("//*[text()='Login']"));
```

To find an element containing partial text:
```java
WebElement element = driver.findElement(By.xpath("//*[contains(text(),'Login')]"));
```

### 💡 Why XPath Instead of CSS?
XPath is more powerful when dealing with inner text, making it the preferred choice when the text content is the most reliable way to identify an element.

### 🚨 **Limitations of CSS Selectors Compared to XPath**

While CSS selectors provide powerful ways to locate elements based on their relationships (child, descendant, sibling), they have limitations compared to XPath:

- **CSS selectors** cannot select elements based on **complex relationships**, such as selecting an element that is **before** or **after** another element in a hierarchy (e.g., selecting an element based on its previous sibling). This is where **XPath** excels.

- CSS selectors lack the ability to **select elements by text content**, whereas XPath can easily select elements based on their text (e.g., `//*[text()='Login']`).

- **CSS selectors** can only work with static DOM structures and cannot traverse backwards (up the tree), while XPath can go both forwards and backwards within the DOM structure.

---