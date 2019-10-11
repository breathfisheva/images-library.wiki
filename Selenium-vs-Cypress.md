## Architecture
#### Selenium Basic Architecture
Separate to 3 parts , these 3 parts run different in processes, they communicate through network.

Test code, which is typically running in one process, the browserdriver run in a custom addition process , which 
is outside of the browser and outside of the test code. They communicate through network.

![image](https://user-images.githubusercontent.com/24584325/66625718-05b36280-ec28-11e9-99d8-cbb8c42d3de3.png)

#### Cypress Basic Architecture
Unlike the selenium , the cypress run in the browser in the Javascript runtime environment. so 
- no need any network communication, which brings it to be "developer friendly test automation."
- as it run in the browser, so can do very unique DOM manipulate directly in the browser during testing.

<img src="https://user-images.githubusercontent.com/24584325/66626040-54153100-ec29-11e9-8134-a1527709665d.png" width="300" />

## Synthetic vs Native Events
#### Selenium
support both synthetic events and native events.

#### Cypress
Cypress only supports synthetic events. Since it is running in the browser, Cypress allows the testing developers to test all the functions you can execute in the browser's JavaScript runtime.

## Test Pyramid 


reference: https://www.xenovation.com/blog/software-testing/cypress-vs-selenium
