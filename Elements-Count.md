# Elements Count

## <a name='elements_more'></a> elements_count_to_be_more_than :eyes:
>**This method take the locator as parameter and counts the occurrence of the element in the DOM and return boolean true if the count is greater then expected value passed in parameter.** 
- Parameters :
  * Locator of element. _Eg: like {:id => 'some_id'} )_ 
  * Expected Count  
- Returns
  * true - if the element count is greater than passed value in parameter
  * false - if the element is count is lesser or equal to the passed value in parameter

## <a name='elements_less'></a> elements_count_to_be_less_than :eyes:
>**This method take the locator as parameter and counts the occurrence of the element in the DOM and return boolean true if the count is lesser then expected value passed in parameter.** 
- Parameters :
  * Locator of element. _Eg: like {:id => 'some_id'} )_ 
  * Expected Count  
- Returns
  * true - if the element count is lesser than passed value in parameter
  * false - if the element is count is greater or equal to the passed value in parameter.  

## <a name='elements_equal'></a> elements_count_to_be_equal_to :eyes:
>**This method take the locator as parameter and counts the occurrence of the element in the DOM and return boolean true if the count is equal to expected value passed in parameter.** 
- Parameters :
  * Locator of element. _Eg: like {:id => 'some_id'} )_ 
  * Expected Count  
- Returns
  * true - if the element count is equal to the passed value in parameter
  * false - if the element is count is greater than or less than the passed value in parameter

## <a name='usage'> Usage :eyes:
There are mainly 2 situation where these conditions can be used:    
1. Waiting for certain elements count to change to a different value . 
2. Asserting the condition to expected value.   

>**Note: These methods are mostly useful when Async Javascript, Ajax, Angular inserts elements into the DOM without reloading the page.**

Examples:     
Waiting for the condition using locator.
```         
wait = Selenium::WebDriver::Wait.new(:timeout => 10)
wait.until{elements_count_to_be_more_than(:id => 'fuzz'),5}  
```        
   
Waiting for condition using internal waiting method.   
This helps in saving the trouble of creating a wait object everytime.   
```   
waiting(10).until{elements_count_to_be_less_than(:css => .abc#xyz), 7}
waiting(10).until{elements_count_to_be_equal_to(:id => login_button),5} 
```  

Asserting if a certain condition has met its expected value
```
expect(elements_count_to_be_more_than(:css => .abc#xyz),7).to be true
expect(elements_count_to_be_equal_to(:xpath => '//div[@name='hide']'),3).to be false
```   
     