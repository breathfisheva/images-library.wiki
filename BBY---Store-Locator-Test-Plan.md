## 1 TEST SCOPE

##### 1.1 FEATURES SCOPE
- Store Locator

##### 1.2 COMPATIBILITY TEST SCOPE
- Wechat version (WechatLib version)
- System version ( Andaroid & iOS)
- Device manufacture 
> for unsupport wechat version or device show not support information

##### 1.3 TEST ENVIRONMENT
- wechat 体验版

<br/>
<br/>

## 2 PROJECT TEAM
PM : funzhuang
<br/>
BACKEND : Ray
<br/>
FRONTEND : Elethom , johnny
<br/>
DEVOPS: Sunsong
<br/>
QA: Lucy 


<br/>
<br/>

## 3 TEST PREPARATION
3.1 permission for wechat 体验者权限&开发者权限
3.2 wechat miniprogram AppId 
3.3 make sure miniprogram test entrance&version

<br/>
<br/>

## 4 TEST NOTES

2.缓存问题：
> 用户本地缓存不能超过10MB
> 使用小程序常碰到缓存问题，例如切换环境（线上线下互切）、cookie、发版、登陆等，简单粗暴的方法就是将小程序删掉重新进入即可。
> 页面切换时，可能会将上一个页面的数据带到下一个页面展示，例如【主程序-红包需求】点击“未使用”先显示正确文案—》点击“已使用”或“已过期”—》点击“未使用”，文案却展示“已使用”和“未使用”的文案。此时可以给开发人员提bug，通过代码解决页面缓存问题
> 对于账号切换、版本发布等带来的缓存，目前解决方法是简单粗暴的将小程序删掉，重新进入生效。

3. 小程序代码包不能超过3M，所以部分图片资源需上传CDN。

4. 授权
> 目前已实现静默授权，即用户首次访问小程序，主动获取微信授权，通过获取openid，生成转转uid，并存储昵称、头像等信息。后续用户若杀掉小程序重新进入，无需重新授权。

5. 分享

6. 层级页面跳转
> 小程序原生页面存在10层限制问题，即超过10层时便无法打开新页面，而业务流程或者访问形成闭环时，很容易陷入10层问题。

<br/>
<br/>

## REFRENCE

##### 1 ISSUES
> https://github.com/Wiredcraft/burberry/issues?q=is%3Aissue+is%3Aopen+label%3A%22Feature%3A+Store+Locator%22
##### 2 DESIGN
> https://app.zeplin.io/project/5b1e6a745e9932005f9ac551/dashboard
##### 3 BUG BOARD
> 
##### 4 TEST CASES
> https://docs.google.com/spreadsheets/d/12--Ies8f0gFb04bSmiU8Jwonz6vPZOUd1hOzYJ8s6OM/edit#gid=905437654  B Series sheet 
##### 5 BUILD & DEPLOY
> build image on http://10.10.1.12:8888  admin/`Kz3BAXI1Sro6` <br/>
> build on https://pipelines-burberry.wiredcraft.cn/ `admin/loo5Lohc` <br/>
> deploy on https://pipelines-burberry.wiredcraft.cn
##### 6 PROJECT CODE
> 
##### 7 TRANSLATION FILE
> https://github.com/breathfisheva/images-library/blob/master/CHS%20Countries%20Data.rtf
##### 8 API SPEC
> https://github.com/Wiredcraft/burberry-store-locator-api/blob/master/docs/swagger.yml

<br/>
<br/>

## ISSSUE
1. 对应的时间是否使用对应地区的timezone
2. 距离一样的情况下排序 
3. default city （给地址授权和没给地址授权的情况）
4. 网络问题的消息处理机制
5. 缓存的处理机制
6. 


