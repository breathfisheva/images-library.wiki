## ISSUES
![](https://github.com/breathfisheva/images-library/blob/master/Screenshot%202019-09-06%2018.12.39.png)

- 1&2 : notification get all userids at one time from tags component (20w)
- 3   : send all userids to scrm at one time (20w)
- 4   : scrm query 20w data from couchbase, the couchbase cannot handle so many data, so have timeout error.
- 7   : send all 20w data to wechat-connector
- 8   : wechat-connector send 20w data to wechat, but wechat have 1000 limitation, will have error.

so for notification component should reduct the send data amount, every time send smaller ammount. (like 5000 for step 3, 4, 5, 6 and 1000 for 7, 8.)

<br/>
<br/>

## STRESS TEST & RESULTS
### Tests
```
1.it'd be perfect if we can see the perf test of queryView vs queryView + getMulti, with key factors:
Number of documents
Size of each documents
Frequency of request
This would help us understand when to use which way to handle query.

2.we need to evaluate how many concurrency we can afford, ideally it’s be good to use same strategy as template msg

```
- concurrency: `2`, `4` then `8`
- fetch size: `1000`, `5000` and `10000`
- several backend APIs implementation:
  - full view (key+value)
  - light view + getMulti
  - getMulti + getMulti with new reverse lookup record (to be created)

<br/>

### Results

Test | 2 1000 | 2 5000 | 2 10000 | 4 1000 | 4 5000 | 4 10000 | 8 1000 | 8 5000 | 8 10000 
----|----|----|----|----|----|----|----|----|----
full view | 3.9s 0.4rps | | | 6.9s 0.6rps | | | | | 
full view (stale) | 3.8s 0.4rps | | | 6.7s 0.6rps | | | | | 
light view + getMulti | 3.6s 0.5rps | 16s 0rps | | 6.2s 0.7rps | 31s 0rps | | | 65sec 0rps massive fail | 
full getMulti | 310ms 6rps | 1.5s 1.3rps |3.6s 0.6rps | 590ms 7rps | 3s 1.1rps| 6.3s 0.6rps | 1.2s 7.3rps | 6.1s 1.3rps | 12s 0.6rps 8% fail 

The results speak for themselves. **Full `getMulti` is faster by an order of magnitude. Other approaches are not suitable in any respect to sustain large scale.**

<br/>

### Suggestions

On the matter of the size of the split ... The smaller DB burst the better. Large sets are pointless as the job will primarily be used in sending notification, better query the DB often for small data set, than "hammer" the db with multi 10sec queries every ~20min.

It's also better in terms of flow control as we can stop a job much faster (on completion of the current pool of 1000)

My suggestion is:
- 4 concurrent workers
- batch of 1000 users
- push to Wechat as "fast" as possible probably ~40/50 per sec? TBC
- 4000 notifications in 100sec (40k/20min) - speed of push to wechat should become the limiting factor.
- DB consumption is low: ~4 DB use of 600ms  every 2min. 

<br/>
<br/>

## OPTIMIZE SOLUTION 
### 1 frontend
- return the success response to frontend first, leave the backend to deal with computation, should be more friendly for UI

- for the sending, it will take time for the response if we have huge amount of users, we should have enough timeout in frontend as well
> OMNI_SCRM_TIMEOUT=30000 OMNI_SCRM_FETCH_LIMIT=1000

### 2 backend
- Phase 1
> previous we are using the wrong pagination which will cause a heavy CPU usage in SCRM , eg 14w users query into couchbase， split the data in notification side first, only send 1000 users for example to scrm, this is the main change. and will improve the CPU usage in scrm，

- Phase 2
> I thought we were have a jobqueue w/ pull all tags, split in jobs by size, then each job individually pull scrm and push to wx-connector. instead - we pull all tags, split in size, pull scrm/size, merge all, then push to wx-connector

<img width="1381" alt="屏幕快照 2019-09-06 下午12 39 01" src="https://user-images.githubusercontent.com/5305874/64401409-55d85b80-d0a3-11e9-8921-532e1f6e3d76.png">

```yml
title Sending OA articles

Client->Notification: sending
Notification->Cache: Fetch users amount
Cache-->Notification: Undefined
Notification->Tag: Fetch users amount
Tag-->Notification: user amount
Notification-->Client: Done, status = processing
Notification->JobQueue: each job has its offset + limit
JobQueue-->Notification: Finish adding
JobQueue->Tag: fetch userIds
Tag-->JobQueue: userIds
JobQueue->SCRM: fetch userInfos
SCRM-->JobQueue: users
JobQueue->WX-Connector: sending oa articles
WX-Connector-->JobQueue: sent
JobQueue->Notification: Update status
Notification-->JobQueue: Updated
JobQueue->JobQueue: clean and close a job
```

## HOW TO AVOID

- priority the performance test cases related to DB(couchbase)/wechat.
- go through all wechat limitations (like only can send 10000 notifications per time), documented it.
- go through all apis which will need handle big data, define its limitation, and do stress testing to find a suitable limitation data , documented it.