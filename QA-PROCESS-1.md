> ## WHY

<br/>

For a better bug management, improve work efficiency on an Agile team. We should meet these 2 requirements:

#### Make your bugs visible
When we have many projects , and different project have many bugs, some bug are in progress , some bugs are in close and some bugs are deferrer. So we need a way to make our bugs visible, make sure we are all clear about bug status at a glance.


#### Prioritize your bugs

When Agile teams allow the backlog of reported bugs to grow organically, it can spiral out of control and become completely unmanageable. That’s why it’s paramount to prioritize bugs, and do it the right way.

<br/>
<br/>

> ## HOW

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

#### Bug Properties
> FOR BUG PRIORITY
<br/>

* use labels to add feature component , priority ("block", "high", "medium" and "low") and type(bug).
* use projects to link bug to specified project board, then we can use the project board to track bugs.
* we can add environment info to bug title (like [stg] [pro] ...), then we can know which environment has this bug at the first glance.
* we should assign bug to developers and also assign to PM (because PM need track all issues about project he/she owned). 
* for the description, at least should have clear reproduce steps. sometimes need add test account and test os/device/browser info. if you can add some curl, brief analysis , that will be good.

![](https://github.com/breathfisheva/images-library/blob/master/bug%20properties2.png?raw=true)

#### Github project 

> FOR BUG VISUALIZATION
<br/>

* for devs: know which bugs assign to them , let qa know which bug is fix
* for qas: view/update all bugs and their status  
* for pm/po/other: view all bugs' status , decide whether fix or deferrer

![](https://github.com/breathfisheva/images-library/blob/master/bug%20board%20process2.png?raw=true)

<br/>
<br/>

#### SLACK + EMAIL + GITHUB

> FOR TRACK BUGS UPDATES
<br/>

sometimes the people will add comment under the bugs you created, and mention @you for confirming some information about this bug. In order to not miss this kind information, we can use slack + email app to get the notifications. 

* create an email to receive the mention information on github
* install email app on slack, and connect to your email address

this is an example:

![](https://github.com/breathfisheva/images-library/blob/master/slack%20mention%20reminder2.png?raw=true) 

#### Milestone

> FOR RELEASE PROGRESS
<br/>

for a sprint , we will have many bugs, we need a way to let us know each sprint's bug list, and the bug fix status. Github's Milestone is a good choice.

![](https://github.com/breathfisheva/images-library/blob/master/milestone2.png?raw=true)
