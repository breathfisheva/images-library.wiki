
## LIFE DEFECTS 1

#### 1.Description:
Frontend issue ,  frontend should not send “missingTags”  to backend when edit keywords. 

#### 2.Why not find this life defects on smoke testing:
Missing testing this scenario

## LIFE DEFECTS 2

#### 1.Description
cannot send OA artcles

#### 2.Root Cause
sending more than 140000+ users(as many as got from omni-tag) to scrm each time, with a pagination parameter to have scrm return 5000, which is meaningless.
That’s not how it works, we can’t afford to receive and process that much data for any endpoint, even wechat.

#### 3.Suggestions
- the performance issue is likely on Database and 



