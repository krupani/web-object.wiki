## Alerts

## <a name="visible"></a> alert_present? :eyes:  
    This method makes checks if alert is present on page.     
- Returns
  * true - if the alert is present
  * false - if the alert is not present
- Usage
  * Can be used in waiting for alert before accepting or rejecting it   
_(this can avoid test failure with NoAlertPresent Exception which WebDriver throws if you try to switch to alert before making sure it is present on the page)_   

```
# How to use for waiting
wait = Selenium::WebDriver::Wait.new(:timeout => 10)
wait.until{alert_present?}
```