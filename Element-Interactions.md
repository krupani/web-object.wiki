# Element Interactions  
  
## <a name="visible"></a> element_is_visible :eyes:  
    This method makes checks the element is visible on the page.   
- Pre condition
  * This method assumes element is present in the dom and only checks visibility
  * Will throw an error if element is absent from dom (use element_is_present method for this case)
- Parameters :
  * WebElement object or locator of element    
_(you can pass a web object defined using element method in page class **OR** element object found using find_element **OR** simply pass locator like {:id => 'some_id'} )_   
- Returns
  * true - if the element is visible
  * false - if the element is not visible
- Usage
  * Can be used in waiting for a certain element to become visible
  * Can be used for asserting if a certain element is visible or invisible

```
# How to use for waiting
wait = Selenium::WebDriver::Wait.new(:timeout => 10)
wait.until{element_is_visible(fuzzy_button)}
wait.until{element_is_visible(:id => 'fuzz')}
```
or
```
# How to use in case of assertion
expect(element_is_visible(fuzzy_button)).to be true
expect(element_is_visible(:id => 'fuzz')).to be true
```   
    
## <a name="invisible"></a> element_is_invisible :eyes:  
    This method makes checks the element is invisible or hidden on the page.   
- Pre condition
  * This method assumes element is present in the dom and only checks invisibility or hidden condition
  * Will throw an error if element is absent from dom (use element_is_present / element_is_absent method for this case)
- Parameters :
  * WebElement object or locator of element    
_(you can pass a web object defined using element method in page class **OR** element object found using find_element **OR** simply pass locator like {:id => 'some_id'} )_    
- Returns
  * true - if the element is invisible or hidden
  * false - if the element is not visible
- Usage
  * Can be used in waiting for a certain element to become invisible or hidden
  * Can be used for asserting if a certain element is visible or invisible

```
# How to use for waiting
wait = Selenium::WebDriver::Wait.new(:timeout => 10)
wait.until{element_is_invisible(fuzzy_button)}
wait.until{element_is_invisible(:id => 'fuzz')}
```
or
```
# How to use in case of assertion
expect(element_is_invisible(fuzzy_button)).to be true
expect(element_is_invisible(:id => 'fuzz')).to be false
```     
    
    
## <a name="enabled"></a> element_is_enabled :eyes:  
    This method makes checks the element is enabled to interact on the page.   
- Pre condition
  * This method assumes element is present in the dom and only checks if it is enabled
  * Will throw an error if element is absent from dom (use element_is_present method for this case)
- Parameters :
  * WebElement object or locator of element    
_(you can pass a web object defined using element method in page class **OR** element object found using find_element **OR** simply pass locator like {:id => 'some_id'} )_   
- Returns
  * true - if the element is enabled
  * false - if the element is not disabled
- Usage
  * Can be used in waiting for a certain element to become enabled
  * Can be used for asserting if a certain element is enabled or disabled

```
# How to use for waiting
wait = Selenium::WebDriver::Wait.new(:timeout => 10)
wait.until{element_is_enabled(fuzzy_button)}
wait.until{element_is_enabled(:id => 'fuzz')}
```
or
```
# How to use in case of assertion
expect(element_is_enabled(fuzzy_button)).to be true
expect(element_is_enabled(:id => 'fuzz')).to be true
```    
    
    
## <a name="disabled"></a> element_is_disabled :eyes:  
    This method makes checks the element is disabled and non-interactable on the page.   
- Pre condition
  * This method assumes element is present in the dom and only checks if it is disabled
  * Will throw an error if element is absent from dom (use element_is_present method for this case)
- Parameters :
  * WebElement object or locator of element    
_(you can pass a web object defined using element method in page class **OR** element object found using find_element **OR** simply pass locator like {:id => 'some_id'} )_   
- Returns
  * true - if the element is disabled or un-interactable
  * false - if the element is enabled
- Usage
  * Can be used in waiting for a certain element to become disabled
  * Can be used for asserting if a certain element is enabled or disabled

```
# How to use for waiting
wait = Selenium::WebDriver::Wait.new(:timeout => 10)
wait.until{element_is_disabled(fuzzy_button)}
wait.until{element_is_disabled(:id => 'fuzz')}
```
or
```
# How to use in case of assertion
expect(element_is_disabled(fuzzy_button)).to be true  # where fuzzy button is object of WebElement
expect(element_is_disabled(:id => 'fuzz')).to be true
``` 


## <a name="click"></a> element_is_clickable :eyes:  
    This method makes checks the element is clickable (visible and enabled) on the page.    
    As per Selenium WebDriver a button or a link can only be clicked if it is visible and enabled.    
    Hence this condition check both.   
- Pre condition
  * This method assumes element is present in the dom and only checks if it is visible and enabled
  * Will throw an error if element is absent from dom (use element_is_present method for this case)
- Parameters :
  * WebElement object or locator of element    
_(you can pass a web object defined using element method in page class **OR** element object found using find_element **OR** simply pass locator like {:id => 'some_id'} )_   
- Returns
  * true - if the element is clickable (visible and enabled)
  * false - if the element not clickable (either is invisible or visible but disabled)
- Usage
  * Can be used in waiting for a certain element to become clickable
  * Can be used for asserting if a certain element is clickable

```
# How to use for waiting
wait = Selenium::WebDriver::Wait.new(:timeout => 10)
wait.until{element_is_clickable(fuzzy_button)}
wait.until{element_is_clickable(:id => 'fuzz')}
```
or
```
# How to use in case of assertion
expect(element_is_clickable(fuzzy_button)).to be true  # where fuzzy button is object of WebElement
expect(element_is_clickable(:id => 'fuzz')).to be true
``` 
   
   
## <a name="present"></a> element_is_present :eyes:  
    This method makes checks the element is present in the DOM of the page.   
- Parameters :
  * Locator hash ({:id => 'some_id'}) 
- Returns
  * true - if the element is present in the DOM
  * false - if the element is absent from the DOM
- Usage
  * Can be used in waiting for a certain element to be present (HTML Injections) (Ajax elements)
  * Can be used for asserting if a certain element is present in DOM

```
# How to use for waiting
wait = Selenium::WebDriver::Wait.new(:timeout => 10)
wait.until{element_is_present(:id => 'fuzz')}
```
or
```
# How to use in case of assertion
expect(element_is_present(:id => 'fuzz')).to be true
```   
    
## <a name="absent"></a> element_is_absent :eyes:  
    This method makes checks the element is absent from the DOM.   
    (Selenium throws ElementNotFound Exception if we try to locate element not present in DOM).   
- Parameters :
  * Locator hash ({:id => 'some_id'})
- Returns
  * true - if the element is absent from DOM
  * false - if the element is present in DOM
- Usage
  * Can be used in waiting for a certain element to be gone (Ajax elements) (HTML node removal / refresh)
  * Can be used for asserting if a certain element is not present or absent from DOM or gone from page

```
# How to use for waiting
wait = Selenium::WebDriver::Wait.new(:timeout => 10)
wait.until{element_is_absent(:id => 'fuzz')}
```
or
```
# How to use in case of assertion
expect(element_is_absent(:id => 'fuzz')).to be false
```     
