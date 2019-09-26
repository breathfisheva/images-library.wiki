## Automation Preparation
We should consider the following issues when start Automation:
* tools 
* framework
* how to structure test automation code
* reusable components
* naming

<br/>

## Automation Type


<br/>

## Coding
* Code store in git
* Following the branch strategy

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



