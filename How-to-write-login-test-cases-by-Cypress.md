#### 1.在cypress/integration下创建一个新的文件
```
touch {your_project}/cypress/integration/sample_spec.js
```

#### 2.打开Cypress
```
node_modules/.bin/cypress open
```

#### 3.edit the sample_spec.js file
```
I use Visual Studio Code
```

#### 4. UI登录

**4.1 简单版登录**
```
describe('Login OMNI demo', function(){
it('login using UI', function(){
    cy.visit('https://admin-demo-omni.wiredcraft.cn/login')
    cy.get('[id=“username"]').type('demo-admin')
    cy.get('[id="password"]').type('demo-admin')
    cy.get('[type="submit"]').click()

    cy.url().should('include', '/users')
})
})
```

**4.2 把用户名明明还有域名放在cypress.json文件里**
- 在cypress.json文件里加入如下代码：
```
{
    "baseUrl": "https://admin-demo-omni.wiredcraft.cn",
    "env": {
        "username": "demo-admin",
        "password": "demo-admin"
    }
}
```
- 在测试文件sample_spec.js里加入如下代码：
```
describe(‘Login OMNI demo', function(){
    it(‘login using UI ', function(){
        //open login page
        cy.visit('/login')
        cy.location('pathname').should('equal', '/login’)
        //enter valide username password from cypress.json
        cy.get('[id="username"').type(Cypress.env('username'))
        cy.get('[id="password"]').type(Cypress.env('password'))
        cy.get('[type="submit"]').click()
        
        //confirm we login successfully
        cy.location('pathname').should('equal', '/users')
        cy.contains('USER')
        .should('be.visible')
})
})
```

**4.3不通过UI通过发送请求实现登录功能**

- 对于post数据是json格式的请求：
```
describe('My first test case for cypress',function(){
    it('login as admin without UI:',function(){
     
        const accountTypes = { // 设置账号类型
            admin:{
                "email": "hongliu_goodluck@sina.com",
                "password": "907702abc",
                "username": "hongliu_goodluck@sina.com"
            }
        }

        cy.request({
            url:'https://www.figma.com/api/session/login',
            method:'POST',
            form:true,
            body:accountTypes['admin'] // 使用 admin 账号登录（跳过 UI 的登录）
        })

        cy.visit('https://www.figma.com/files')
        cy.url().should('include','/files') //验证目标url 是否正确
        cy.contains('Recent')
        .should('have.text','Lucy liu') // 验证是否包含标题 个人信息，
    })
})
```
- post数据是x-www-form-urlencoded的请求：
```
注意：如何还用json的数据表示，即使headers加了正确的content-type也是申请不成功，返回4xx的错误。
describe('My first test case for cypress',function(){
    it('login as admin without UI:',function(){
        cy.request({
            url:'https://admin-demo-omni.wiredcraft.cn/auth/realms/omni/protocol/openid-connect/token',
            headers:{
                'Content-Type' : 'application/x-www-form-urlencoded'
            },
            method:'POST',
            form:true,
            body:'username=demo-admin&password=demo-admin&grant_type=password&client_id=omni-admin-client'
        })
    })
})
```

#### 5.HTTP authentication的网站

**5.1 通过chrome的develop tools获取所有的 authentication 有关的信息 （存在LocalStorage）**

**5.2 在support/commands.js里修改代码 （公用方法）**
```
Cypress.Commands.add("login", (email, password) => { 
    cy.request({
        method:'POST',
        url:'https://admin-demo-omni.wiredcraft.cn/auth/realms/omni/protocol/openid-connect/token',
        headers:{
            'Content-Type' : 'application/x-www-form-urlencoded'
        },
        form:true,
        body:'username=demo-admin&password=demo-admin&grant_type=password&client_id=omni-admin-client'
    })
    .then((resp) => {
        window.localStorage.setItem('refresh_token', resp.body.access_token)
        window.localStorage.setItem('token', resp.body.access_token)
        window.localStorage.setItem('roles', '["media","pcm","contacts","tag","qr","oms","cms","notifications","form","admin","scrm","dmp","events"]')
    })
})
```

**5.3 在integration/qr_spec.js里修改代码（测试用例）**
```
describe('/qrcodes', function(){
    beforeEach( () => {
        cy.login()
        cy.visit('https://admin-demo-omni.wiredcraft.cn/qrcodes')
    })
    it('qr codes list page', () => {
        cy.contains('QR Codes')
    })
    // console.log(window.localStorage.getItem('refresh_token')) //可以打印除localstorage的内容看下是否是正确的
})
```