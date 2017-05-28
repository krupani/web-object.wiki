# Element Properties

## <a name="attribute_present"></a> attribute_is_present 👀  
>**This method assumes the element is present on the page(DOM) and checks if a particular attribute inside the element is present.**   
- Parameters :
  * WebElement object or locator of element    
_(you can pass a web object defined using element method in page class **OR** element object found using find_element **OR** simply pass locator like {:id => 'some_id'} )_
  * attribute name (eg: style, class, href, value etc)
- Returns
  * true - if the attribute is present in html tag
  * false - if the attribute is missing

    
## <a name="attribute_absent"></a> attribute_is_absent 👀  
>**This method assumes the element is present on the page(DOM) and checks if a particular attribute inside the element is absent.**   

- Parameters :
  * WebElement object or locator of element    
_(you can pass a web object defined using element method in page class **OR** element object found using find_element **OR** simply pass locator like {:id => 'some_id'} )_
  * attribute name (eg: style, class, href, value etc)
- Returns
  * true - if the attribute is absent/missing in html tag
  * false - if the attribute is present
     
   
## <a name="attribute_match"></a> attribute_to_match 👀  
>**This method assumes the element is present on the page(DOM) and checks if a particular attribute inside the element exactly matches a certain value passed as parameter.**   

- Parameters :
  * WebElement object or locator of element    
_(you can pass a web object defined using element method in page class **OR** element object found using find_element **OR** simply pass locator like {:id => 'some_id'} )_
  * attribute name (eg: style, class, href etc)
  * attribute_Value (value to be compared with actual)
- Returns
  * true - if the attribute is present and its value matches the expected value
  * false - if the attribute is missing or if attribute value does not match
 
    
    
## <a name="attribute_contain"></a> attribute_to_contain 👀  
>**This method assumes the element is present on the page(DOM) and checks if a particular attribute inside the element contains a certain value passed as parameter.**   
- Parameters :
  * WebElement object or locator of element    
_(you can pass a web object defined using element method in page class **OR** element object found using find_element **OR** simply pass locator like {:id => 'some_id'} )_
  * attribute name (eg: style, class, href etc)
  * attribute_Value (value to be compared with actual)
- Returns
  * true - if the attribute is present and its value contains the expected substring
  * false - if the attribute is missing or if attribute value does not contain the expected substring


## <a name='usage'> Usage :eyes:
There are mainly 2 situation where these conditions can be used:    
1. Waiting for certain element attribute to change to a different value . 
2. Asserting the condition to verify element attribute is as expected.    
>**Note: These conditions are useful when Ajax, Angular or Javascript changes DOM element attributes dynamically without reloading the page.**

Examples:     
Waiting for the condition using locator.
```         
wait = Selenium::WebDriver::Wait.new(:timeout => 10)
wait.until{attribute_is_present(:id => 'fuzz', 'href')}  
```    
     
Waiting for condition using web-element.   
```      
temp_element = @driver.find_element(:id => 'some_id')
wait = Selenium::WebDriver::Wait.new(:timeout => 10)
wait.until{attribute_to_match(:id => 'temp_element', 'class', 'temp')}
```   
   
Waiting for condition inside page class using page-object element.   
```  
class Login < WebObject
  element :username_field, {:id => 'uname'}
  element :password_field, {:id => 'pwd'}
  element :login_button, {:css => '.signin'}

  def login_to_portal(username, password)
    username_field.send_keys(username)
    password_field.send_keys(password)
    wait = Selenium::WebDriver::Wait.new(:timeout => 10)
    wait.until{attribute_is_absent(login_button, 'disabled')}
    login_button.click
  end
end  
```  
   
Waiting for condition using internal waiting method.   
This helps in saving the trouble of creating a wait object everytime.   
```   
waiting(10).until{attribute_contains(temp_element, 'href', 'example.com')}
waiting(10).until{attribute_to_match(:id => login_button, 'type', 'button')} 
```  

Asserting if a certain condition has met its expected value
```
expect(attribute_is_present(:id => 'fuzz', 'href')).to be true
expect(attribute_contains(temp_element, 'href', 'example.com')).to be true
```   
     