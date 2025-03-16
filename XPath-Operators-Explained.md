You can use various operators in XPath to work with numeric values and attributes. Here's how you can apply them using the following HTML snippet:

```html
<div class="pricebar">
  <div class="inventory_item_price" data-test="inventory-item-price">$29.99</div>
</div>
```

#### 1. **Addition (`+`)**
You can add numeric values using the `+` operator.

**Example:**
```xpath
//div[@class='inventory_item_price' and number(substring-after(text(), '$')) + 10 > 35]
```
This selects the price element where the price (after adding 10) is greater than 35.

#### 2. **Subtraction (`-`)**
The subtraction operator allows you to subtract values.

**Example:**
```xpath
//div[@class='inventory_item_price' and number(substring-after(text(), '$')) - 5 < 25]
```
This selects the price element where the price (after subtracting 5) is less than 25.

#### 3. **Multiplication (`*`)**
You can multiply numeric values with the `*` operator.

**Example:**
```xpath
//div[@class='inventory_item_price' and number(substring-after(text(), '$')) * 2 > 50]
```
This selects the price element where the price (multiplied by 2) is greater than 50.

#### 4. **Division (`div`)**
The `div` operator divides one value by another.

**Example:**
```xpath
//div[@class='inventory_item_price' and number(substring-after(text(), '$')) div 2 < 15]
```
This selects the price element where the price (divided by 2) is less than 15.

#### 5. **Equal (`=`)**
The equal operator checks if two values are equal.

**Example:**
```xpath
//div[@class='inventory_item_price' and number(substring-after(text(), '$')) = 29.99]
```
This selects the price element where the price is exactly 29.99.

#### 6. **Not Equal (`!=`)**
The `!=` operator checks if two values are not equal.

**Example:**
```xpath
//div[@class='inventory_item_price' and number(substring-after(text(), '$')) != 19.99]
```
This selects the price element where the price is not 19.99.

#### 7. **Less Than (`<`)**
The `<` operator checks if one value is less than another.

**Example:**
```xpath
//div[@class='inventory_item_price' and number(substring-after(text(), '$')) < 30]
```
This selects the price element where the price is less than 30.

#### 8. **Less Than or Equal (`<=`)**
The `<=` operator checks if one value is less than or equal to another.

**Example:**
```xpath
//div[@class='inventory_item_price' and number(substring-after(text(), '$')) <= 29.99]
```
This selects the price element where the price is less than or equal to 29.99.

#### 9. **Greater Than (`>`)**
The `>` operator checks if one value is greater than another.

**Example:**
```xpath
//div[@class='inventory_item_price' and number(substring-after(text(), '$')) > 25]
```
This selects the price element where the price is greater than 25.

#### 10. **Greater Than or Equal (`>=`)**
The `>=` operator checks if one value is greater than or equal to another.

**Example:**
```xpath
//div[@class='inventory_item_price' and number(substring-after(text(), '$')) >= 29.99]
```
This selects the price element where the price is greater than or equal to 29.99.

#### 11. **And (`and`)**
The `and` operator combines multiple conditions where both must be true.

**Example:**
```xpath
//div[@class='inventory_item_price' and number(substring-after(text(), '$')) > 20 and @data-test='inventory-item-price']
```
This selects the price element where the price is greater than 20 **and** the `data-test` attribute is equal to `inventory-item-price`.

#### 12. **Or (`or`)**
The `or` operator combines multiple conditions where at least one must be true.

**Example:**
```xpath
//div[@class='inventory_item_price' and (number(substring-after(text(), '$')) > 30 or @data-test='inventory-item-price')]
```
This selects the price element where the price is greater than 30 **or** the `data-test` attribute is equal to `inventory-item-price`.

#### 13. **Mod (`mod`)**
The `mod` operator returns the remainder of a division.

**Example:**
```xpath
//div[@class='inventory_item_price' and number(substring-after(text(), '$')) mod 2 = 0]
```
This selects the price element where the price is an even number (i.e., the remainder when divided by 2 is 0).

---