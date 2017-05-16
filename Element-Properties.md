# Element Properties

## <a name="attribute_present"></a> attribute_is_present 👀  
    This method makes checks if an attribute is present in the html tag of an element   
- Pre condition
  * This method assumes element is present in the dom and only checks only attribute presence.
  * Will throw an error if element is absent from dom (use element_is_present method for this case)
- Parameters :
  * WebElement object (you can pass a web object defined using element method or element found using find_element)
  * Locator hash ({:id => 'some_id'})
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
  * WebElement object (you can pass a web object defined using element method or element found using find_element)
  * Locator hash ({:id => 'some_id'})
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
