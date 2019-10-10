### Steps to go through:

- [1. Step 1 Configuration](#step-1---configure-ssh-config-file)  

- [2. Step 2 Install And Configure Postgresql](#Step-2---Intall-And-Configure-Postgresql)

- [3. Step 3 Connect To Postgresql](#Step-3---Connect-To-Postgresql)

- [4. Step 4 Query](#Step-4---Query)

---
### Step 1 - Configure ssh config File
open the .ssh/config file , and add the following text:
```
  Host omnisaas-admin
  Hostname 139.224.110.46 
  User wcladmin
  Port 40022
```
<br/>

### Step 2 - Intall And Configure Postgresql
1. install the GUI for postgresql from https://www.postgresql.org/
2. configure the postgresql after installing successfully
```
172.16.1.227. (change to 172.16.5.249)
db: dmp, user: dmp, pass: xEEk03WSEMPHXlOj, port: 5435
```
- <img src="https://user-images.githubusercontent.com/24584325/66535574-9a489280-eb4c-11e9-9264-e7a706c31ee2.png" width="400">
- <img src="https://user-images.githubusercontent.com/24584325/66535792-5b670c80-eb4d-11e9-83b2-bbce747f3d26.png"
width="400">
- <img src="https://user-images.githubusercontent.com/24584325/66535800-63bf4780-eb4d-11e9-9bbc-04d7a27241d6.png" width="400">
- <img src="https://user-images.githubusercontent.com/24584325/66535803-691c9200-eb4d-11e9-8b0f-fc7f5c619370.png" width="400">

<br/>

### Step 3 - Connect To Postgresql
1. open the terminal, and type 
```
ssh -L 5435:172.16.1.227:5435 omnisaas-admin
```
2. open the website 
```
http://127.0.0.1:65120/browser/# 
```
3. set the password

<br/>

### Step 4 - Query
click tools->query tool 

<img src="https://user-images.githubusercontent.com/24584325/66536057-4a6acb00-eb4e-11e9-970e-53c2e0ffe679.png" width="1000">
