## 0 QA PROCESS SUMMARY
![](https://github.com/breathfisheva/images-library/blob/master/%E8%B7%A8%E9%83%A8%E9%97%A8%E5%88%86%E9%98%B6%E6%AE%B5%E4%B8%9A%E5%8A%A1%E6%B5%81%E7%A8%8B%E5%9B%BE%EF%BC%88%E6%B3%B3%E9%81%93%E5%9B%BE-%E5%88%86%E9%98%B6%E6%AE%B5%EF%BC%89%E6%A8%A1%E6%9D%BF.png)

<br/>
<br/>

## 1 QA INVOLVED DURING PLANNING PHASE

#### FOR FEATURES
1. learn about features 
1. find unreasonable issues:
   * UI design 
   * Dev design 
   * Business logic , requirement
   * Incompatibility with old system 

#### FOR TEST
1. considering testability (how to test and test cases)
1. considering automation issues

<br/>

## 2 WRITE TEST CASES

#### PLACE
Test cases store in ? (need define a place to put all test cases)

#### CONTENT
A test case should contains "Name, Summary, Steps, Test Importance, Status"

#### WRITE GUIDLINE
Test cases written in "BDD" (Behavior-Driven Development) test case style - Given X, When Y, Then Z 
   * Given means precondition
   * When means action, if have series actions , can use And 
   * Then means result, every step has an expected outcome, especially important in automation
> precondition should be used only if necessary, e.g. "Run only on Firefox", otherwise can be left blank.

#### STRUCTURE
Test cases should be organized into Test Suites (folders) according to sub-features or categories

<br/>

## 3 REVIEW TEST CASES
*  Send test cases to PO/PM/DEV before review meeting
*  Review test cases should focus on business logic, compatibility with old system, make sure not missing test cases, and whole team is in same page
> on the test cases review meeting focus on the business logic, compabilities and missing test cases, no need to be too detail. just make sure whole team is in the same page.

<br/>

## 4 EXECUTE TEST CASES
Test cases execute record should including 3 parts:

* Executor 
> The person who will executor this test cases.

* Status
> "In Design" if incomplete <br/>
"Ready for Review" when the test case is ready for test case review <br/>
"Pass" if the test case is pass <br/>
"Fail" if the test case is fail <br/>
"Block" if we cannot execute test cases when it is blocked <br/>

* Environment
> DEV <br/>
QA/STG <br/>
LIVE <br/>

<br/>

## 5 CHECK STATUS 
Set multiple milestones to check test status, for the following scenarios should inform whole team to discuss:
* Spend too much time on fixing critical bugs, which would need re-testing, will impact the release date.
* Developers delays in delivering completed Test items will impact test timescale and release quality.
* Some features cannot be testable on testing environment.
* Unexpected dependencies between test items and service components, that need revision the test scenarios and related test cases.
* Requirement changed( extend scope | function change)

<br/>

## 6 REPORT
Create the test report and send to the team member and stakeholder.
> more detail refer to Test Report doc

<br/>

## 7 LIVE DEFECTS ANALYZE&REPORT
Try to find the root cause of the live defect to avoid same issue in the future.
> more detail refer to Live Defects Analyze Method doc

