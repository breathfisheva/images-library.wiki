## Automation Preparation
We should consider the following issues when start Automation:
* tools 
* framework
* how to structure test automation code
* reusable components
* naming

<br/>

## Automation Type
When decide what type of automation should do and how many features should automated, we can take a look at these test pyramid, considering everything as shown below 
<br/>

<img src="https://user-images.githubusercontent.com/24584325/65664691-71b09b00-e06c-11e9-9804-69fc4bc111eb.png" width="300" align=center/>

#### For UI Automation
* Stable - automation brings extra value
* Likely to change - don't automate, you will spend more time maintaining (redoing) these tests.
* Automated as many as possible is not correct, we should consider:
    1. Take all your test scripts (say, 100)
    1. Decide which are automatable (80)
    1. Sort them by priority (blockers, critical, minor)
    1. Automate the blockers and critical ones first (say, 20/80)

#### For API Automation
To approach API testing:
* API doc
> request format, response, error codes, resource, mandatory parameters, optional parameters, headers, etc. The doc can be maintained in various tools like Swagger which is open source.
* Do functional API testing
> if an API takes n parameters to get the response in which m are mandatory parameters and others are optional, then one test case should be to try different combinations of parameters and verify the response. Another test case might verify the headers and try to run API without passing authentication and verify the error code.
* Do Integration API testing
> test the API and all its dependent APIs or functions. This also includes testing API response, the data it should return to another API or method and what happens if this API fails.
* If a api will exist performance issue, we should considering do loading testing
> 1. big concurrent testing 2.only one concurrent but with big data 
* For some API, also need do security testing
* Try to mock other components which we not aim to test

#### For Unit Test
The following guidelines describe how to write proper unit tests:
* Unit tests have one assert per test.
* Avoid if-statements in a unit test.
> An if-statement in a test means the test is designed to do different things
* Unit tests only “new()” the unit under test.
* Unit tests do not contain hard-coded values unless they have a specific meaning.
* Unit tests are stateless.
> Nothing is worse than passing tests, and a broken application in production.

<br/>
<br/>

## Coding
* Code store in git
* For the main method or complex method should have unit test
* Following the branch strategy (this is a super simple one, when the team is bigger, we should improve this flow, but for small team, it is enough.)
<img src="https://user-images.githubusercontent.com/24584325/65664406-d6b7c100-e06b-11e9-9284-8a2477a4e634.png" width="500" align=center/>

<br/>
<br/>

## Continuous Integration
For automation CI we should consider the following issues:

* Tools: like Jenkins
* Trigger:
   * at regular time
      * Run High Importance test cases every day
      * Run Medium Importance test cases every week
      * Run Low Importance test cases every month/release
   * when dev code changed
* Send test report to related people
   * pass/fail rate
   * failed test cases with error log
   * code coverage
* Other rules
   * Run the automation at the mid-night to avoid the peak (to lower the affect to the service)
   * TO stagger different team's automation (to avoid affecting each other)



