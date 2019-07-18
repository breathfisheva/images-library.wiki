> ## WHY
<br/>

### benefits
* be clear the bugs status at a glance (open/resolved/closed)
* QA manage bugs easier 
* brings the whole team together by providing better communication through chat interfaces, allows end users to report bugs and make feature requests directly on their applications, and, above all else, makes it easy to prioritize bugs and assign issues.

<br/>

### 1.Make your bugs visible


### 2. Prioritize your bugs

<br/>

When Agile teams allow the backlog of reported bugs to grow organically, it can spiral out of control and become completely unmanageable. That’s why it’s paramount to prioritize bugs, and do it the right way.

<br/>
<br/>

> ## HOW

### Bug lifecycle 

The bug has different states in the Life Cycle. The Life cycle of the bug can be shown diagrammatically as follows:
  
    We have 3 environments (dev, staging and production), I will recommend to choose staging environment to be 
    feature test environment, because dev environment is not stable and have some features which will not release 
    now.

    but if we find bug on staging , Developers fix it, QA will verify on dev firstly then on staging environment. 
    because verify few bugs cost less than deploy multiple times. (if you verify bug on staging and 
    reopen it , then need deploy again for next round verify.)

<br/>

![bug process](https://github.com/breathfisheva/images-library/blob/master/bug%20lifecycle.png?raw=true)

<br/>

### Bug labels
> FOR BUG PRIORITY
<br/>
for each bug we should add "bug" and priority ("block", "high", "low") labels. 

### Github project 

> FOR BUG VISUALIZATION
<br/>

* for devs: know which bugs assign to them , let qa know which bug is fix
* for qas: view/update all bugs and their status  
* for pm/po/other: view all bugs' status , decide whether fix or deferrer

![bug board](https://github.com/breathfisheva/images-library/blob/master/Screenshot%202019-07-18%2011.39.38.png?raw=true)