## Agenda

[1. Architecture](#Architecture)  

[2. Synthetic vs Native Events](#Synthetic-vs-Native-Events)

[3. Test Pyramid ](#Test-Pyramid )

[4. Library vs Framework](#Library-vs-Framework)

[5. Programming language](#Programming-language)

[6. Synchronization and Asynchronization](#Synchronization-and-Asynchronization)

---

## Architecture
#### Selenium Basic Architecture

The **browser webdriver** work as a server, <br/>
the **test code** and **browser webdriver** communicate using Json Wire Protocol through HTTP.  <br/>
then the **browser webdriver** convert the code to the command which can be recognized by different **real browsers** and send the command to **real browsers** through HTTP.

![image](https://user-images.githubusercontent.com/24584325/67061932-6694ea80-f194-11e9-9107-95745063452d.png)

##### example 
<img src="https://user-images.githubusercontent.com/24584325/66632621-7ca62680-ec3b-11e9-9158-91d218e87814.png" width="500" />


#### Cypress Basic Architecture
Unlike the selenium, the test code , application is both run in the browsers. so we can visit the real DOM elements directly, so:
- no need any network communication, it will be more quick than selenium which brings it to be "developer friendly test automation."
- as it run in the browser, so can do very unique DOM manipulate directly in the browser during testing.

<img src="https://user-images.githubusercontent.com/24584325/66626040-54153100-ec29-11e9-8134-a1527709665d.png" width="300" />

<br/>
<br/>

## Synthetic vs Native Events
#### Selenium
support both synthetic events and native events.

#### Cypress
Cypress only supports synthetic events. Since it is running in the browser, Cypress allows the testing developers to test all the functions you can execute in the browser's JavaScript runtime.

<br/>
<br/>

## Test Pyramid 
Selenium works in the UI part of the pyramid. Cypress is there as well, but Cypress is also very good in Integration tests and unit testing.

<img src="https://user-images.githubusercontent.com/24584325/66632034-24baf000-ec3a-11e9-8373-f035e533ec05.png" width="500" />

1. In the bottom are the unit tests. They are fast and test most of the functions in your code.
2. Integration testing (API Testing)
> Modern web applications process data from APIs. With integration testing, we want to be in control of this data.
We want for e.g. to test how web application behaves when API returns an error. If we have stable and well-tested。 By stubbing the data web application works with it is possible to fully test the web application.
API this scenario we won’t be able to test in reality.
3. UI testing
>  UI tests are the one executed against deployed, configured and working web application. They are slow and flaky, thus they are limited in number. 

<br/>
<br/>

## Library vs Framework
#### Selenium is a library
selenium can be bundle with any framework/tool.
If you want to make real UI automation you have to combine it with a unit testing framework or make your own runner; you may want to add assertions library or reporting one. 

#### Cypress is a framework
Cypress, on the other hand, is a complete framework. You install it and start writing tests.It includes 
- Mocha, very famous JavaScript unit testing framework; 
- Chai is assertions library; 
- Chai-jQuery adds jQuery chainer methods to Chai; 
- Sinon is famous JavaScript mocking library that provides mocks, stubs, and spies; 
- Sinon-Chai brings Chai assertions on stubs and spies.


<br/>
<br/>

## Programming language
<img src="https://user-images.githubusercontent.com/24584325/66696411-67de9700-ecfe-11e9-801e-952fe8771591.png" width="600" />


<br/>
<br/>

## Synchronization and Asynchronization
#### Cypress
Cypress is asynchronous and relies on timeouts to know when to stop waiting on an app to get into the expected state. Timeouts can be configured globally, or on a per-command basis.

#### Selenium
Need write the wait function manually.

```
reference: 
https://www.xenovation.com/blog/software-testing/cypress-vs-selenium
```

