https://www.jianshu.com/p/2accc2840a1b
https://blog.csdn.net/ruoyunliufeng/article/details/81452629

## 背景

最早的网络只有前端后端，后端生成数据以“模版”的形式绑定到前端的html里进行渲染。

可是javascript只能访问同一个域的服务器，比如我们把站点部署在www.a.com下，那javascript只能访问这个域，如果有其他非a域的内容就访问不到了，于是催生了soap。

javascript访问自己域的后台，通过soap来访问webservice来获取其他非a域的内容。 

可是一方面javascript不能直接访问soap服务器，另一方面不同语言的网站后台，访问SOAP服务都需要有首先生成自己特定语言的“代理类”，这相当的繁琐与不好理解。于是催生了 rest。

网站的后台只负责网站本身的HTML页面、CSS、JavaScript文件等静态页面。而业务逻辑，交给webservice来提供就好了，javascript通过rest api 访问webservice。

## 作用

无论是rpc还是rest或者graphql，最核心的作用都是和webservice交互，获取或者更改某些数据/资源。

soap是rpc的一种，Remote Procedure Call）—远程过程调用，通过网络从webservice上请求服务。 

那soap是怎样获取/更改数据的呢？
