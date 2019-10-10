## Omni Test Account
URL|Account
---|:--:
https://admin-dev-omni.wiredcraft.cn|dev-admin / dev-admin
https://admin-demo-omni.wiredcraft.cn|demo-admin / demo-admin
https://admin-omni.wiredcraft.cn|lucy@wiredcraft.com / b95LHkcC

## Goat Test Accounts
URL|Account
---|:--:
https://admin-dev.goatchina.cn/login|dev-admin / dev-admin
https://admin-staging.goatchina.cn/|staging-admin/staging-admin
https://admin.goatchina.cn/login|wcl-qa/cfZDkZ3l7c

## MP Path
```
pages/index/index
pages/landing/index
```

## APPID
```
wx9623d5f302269aaf
wx8be7d5e8133008b8
Pro: wx87d538a6a3335d7e
```

## Other info
#### 1.  One OA only can send same account 4 OA message per month.
#### 2. logic for “Already Tagged Message”
```
- first time scan:
   - sCRM applies tags to user
   - user receives initial reply
   - user receives template msgs

- second time scan (and third time, fourth time, fifth time, etc.):
   - user is already tagged, so no new tags are applied
   - user receives Already Tagged Message
   - user does not receive template msgs
```
```