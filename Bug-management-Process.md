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
  
    We have 3 environments (dev, staging and production), I will recommend to choose staging environment to be 
    feature test environment, because dev environment is not stable and have some features which will not release 
    now.

    but if we find bug on staging , Developers fix it, QA will verify on dev firstly then on staging environment. 
    because verify few bugs cost less than deploy multiple times. (if you verify bug on staging and 
    reopen it , then need deploy again for next round verify.)

<br/>

![bug process](https://github.com/breathfisheva/images-library/blob/master/bug%20lifecycle.png?raw=true)

<br/>

#### Bug labels
> FOR BUG PRIORITY
<br/>
for each bug we should add "bug" and priority ("block", "high", "low") labels. 

#### Github project 

> FOR BUG VISUALIZATION
<br/>

* for devs: know which bugs assign to them , let qa know which bug is fix
* for qas: view/update all bugs and their status  
* for pm/po/other: view all bugs' status , decide whether fix or deferrer

![bug board](https://github.com/breathfisheva/images-library/blob/master/Screenshot%202019-07-18%2011.39.38.png?raw=true)