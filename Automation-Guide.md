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



