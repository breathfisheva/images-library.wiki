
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


#### 3.Suggestions
- priority the performance test cases related to DB(couchbase).
- go through all wechat limitations (like only can send 10000 notifications per time), and documented it.
- go through all apis which will need handle big data, define its limitation, and documented it.


