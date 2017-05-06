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

### app.delete(path, callback [, callback ...])
使用指定的回调函数将HTTP删除请求路由到指定的路径。更多信息，看[routing guide](http://www.expressjs.com.cn/guide/routing.html)。

你可以提供多个回调函数，这个行为就像中间件,除了这些回调函数可以调用next('route')绕过其余路线回调(s)。您可以使用该机制在路由上设置前置条件，然后在没有理由继续当前路由的情况下将控制权传递给后续路由。

   app.delete('/', function (req, res) {
     res.send('DELETE request to homepage');
   });

### app.disable(name)
将name的布尔值设为false,name是应用设置表之一。调用app.set('foo',false)和调用app.disable('foo')是一样的。
例如：

    app.disable('trust proxy');
    app.get('trust proxy');
    // => false

### app.disabled(name)
如果name的布尔值为false返回true，name是[app settings table](http://www.expressjs.com.cn/4x/api.html#app.settings.table)之一。

    app.disabled('trust proxy');
    // => true
    
    app.enable('trust proxy');
    app.disabled('trust proxy');
    // => false

### app.enable(name)
将name的布尔值设为true,name是应用设置表之一。调用app.set('foo',true)和调用app.enable('foo')是一样的。

    app.enable('trust proxy');
    app.get('trust proxy');
    // => true

### app.enabled(name)
如果name的布尔值为true返回true，name是[app settings table](http://www.expressjs.com.cn/4x/api.html#app.settings.table)之一。

    app.enabled('trust proxy');
    // => false
    
    app.enable('trust proxy');
    app.enabled('trust proxy');
    // => true

### app.engine(ext, callback)
通过后缀和回调函数注册模版引擎。

默认的，Express将通过文件扩展名require()引擎。例如，如果你尝试去渲染一个名为"foo.jade"文件，Express在内部调用，在随后的调用中缓存require()以提高性能。

    app.engine('jade', require('jade').__express);
对于不提供.__express的引擎，这个方法直接可以用。或者如果你想映射不同的扩展到模版引擎。
例如，对EJS模版引擎映射".html"文件：

    app.engine('html', require('ejs').renderFile);
在这种情况下，EJS提供了一个.renderFile()方法和Express表示:(path,options,callback)相同的签名，注意，它是ejs.__express的别名。所以，如果你使用".ejs"扩展名，你不需要做任何事。

有些模板引擎不遵循这个约定。consolidate.js库映射Node模板引擎来遵循这一约定，因此它们可以在Express中工作。

    var engines = require('consolidate');
    app.engine('haml', engines.haml);
    app.engine('html', engines.hogan);

### app.get(name)
返回应用设置的对应name的值，name是[app settings table](http://www.expressjs.com.cn/4x/api.html#app.settings.table)中的字符串之一，例如：

    app.get('title');
    // => undefined
    
    app.set('title', 'My Site');
    app.get('title');
    // => "My Site"

### app.get(path, callback [, callback ...])
使用指定的回调函数将HTTP GET请求路由到指定的路径。更多信息看[routing guide](http://www.expressjs.com.cn/guide/routing.html)。

你可以提供多个回调函数，这个行为就像中间件,除了这些回调函数可以调用next('route')绕过其余路线回调(s)。您可以使用该机制在路由上设置前置条件，然后在没有理由继续当前路由的情况下将控制权传递给后续路由。

    app.get('/', function (req, res) {
      res.send('GET request to homepage');
    });

### app.listen(port, [hostname], [backlog], [callback])
绑定和监听指定的host和port的连接。这个方法与Node`s的[http.Server.listen()](https://nodejs.org/api/http.html#http_server_listen_port_hostname_backlog_callback)相同。

    var express = require('express');
    var app = express();
    app.listen(3000);
通过express()方法返回app的实际上是一个JavaScript函数,设计用于将Node’s HTTP servers传递给处理请求的回调。这使它容易提供HTTP和HTTPS版本的应用程序具有相同的代码库,app不继承这些(它只是一个回调):

    var express = require('express');
    var https = require('https');
    var http = require('http');
    var app = express();
    
    http.createServer(app).listen(80);
    https.createServer(options, app).listen(443);
app.listen()方法是一个方便的方法如下(仅供HTTP):

    app.listen = function() {
      var server = http.createServer(this);
      return server.listen.apply(server, arguments);
    };

### app.METHOD(path, callback [, callback ...])
发起一个HTTP请求，METHOD是HTTP请求的方式，例如GET,PUT,POST等等,采用小写。如此，实际的方式是app.get(),app.post(),app.put()等等。请参阅下面的完整列表：
更多信息看[routing guide](http://www.expressjs.com.cn/guide/routing.html)。
Express支持以下路由方法，它们与的HTTP方法相对应的:

http方法|http方法|http方法
-|-|-
checkout|mkcol|purge
connect|move|put
copy|m-search|report
copy|m-search|report