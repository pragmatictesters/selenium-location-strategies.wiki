XPath functions play a crucial role in locating dynamic and complex web elements during test automation. They enhance flexibility and make it easier to handle scenarios where element attributes or text values change frequently. This page provides an overview of the most commonly used XPath functions, including their syntax, practical examples, and usage tips, helping you write more robust and efficient locators.


1. **`text()`**  
   - Retrieves the text content of an element.  
   - **Example:** `//p[text()='Login successful']`  

2. **`contains()`**  
   - Checks if a string contains a specific substring.  
   - **Example:** `//div[contains(@class, 'btn-primary')]`  

3. **`starts-with()`**  
   - Matches elements whose attribute values start with a given substring.  
   - **Example:** `//input[starts-with(@id, 'user')]`  

4. **`substring()`**  
   - Extracts a substring from a string.  
   - **Syntax:** `substring(string, start, length)`  
   - **Example:** `//p[substring(@id, 1, 4)='item']`  

5. **`substring-before()`**  
   - Retrieves the substring before a specified delimiter.  
   - **Example:** `//div[substring-before(@data-info, ',')='user']`  

6. **`substring-after()`**  
   - Retrieves the substring after a specified delimiter.  
   - **Example:** `//p[substring-after(text(), '$') > 20]`  

7. **`normalize-space()`**  
   - Removes leading and trailing spaces and reduces multiple spaces to one.  
   - **Example:** `//span[normalize-space(text())='Submit']`  

8. **`translate()`**  
   - Replaces characters in a string with other characters. Useful for case-insensitive matching.  
   - **Example:** `//div[translate(@class, 'ABCDEFGHIJKLMNOPQRSTUVWXYZ', 'abcdefghijklmnopqrstuvwxyz')='username']`  

9. **`number()`**  
   - Converts a string to a number.  
   - **Example:** `//div[number(substring-after(text(),'$')) > 50]`  

10. **`string-length()`**  
    - Returns the length of a string.  
    - **Example:** `//input[string-length(@id) > 5]`  

11. **`concat()`**  
    - Concatenates multiple strings into one.  
    - **Example:** `//button[@id=concat('btn_', 'login')]`  

12. **`position()`**  
    - Returns the position of an element within its parent.  
    - **Example:** `//ul/li[position()=3]`  

13. **`last()`**  
    - Returns the position of the last element in a list.  
    - **Example:** `//div[last()]`  

14. **`count()`**  
    - Returns the number of nodes selected by an expression.  
    - **Example:** `//table/tr[count(td)=5]`  

15. **`not()`**  
    - Returns true if the argument is false and vice versa.  
    - **Example:** `//input[not(@disabled)]`  

---

### 🚀 **Usage Tips**
- Use functions like `contains()` and `starts-with()` to handle dynamic attribute values.  
- Use `normalize-space()` to eliminate extra white spaces while matching text.  
- Use `translate()` for case-insensitive comparisons.  
- Combine functions when needed, such as `normalize-space(text())` with `contains()` to match cleaned text.  
