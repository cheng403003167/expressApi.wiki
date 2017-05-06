app通常是指整个express应用，导入express模块后通过高阶的express()创建它。<br/>

    var express = require('express');
    var app = express();
    app.get('/', function(req, res){
      res.send('hello world');
    });
    app.listen(3000);

app对象有如下方法：
* HTTP路由请求；看例子，app.METHOD 和 app.param
* 配置中间件；看app.route
* 渲染HTML视图；看app.render
* 注册模版引擎；看app.engine

## 特性
### app.locals
app.locals对象是一个JavaScript对象，它是application里的局部变量。

    app.locals.title
    // => 'My App'
    
    app.locals.email
    // => 'me@myapp.com'
一旦设置，app.locals的值是贯穿应用的整个生命。相比之下，res.locals的特性的有效性只在请求的瞬间。

在应用的模版被渲染时能访问局部变量。这对于为模板提供辅助函数，以及应用程序级数据非常有用。但是，请注意，您不能访问中间件中的局部变量。

    app.locals.title = 'My App';
    app.locals.strftime = require('strftime');
    app.locals.email = 'me@myapp.com';

### app.mountpath
app.mountpath属性是路径模式（S）的子应用程序备忘录。<br/>
_一个express应用的例子是一个被用来操作请求的路由。_

    var express = require('express');
    
    var app = express(); // the main app
    var admin = express(); // the sub app
    
    admin.get('/', function (req, res) {
      console.log(admin.mountpath); // /admin
      res.send('Admin Homepage');
    })
    
    app.use('/admin', admin); // mount the sub app
它和req对象的baseUrl属性相似，除了req.baseUrl返回匹配的URL路径，而不是匹配的模式（s）。

如果子应用程序安装在多个路径模式上，app.mountpath返回一个匹配的模式的列表，如下所示。

    var admin = express();
    
    admin.get('/', function (req, res) {
      console.log(admin.mountpath); // [ '/adm*n', '/manager' ]
      res.send('Admin Homepage');
    })
    
    var secret = express();
    secret.get('/', function (req, res) {
      console.log(secret.mountpath); // /secr*t
      res.send('Admin Secret');
    });
    
    admin.use('/secr*t', secret); // load the 'secret' router on '/secr*t', on the 'admin' sub app
    app.use(['/adm*n', '/manager'], admin); // load the 'admin' router on '/adm*n' and '/manager', on the parent app

## 事件
### app.on('mount', callback(parent))
mount事件定义在子应用是，当父应用触发子应用时触发事件。callback函数里的参数是父应用对象。

    var admin = express();
    
    admin.on('mount', function (parent) {
      console.log('Admin Mounted');
      console.log(parent); // refers to the parent app
    });
    
    admin.get('/', function (req, res) {
      res.send('Admin Homepage');
    });
    
    app.use('/admin', admin);

## 请求方式
### app.all(path, callback [, callback ...])
这个请求方式像一个标准的app.METHOD()方式，除了它匹配所有的HTTP verbs。

它对于映射特定路径前缀或任意匹配的“全局”逻辑非常有用。例如，如果将以下内容放在所有其他路由定义的顶部，则需要从该点开始的所有路由都需要身份验证，并自动加载用户。记住,这些回调函数不需要作为端点:loadUser可以执行一个任务,然后调用next()继续匹配后续路线。

    app.all('*', requireAuthentication, loadUser);
或与上相同的：

    app.all('*', requireAuthentication)
    app.all('*', loadUser);
另一个例子是那些列入“白名单”的“全局”功能。这个例子很象前一个，但它仅仅匹配以"/api"开头的路径：

    app.all('/api/*', requireAuthentication);