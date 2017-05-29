# Text Conditions

## <a name='present'></a> text_to_be_on_page :eyes:
>**This conditions takes a string text as a parameter and search through the entire body of the page for the string text and returns boolean true if found else false.**   
- Parameters :
  * String Text     
- Returns
  * true - if the string text is found in the body of the page
  * false - if the string text is not found in the body of the page

## <a name='present_in_element'></a> text_in_element_to_match
>**This condition take element or element locator and string text as parameter and then checks the presence of the text inside the element.**
- Parameter :
  * WebElement object or locator of element    
_(you can pass a web object defined using element method in page class **OR** element object found using find_element **OR** simply pass locator like {:id => 'some_id'} )_    
  * String text   
- Returns
  * true - if the text in element exactly matches expected string text
  * false - if the text in element does not match expected string text


## <a name='included_in_element'></a>  text_in_element_to_contain :eyes:
>**This condition take element or element locator and string text as parameter and then checks the presence of the text inside the element and returns true if text is included.**
- Parameter :
  * WebElement object or locator of element    
_(you can pass a web object defined using element method in page class **OR** element object found using find_element **OR** simply pass locator like {:id => 'some_id'} )_    
  * String text   
- Returns
  * true - if the text in element contains expected string text
  * false - if the text in element does not include expected string text


## <a name='usage'> Usage :eyes:
There are few situation where these conditions can be used:    
1. Waiting for certain text to appear on page.
2. Waiting for a certain text to appear or update inside an element 
3. Asserting the text is present or updated on the page.   
4. Asserting the text has appeared or updated inside an element
>**Note: These conditions are useful when Ajax, Angular or Javascript changes or updates the html DOM element attributes dynamically without reloading the page.**

Examples:     
Waiting for the condition using locator.
```         
wait = Selenium::WebDriver::Wait.new(:timeout => 10)
wait.until{text_to_be_on_page('some_text')}
wait.until{text_in_element_to_match(:id => 'some_id', 'some_text')}  
```    
     
Waiting for condition using web-element.   
```      
temp_element = @driver.find_element(:id => 'some_id')
wait = Selenium::WebDriver::Wait.new(:timeout => 10)
wait.until{text_in_element_to_match('temp_element', 'some_text')}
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
    wait.until{text_in_element_to_contain(login_button, 'Log')}
    login_button.click
  end
end  
```  
   
Waiting for condition using internal waiting method.   
This helps in saving the trouble of creating a wait object everytime.   
```   
waiting(10).until{text_in_element_to_contain(temp_element, 'temp_text')}
waiting(10).until{text_to_be_on_page('some_text')} 
```  

Asserting if a certain condition has met its expected value
```
expect(text_in_element_to_match(:id => 'fuzz', 'fuzzy text')).to be true
expect(text_to_be_on_page('test_text')).to be false
```   
     