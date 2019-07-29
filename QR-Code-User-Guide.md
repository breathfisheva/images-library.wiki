---
title: QR Codes
---
# QR Codes walk-through

The QR Codes section will let you create and manage QR Codes pointing to either Wechat Official Account or Wechat Mini Program

## QR code types

Two types of QR codes are supported:

- OA (Wechat Official Account), and
- MP (Wechat Mini Program).

### Official Account QR codes

**OA QR codes** are meant to be scanned by the end-users, enable them to Open the OA and allow them to follow it.

It can also;

- automatically tag the user,
- automatically apply a referrer (e.g. sales person) to the user's account, future purchases would then be assigned to them,
- Have a custom welcome message on follow
- Send a custom template message to any user that scans the QR code

### Mini Progrem QR codes

**MP QR codes** are meant to be scanned by the end-users, enable them to Open a Mini Program on a specific page.


## How to create an OA QR code

you can create an OA QR code with different triggered activities:
      
* with tags
* with automatic messages
* with OA template messages

You can create an OA QR Code with none activities or with all activities.

### Create a QR Code with none triggered activities

* go to create QR Code page
* input QR code name 
* select QR Code type (OA)
* click SAVE button

![](https://github.com/breathfisheva/images-library/blob/master/nontrigger.png?raw=true)

### Create a QR Code with tags

When user scan this QR Code will be automatically be assigned tags

* go to create QR Code page
* input QR code name 
* select QR Code type (OA)
* turn on the "Assign Tags" option under "Triggered Activities" component
* click the triangle to select the OMNI Tag(s)
* click SAVE button

![](https://github.com/breathfisheva/images-library/blob/master/Screen%20Shot%202019-07-28%20at%2010.08.16%20PM.png?raw=true)

### Create a QR Code with automatic messages

When user scan the QR Code will receive an automatic message, we also can set custom automatic message for user who already be tagged (that's means who have already scanned the QR code with same tags before.)

##### Create a QR Code with automatic message for all users

* go to create QR Code page
* input QR code name 
* select QR Code type (OA)
* turn on "Send Message" option
* click triangle to select Message Type 
> for now we support "Text Message" , "Video Clip", "Audio Clip", "Article", "Image" and "Music".
* input the message information
* click SAVE button

![](https://github.com/breathfisheva/images-library/blob/master/Screen%20Shot%202019-07-28%20at%2010.20.29%20PM.png?raw=true)

* when user scan this QR Code and follow this OA , will see a automatic message

<img src="https://github.com/breathfisheva/images-library/blob/master/webwxgetmsgimg1.jpeg?raw=true" width="500" hegiht="313" align=center />

#### Create a QR Code with custom automatic message for tagged users

For tagged users, after scan the QR Code only can receive custom automatic message, won't be tagged again or receive the OA Template message.

* go to create QR Code page
* input QR code name 
* select QR Code type (OA)
* turn on the "Assign Tags" option and select the tag(s)
* turn on "Send Message" option
* click triangle to select Message Type 
* input the message information
* turn on "Already Tagged Message" option 
* click triangle to select Message Type 
* input the custom message information for tagged users
* click SAVE button

![](https://github.com/breathfisheva/images-library/blob/master/Screen%20Shot%202019-07-28%20at%2010.26.09%20PM.png?raw=true)

* when user who is tagged scan this QR Code again , will see a custom automatic message

<img src="https://github.com/breathfisheva/images-library/blob/master/1254674224.jpg?raw=true?raw=true" width="500" hegiht="313" align=center />

### Create an OA QR with OA template messages

When user scan the QR code will receive the OA template messages automatically. The OA template can be configured in the WeChat admin console. 

We can send at most 5 OA template messages, and can set the delay time for each message.

* go to create QR Code page
* input QR code name 
* select QR Code type (OA)
* turn on the "Push OA template messages" option under "Triggered Activities" component
* click the add button to add OA template message
* choose the OA Template and input the information
* select Message Link Type
> for now, we support "URL", "NO LINK", "MP"
* set the delay time (seconds)
* can click Remove button to delete the template
* click SAVE button

![](https://github.com/breathfisheva/images-library/blob/master/Screen%20Shot%202019-07-28%20at%2010.37.14%20PM.png?raw=true)

* when user scan this QR Code and follow , will see an OA Template message automatically

<img src="https://github.com/breathfisheva/images-library/blob/master/1085190475.jpg?raw=true" width="500" hegiht="313" align=center />

## How to create a MP QR Code

When user scan a MP QR Code , they will be redirect to a Mini Program. 

* go to create QR Code page
* input QR code name 
* select QR Code type (MP)
* input the MP function page path
* click SAVE button

![](https://github.com/breathfisheva/images-library/blob/master/Screen%20Shot%202019-07-28%20at%2010.40.23%20PM.png?raw=true)

## How to manage all QR Codes

Click Menu Social->QR, then will redirect to QR Code list page, in this page you can see and manage all QR Codes.

* filter QR Code (Name filter / Type filter)
* go to Create QR Code page
* go to QR Code detail page

![](https://github.com/breathfisheva/images-library/blob/master/Screen%20Shot%202019-07-28%20at%2010.48.38%20PM.png?raw=true)

## How to see QR Code detail page

On the QR Code list page, click one QR Code , then will redirect this QR Code detail page. In this page you can do:
* see the QR Code detail information
* clone this QR Code
* edit this QR Code
* delete this QR Code
![](https://github.com/breathfisheva/images-library/blob/master/Screen%20Shot%202019-07-28%20at%2010.54.26%20PM.png?raw=true)


