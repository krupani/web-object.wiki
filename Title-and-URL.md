# Title and URL

## <a name=‘title_match’></a> title_to_match :eyes:
>**This conditions take a string text as parameter and checks for an exact match with the page title to return boolean true otherwise returns false**   
- Parameters :
  * String Text     
- Returns
  * true - if the page title matches exactly with the passed string text
  * false - if the page title does not match exactly with the passed string text

## <a name=‘title_contain’></a> title_to_contain :eyes:
>**This conditions take a string text as parameter and checks if the page title has the passed parameter as its sub string and to returns boolean true otherwise returns false**   
- Parameters :
  * String Text     
- Returns
  * true - if the page title has substring of the passed string text
  * false - if the page title does not have a substring of the passed string text


## <a name=‘url_match’></a> url_to_match :eyes:
>**This conditions take a string text as parameter and checks for an exact match with the page url to return boolean true otherwise returns false**   
- Parameters :
  * String Text     
- Returns
  * true - if the page url matches exactly with the passed string text
  * false - if the page url does not match exactly with the passed string text


## <a name=‘url_contain’></a> url_to_contain :eyes:
>**This conditions take a string text as parameter and checks if the page url has the passed parameter as its sub string and to returns boolean true otherwise returns false**   
- Parameters :
  * String Text     
- Returns
  * true - if the page url has substring of the passed string text
  * false - if the page url does not have a substring of the passed string text

## <a name='usage'> Usage :eyes:
There are few situation where these conditions can be used:    
1. Waiting for certain page with specific url.  
2. Waiting for a certain page with specific title.  
3. Asserting the url of the page.     
4. Asserting the page title.  
>**Note: These conditions are useful when Ajax, Angular or Javascript changes or updates the page url or page title without reloading the page.**

Examples:     
Waiting for the condition.
```         
wait = Selenium::WebDriver::Wait.new(:timeout => 10)
wait.until{title_to_match('some_text')}
wait.until{url_to_contain(‘some_url.ae’)}  
```    
   
Waiting for condition using internal waiting method.   
This helps in saving the trouble of creating a wait object everytime.   
```   
waiting(10).until{title_to_contain('temp_text')}
waiting(10).until{url_to_match(‘https://abc.com/pqr/xyz#some_id’)} 
```  

Asserting if a certain condition has met its expected value
```
expect(title_to_match('fuzzy text')).to be true
expect(url_to_match('https://abc.com/pqr/xyz#some_id')).to be false
```   
     