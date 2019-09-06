
## LIFE DEFECTS 1

#### 1.Description:
Frontend issue ,  frontend should not send “missingTags”  to backend when edit keywords. 

#### 2.Why not find this life defects on smoke testing:
Missing testing this scenario

#### 3.Suggestions
- define the smoke test cases
- recording all life defects

<br/>
<br/>

## LIFE DEFECTS 2

#### 1.Description
cannot send OA artcles

#### 2.Root Cause
sending more than 140000+ users(as many as got from omni-tag) to scrm each time, with a pagination parameter to have scrm return 5000, which is meaningless.
That’s not how it works, we can’t afford to receive and process that much data for any endpoint, even wechat.

![](https://github.com/breathfisheva/images-library/blob/master/Screenshot%202019-09-06%2018.12.39.png)

- 1&2 : notification get all userids from tags component (20w)
- 3   : send all userids to scrm (20w)
- 4   : scrm query 20w data from couchbase, the couchbase cannot handle so many data, so have timeout error.

#### 4.Fixed

phase1: 
> for step '3' only send 5000 userids to scrm each time, then step '4' will only query 5000 userids from couchbase, when get responses (6) then send next 5000 userids to scrm.

phase2:
> user jobqueue to control all tasks
> one task is from '1'-> '2' -> '3' -> '4' -> '5' -> '6' -> '7' -> '8' with 5000 data amount.

#### 5.Suggestions
- priority the performance test cases related to DB(couchbase)/wechat.
- go through all wechat limitations (like only can send 10000 notifications per time), and do stress testing to find a suitable limitation data , documented it.
- go through all apis which will need handle big data, define its limitation, and do stress testing to find a suitable limitation data , documented it.

<br/>
<br/>


## Whole developer flow Suggestions

- have a release notes for each release

#### for external:
   - new features
   - known issues
   - fix bugs list

#### for internal:
   - each component version
   - mistakes make during this release



