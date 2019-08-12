## WHY

<br/>

For a better bug management, improve work efficiency on an Agile team. We should meet these 2 requirements:

#### Make your bugs visible
When we have many projects , and different project have many bugs, some bug are in progress , some bugs are in close and some bugs are deferrer. So we need a way to make our bugs visible, make sure we are all clear about bug status at a glance.


#### Prioritize your bugs

When Agile teams allow the backlog of reported bugs to grow organically, it can spiral out of control and become completely unmanageable. That’s why it’s paramount to prioritize bugs, and do it the right way.

<br/>
<br/>

## HOW

#### Bug lifecycle 
> FOR WORK FLOW
<br/>
The bug has different states in the Life Cycle. The Life cycle of the bug can be shown diagrammatically as follows: <br/>
<br/>
  
    We have 3 environments (dev, staging and production), I will recommend to choose staging 
    environment to be feature test environment, because dev environment is not stable and 
    have some features which will not release now.)

<br/>

![bug lifecycle](https://github.com/breathfisheva/images-library/blob/master/bug%20lifecycle2.png?raw=true)

<br/>

#### Bug Contents
> FOR BUG PRIORITY
<br/>

* use GitHub labels for **feature component** , **priority** ("block", "high", "medium" and "low") and **issue type**(bug).
* use projects to link bug to specified project board, then we can use the project board to track bugs.
* add environment info to bug title (like [stg] [pro] ...), then we can know which environment has this bug at the first glance.
* assign bug to developers and PM (dev fix bug and PM track all issues about project he/she owned). 
* for the description, at least should have clear reproduce steps. sometimes need add test account and test os/device/browser info. if you can add some curl, brief analysis , that will be good.

![](https://github.com/breathfisheva/images-library/blob/master/bug%20properties2.png?raw=true)

#### Github Project - Bug Board

> FOR BUG VISUALIZATION
<br/>

* for devs: know which bugs assign to them , let qa know which bug is fix
* for qas: view/update all bugs and their status  
* for pm/po/other: view all bugs' status , decide whether fix or deferrer

![](https://github.com/breathfisheva/images-library/blob/master/bug%20board%20process2.png?raw=true)

<br/>
<br/>

#### SLACK + EMAIL + GITHUB - Notification 

> FOR TRACK BUGS' UPDATES
<br/>

sometimes you will be mentioned on GitHub issue. if you not check your email , this kind message will be ignored easily. But if we can receive this kind message on Slack, then you can be notified immediately.

we can use **slack + email app** to get the GitHub mentioned notification.

* create an email to receive the mention information on GitHub
* create a channel on slack
* install email app on slack, and connect to your email address

This is an example:

![](https://github.com/breathfisheva/images-library/blob/master/slack%20mention%20reminder2.png?raw=true) 

<br/>
<br/>

#### Milestone - For Sprint/Release list

> FOR RELEASE PROGRESS
<br/>

There will be many bugs in each sprint/release, these bugs are everywhere, but for regression testing, we should pay an attention to these bugs. So we should have a sprint's/release's bug list. 

For this scenario Github's Milestone is a good choice. We can use Milestone to link bugs to different sprint/release, and we also can know the bugs status.

This is an example:

![](https://github.com/breathfisheva/images-library/blob/master/milestone2.png?raw=true)

<br/>
<br/>

## SUMMARY

Let's imagine our daily work for 2 main scenarios. When you come to the office and open you computer.


#### General Work

* open you bug board, verify bugs on "WAIT TEST ON STG" and "WAIT TEST ON PRO" , and update bug status (move back to "OPEN" or "CLOSED"). Then give a bug status summary to PM or teams(if necessary).

* check the slack bug channel, see any updates on your bugs. reply if you're be mentioned.

* test features and report bug (which should meet the requirements mentioned on "BUG CONTENT" part.)

<br/>

#### Sprint/Release Work

* check your Milestone, see the bug status and the sprint/release due day, if the fix speed is too slow, you should push developers to fix them / or let PM know the risk.

* while do regression testing in each sprint/release, pay attention to the bugs which belong to this sprint/release.



<details>
<summary>Rules</summary>

```
lsjfl
```
