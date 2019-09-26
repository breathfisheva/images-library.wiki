## Using Issue To Track Bugs

#### we should follow these rules when create bug:

1.Title: <br/>
> the title should contains environment, features

2.Label:  <br/>
> add correct labels to issue for filter and category
  > * normal bug need add labels "Type:bug", "Priority:*" 
  > * enhancement bug need  add labels "Type:enhancement", "Priority:*" 
  > * for the bug which not fix this time, add label "Type:backlog"

3.Project:  <br/>
> add to specified Projects / specified column(eg.todo, in progress ...)

4.Milestone:  <br/>
> add to specified milestones [optional]

5.others:
  > *  one issue log only 1 bug
  > *  one issue only have 1 assignee at one time
    <br/> when qa find/reopen bug assign to dev
    <br/> when dev resolved bug , add comments and assign to qa
  > *  when close bug, should add comments before close it


#### sample:
<img src="https://user-images.githubusercontent.com/24584325/65679431-a716b200-e087-11e9-88c1-be2a2cdd7af0.png" width="500" align=center/>

<br/>
<br/>

## Using Project To Manage The Project
* PM 
> responsible for putting stories/bugs to "Backlog" <br/>
> "To Do" column。 help the issues on the "Blocked" column.
* Dev 
> dev take tasks from "Todo" 
> after finish add comments + move to "Ready for QA"  + change assignee to qa
* QA 
> take tasks from "Ready for QA" <br/>
> if fixed, add comments and close tasks <br/>
> if not fixed, add comments and move to "ToDo" column and change assignee to dev <br/>
> if blocked , add comments and move to "Blocked" column<br/>

> note: remember to add comments before you do any actions


<img src="https://user-images.githubusercontent.com/24584325/65679799-666b6880-e088-11e9-9b50-c342818295d3.png" width="1000" align=center/>

<br/>
<br/>

## Using github task list 
We should update the task list after each scrum meeting

To mark a task as complete, use [x]. <br/>
` - [x] Finish my changes ` <br/>
` - [ ] Push my commits to GitHub`  <br/>
` - [ ] Open a pull request`  <br/>

You can reorder task lists within a single comment by clicking to the left of a task's checkbox, dragging it to a new location, and dropping it. 

<img src="https://help.github.com/assets/images/help/writing/task-list-reordered.gif" width="600" align=center/>


## Keep all reference documents in one place