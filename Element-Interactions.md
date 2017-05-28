# Element Interactions  
  
## <a name="visible"></a> element_is_visible :eyes:  
>**This method assumes the element is present on the page(DOM) and checks its visibility on the page.**   
- Parameters :
  * WebElement object or locator of element    
_(you can pass a web object defined using element method in page class **OR** element object found using find_element **OR** simply pass locator like {:id => 'some_id'} )_   
- Returns
  * true - if the element is visible
  * false - if the element is not visible

  
    
## <a name="invisible"></a> element_is_invisible :eyes:  
>**This method assumes the element is present on the page(DOM) and checks if its hidden on the page.**      
- Parameters :
  * WebElement object or locator of element    
_(you can pass a web object defined using element method in page class **OR** element object found using find_element **OR** simply pass locator like {:id => 'some_id'} )_    
- Returns
  * true - if the element is invisible or hidden
  * false - if the element is not visible
     
    
    
## <a name="enabled"></a> element_is_enabled :eyes:  
>**This method assumes the element is present on the page(DOM) and checks if its enabled on the page.**    
- Parameters :
  * WebElement object or locator of element    
_(you can pass a web object defined using element method in page class **OR** element object found using find_element **OR** simply pass locator like {:id => 'some_id'} )_   
- Returns
  * true - if the element is enabled
  * false - if the element is not disabled
   
    
    
## <a name="disabled"></a> element_is_disabled :eyes:  
>**This method assumes the element is present on the page(DOM) and checks if its disabled on the page.**   
- Parameters :
  * WebElement object or locator of element    
_(you can pass a web object defined using element method in page class **OR** element object found using find_element **OR** simply pass locator like {:id => 'some_id'} )_   
- Returns
  * true - if the element is disabled or un-interactable
  * false - if the element is enabled


## <a name="click"></a> element_is_clickable :eyes:  
>**This method assumes the element is present on the page(DOM) and checks if its clickable on the page.**   
>**As per Selenium WebDriver a button or a link can only be clicked if it is visible and enabled.**    
>**Hence this condition check both.**   
- Parameters :
  * WebElement object or locator of element    
_(you can pass a web object defined using element method in page class **OR** element object found using find_element **OR** simply pass locator like {:id => 'some_id'} )_   
- Returns
  * true - if the element is clickable (visible and enabled)
  * false - if the element not clickable (either is invisible or visible but disabled)
   
   
## <a name="present"></a> element_is_present :eyes:  
>**This method makes checks the element is present in the DOM of the page.**  
>**(Selenium throws ElementNotFound Exception if we try to locate element not present in DOM).**
>**This method is very useful when dynamically elements are inserted into DOM using Ajax requests.** 
- Parameters :
  * Locator hash ({:id => 'some_id'}) 
- Returns
  * true - if the element is present in the DOM
  * false - if the element is absent from the DOM
   
    
## <a name="absent"></a> element_is_absent :eyes:  
>**This method makes checks the element is absent from the DOM.**   
>**This method is very useful when dynamically elements are removed from DOM using Ajax requests.**   
- Parameters :
  * Locator hash ({:id => 'some_id'})
- Returns
  * true - if the element is absent from DOM
  * false - if the element is present in DOM
    

## <a name='usage'> Usage :eyes:
There are mainly 2 situation where these conditions can be used:    
1. Waiting for certain condition to become true . 
2. Asserting the condition to expected value.   

>**Note: These methods are mostly useful when Async Javascript, Ajax, Angular changes any element states in the DOM without reloading the page.**

Examples:     
Waiting for the condition using locator.
```         
wait = Selenium::WebDriver::Wait.new(:timeout => 10)
wait.until{element_is_present(:id => 'fuzz')}  
```    
     
Waiting for condition using web-element.   
```      
temp_element = @driver.find_element(:id => 'some_id')
wait = Selenium::WebDriver::Wait.new(:timeout => 10)
wait.until{element_is_visible(:id => 'temp_element')}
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
    wait.until{element_is_clickable(login_button)}
    login_button.click
  end
end  
```  
   
Waiting for condition using internal waiting method.   
This helps in saving the trouble of creating a wait object everytime.   
```   
waiting(10).until{element_is_enabled(temp_element)}
waiting(10).until{element_is_clickable(:id => login_button)} 
```  

Asserting if a certain condition has met its expected value
```
expect(element_is_disabled(dis_element)).to be true
expect(element_is_invisible(:xpath => '//div[@name='hide']')).to be true
```   
     