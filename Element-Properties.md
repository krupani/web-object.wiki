# Element Properties

## <a name="attribute_present"></a> attribute_is_present 👀  
    This method makes checks if an attribute is present in the html tag of an element   
- Pre condition
  * This method assumes element is present in the dom and only checks only attribute presence.
  * Will throw an error if element is absent from dom (use element_is_present method for this case)
- Parameters :
  * WebElement object or locator of element    
_(you can pass a web object defined using element method in page class **OR** element object found using find_element **OR** simply pass locator like {:id => 'some_id'} )_
  * attribute name (eg: style, class, href, value etc)
- Returns
  * true - if the attribute is present in html tag
  * false - if the attribute is missing
- Usage
  * Can be used in waiting for a certain element attribute to be present
  * Can be used for asserting if a certain element attribute is present
  * Real time usage can be javascript changing of element attribute assertions and waits
```
# How to use for waiting
wait = Selenium::WebDriver::Wait.new(:timeout => 10)
wait.until{attribute_is_present(fuzzy_button, 'style')}
wait.until{attribute_is_present(:id => 'fuzz', 'class')}
```
or
```
# How to use in case of assertion
expect(attribute_is_present(fuzzy_button, 'value')).to be true
expect(attribute_is_present(:id => 'fuzz', 'href')).to be true
```    
    
    
## <a name="attribute_absent"></a> attribute_is_absent 👀  
    This method makes checks if an attribute is absent from the html tag of an element   
- Pre condition
  * This method assumes element is present in the dom and only checks only attribute absence.
  * Will throw an error if element is absent from dom (use element_is_present method for this case)
- Parameters :
  * WebElement object or locator of element    
_(you can pass a web object defined using element method in page class **OR** element object found using find_element **OR** simply pass locator like {:id => 'some_id'} )_
  * attribute name (eg: style, class, href, value etc)
- Returns
  * true - if the attribute is absent/missing in html tag
  * false - if the attribute is present
- Usage
  * Can be used in waiting for a certain element attribute to be absent / go missing 
  * Can be used for asserting if a certain element attribute is absent
  * Real time usage can be javascript changing of element attribute assertions and waits

```
# How to use for waiting
wait = Selenium::WebDriver::Wait.new(:timeout => 10)
wait.until{attribute_is_absent(fuzzy_button, 'style')}
wait.until{attribute_is_absent(:id => 'fuzz', 'class')}
```
or
```
# How to use in case of assertion
expect(attribute_is_absent(fuzzy_button, 'value')).to be true
expect(attribute_is_absent(:id => 'fuzz', 'href')).to be true
```       
   
## <a name="attribute_match"></a> attribute_to_match 👀  
    This method makes checks if an attribute is present and matches exact value in the html tag of an element   
- Pre condition
  * This method assumes element is present in the dom and only compares attribute value.
  * Will throw an error if element is absent from dom (use element_is_present method for this case)
- Parameters :
  * WebElement object or locator of element    
_(you can pass a web object defined using element method in page class **OR** element object found using find_element **OR** simply pass locator like {:id => 'some_id'} )_
  * attribute name (eg: style, class, href etc)
  * attribute_Value (value to be compared with actual)
- Returns
  * true - if the attribute is present and its value matches the expected value
  * false - if the attribute is missing or if attribute value does not match
- Usage
  * Can be used in waiting for a certain element attribute value to change to different value
  * Can be used for asserting if a certain element attribute value actually changed to expected value
  * Real time usage can be javascript changing of element attribute values or classes
```
# How to use for waiting
wait = Selenium::WebDriver::Wait.new(:timeout => 10)
wait.until{attribute_to_match(fuzzy_button, 'class', 'round')}   # Parameter as WebElement
wait.until{attribute_to_match(:id => 'fuzz', 'class', 'square')}  # Paramter as locator hash
```
or
```
# How to use in case of assertion
expect(attribute_to_match(fuzzy_button, 'value', 'automation')).to be true
expect(attribute_to_match(:id => 'fuzz', 'href', '/en/web/hello-world')).to be true
```    
    
    
## <a name="attribute_contain"></a> attribute_to_contain 👀  
    This method makes checks if an attribute is present and contains a sub-string in its value in the html tag of an element   
- Pre condition
  * This method assumes element is present in the dom and only checks attribute value for sub-string.
  * Will throw an error if element is absent from dom (use element_is_present method for this case)
- Parameters :
  * WebElement object or locator of element    
_(you can pass a web object defined using element method in page class **OR** element object found using find_element **OR** simply pass locator like {:id => 'some_id'} )_
  * attribute name (eg: style, class, href etc)
  * attribute_Value (value to be compared with actual)
- Returns
  * true - if the attribute is present and its value contains the expected substring
  * false - if the attribute is missing or if attribute value does not contain the expected substring
- Usage
  * Can be used in waiting for a certain element attribute value to change to different value
  * Can be used for asserting if a certain element attribute value actually changed to expected value
  * Real time usage can be javascript changing of element attribute values or classes
```
# How to use for waiting
wait = Selenium::WebDriver::Wait.new(:timeout => 10)
wait.until{attribute_to_contain(fuzzy_button, 'class', 'round')}    # Parameter as WebElement
wait.until{attribute_to_contain(:id => 'fuzz', 'class', 'square')}  # Paramter as locator hash
```
or
```
# How to use in case of assertion
expect(attribute_to_contain(fuzzy_button, 'value', 'automation')).to be true
expect(attribute_to_contain(:id => 'fuzz', 'href', '/en/web/hello-world')).to be true
```    