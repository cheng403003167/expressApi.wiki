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
delete|notify|search
get|options|subscribe
head|patch|trace
lock|post|unlock
merge|propfind|unsubscribe
mkactivity|proppatch| 

_要路由那些转换为无效JavaScript变量名的方法，请使用括号表示法。例如：app['m-search']('/', function .... _

你可以提供多个回调函数，这个行为就像中间件,除了这些回调函数可以调用next('route')绕过其余路线回调(s)。您可以使用该机制在路由上设置前置条件，然后在没有理由继续当前路由的情况下将控制权传递给后续路由。

_API文档只写出了最常用的方法app.get(),app.post(),app.put()和app.delete()。然而，另一些方法的使用方式和它们完全一样_

app.all()不是来自任何HTTP方法，它是一个特殊。它在所有请求方法的路径上装载中间件。

在下面的例子中,当请求"secret"时处理程序被执行，无论它是使用GET,POST,PUT,DELETE或任何HTTP请求方式。

    app.all('/secret', function (req, res, next) {
      console.log('Accessing the secret section ...')
      next() // pass control to the next handler
    })

### app.param([name], callback)
为路由参数添加回调触发器，其中name是参数的名称或它们的数组，而callback是回调函数。回调函数的参数是请求对象、响应对象、下一个中间件，以及参数的值。
如果name是一个数组，那么这个回调触发器将在声明的每个参数中注册，以声明它们的顺序。此外，对于每个声明的参数，除了最后一个参数之外，回调中的next调用将调用下一个声明参数的回调。对于最后一个参数，对next的调用将调用当前正在处理的路由的下一个中间件，就像name只是一个字符串一样。
例如，当:user出现在路由路径时，您可能会映射用户加载逻辑，以自动提供req.user到路由，或者在参数输入上执行验证。

    app.param('user', function(req, res, next, id) {
    
      // try to get the user details from the User model and attach it to the request object
      User.find(id, function(err, user) {
        if (err) {
          next(err);
        } else if (user) {
          req.user = user;
          next();
        } else {
          next(new Error('failed to load user'));
        }
      });
    });
Param回调函数在定义它们的路由器上是本地的。它们不是由安装的应用程序或路由器继承的。因此，在应用程序中定义的param回调只能通过在应用程序路径上定义的路由参数来触发。
所有的param回调将在其它任何路由的处理程序之前调用，但它们在一个请求响应周期里只调用一次，即使parameter的多个路由里被匹配，看如下例子。

    app.param('id', function (req, res, next, id) {
      console.log('CALLED ONLY ONCE');
      next();
    })
    
    app.get('/user/:id', function (req, res, next) {
      console.log('although this matches');
      next();
    });
    
    app.get('/user/:id', function (req, res) {
      console.log('and this matches too');
      res.end();
    });

On GET /user/42, the following is printed:

    CALLED ONLY ONCE
    although this matches
    and this matches too

    app.param(['id', 'page'], function (req, res, next, value) {
      console.log('CALLED ONLY ONCE with', value);
      next();
    })
    
    app.get('/user/:id/:page', function (req, res, next) {
      console.log('although this matches');
      next();
    });
    
    app.get('/user/:id/:page', function (req, res) {
      console.log('and this matches too');
      res.end();
    });

On GET /user/42/3, the following is printed:

    CALLED ONLY ONCE with 42
    CALLED ONLY ONCE with 3
    although this matches
    and this matches too

_有一部分描述app.param(callback)的内容，但在4.11.0弃用。可以在[此处看](http://www.expressjs.com.cn/4x/api.html#app.param)_

### app.path()
返回应用程序的规范路径,一个字符串。

    var app = express()
      , blog = express()
      , blogAdmin = express();
    
    app.use('/blog', blog);
    blog.use('/admin', blogAdmin);
    
    console.log(app.path()); // ''
    console.log(blog.path()); // '/blog'
    console.log(blogAdmin.path()); // '/blog/admin'
在复杂的安装应用程序中，这种方法的行为会变得非常复杂。在应用中获取规范化路径更好的方式是使用req.baseUrl。

### app.post(path, callback [, callback ...])
使用指定的回调函数将HTTP POST请求路由到指定的路径。更多信息看[routing guide](http://www.expressjs.com.cn/guide/routing.html)。

你可以提供多个回调函数，这个行为就像中间件,除了这些回调函数可以调用next('route')绕过其余路线回调(s)。您可以使用该机制在路由上设置前置条件，然后在没有理由继续当前路由的情况下将控制权传递给后续路由。

    app.post('/', function (req, res) {
      res.send('POST request to homepage');
    });

### app.put(path, callback [, callback ...])
使用指定的回调函数将HTTP POST请求路由到指定的路径。更多信息看[routing guide](http://www.expressjs.com.cn/guide/routing.html)。

你可以提供多个回调函数，这个行为就像中间件,除了这些回调函数可以调用next('route')绕过其余路线回调(s)。您可以使用该机制在路由上设置前置条件，然后在没有理由继续当前路由的情况下将控制权传递给后续路由。

    app.put('/', function (req, res) {
      res.send('PUT request to homepage');
    });

### app.render(view, [locals], callback)
通过回调函数返回一个渲染的HTML视图。它接受一个可选参数，该参数是一个包含该视图的局部变量的对象。这就像res.render(),除了它不能向客户发送呈现视图。
_app.render()作为一个生成渲染的视图字符串的函数。在res.render()内部使用app.render()去渲染视图_

_启用视图缓存将使局部变量缓存被启用。设置为true，如果你想要缓存视图在开发期间；视图缓存在生产环境下是默认启用的。_

    app.render('email', function(err, html){
      // ...
    });
    
    app.render('email', { name: 'Tobi' }, function(err, html){
      // ...
    });

### app.route(path)
返回单个路由的实例，然后，您可以使用可选的中间件来处理HTTP verbs。使用app.route()来避免重复路线名称(因此拼写错误)。

    var app = express();
    
    app.route('/events')
    .all(function(req, res, next) {
      // runs for all HTTP verbs first
      // think of it as route specific middleware!
    })
    .get(function(req, res, next) {
      res.json(...);
    })
    .post(function(req, res, next) {
      // maybe add a new event...
    })

### app.set(name, value)
给name分配value，name是[app settings table](http://www.expressjs.com.cn/4x/api.html#app.settings.table)的属性之一。
调用app.set('foo',true)和调用spp.enable('foo')是相同的。同样的，调用app.set('foo',false)和调用app.disable('foo')是一样的。

检索设置的值与app.get()。

    app.set('title', 'My Site');
    app.get('title'); // "My Site"

#### Application Settings
如果name是application settings的其中之一，它影响了应用的行为。下表列出了application settings。

Property|Type|Value|Default
-|-|-|-
case sensitive routing（路由大小写敏感）|Boolean|支持区分大小写|禁用，"/Foo"和"/foo"是相同的
env|String|环境模式|process.env.NODE_ENV (NODE_ENV environment variable) or “development”.
etag|Varied|设置ETag响应头，对于它可能的值，看etag [option table](http://www.expressjs.com.cn/4x/api.html#etag.options.table)<br/> [More about the HTTP ETag header.](https://en.wikipedia.org/wiki/HTTP_ETag)|  
jsonp callback name|String|指定默认的JSONP回调名称。|?callback=
json replacer|String|JSON替代回调。|null
json spaces|Number|设置后，发送格式化后的JSON字符串和指定数量的空间|禁用
query parser|String|查询解析器使用"simple"或"extended"。simple查询解析器是基于Node原生的查询解析器，querystring。extended查询解析器是基于[qs](https://www.npmjs.org/package/qs)。|"extended"
strict routing|Boolean|启用严格路由|禁用，"/foo"和"/foo/"是一样的。
subdomain offset|Number|主机上的点分隔的部分，以删除访问子域。|2
trust proxy（信任代理）|Varied|表示后面的程序是一个前置代理,使用X-Forwarded - *头确定连接和客户机的IP地址。注意:X-Forwarded - *头很容易欺骗和检测到的IP地址是不可靠的。<br/>默认情况下，信任代理是禁用的。当启用时，Express尝试通过前端代理或一系列代理来确定客户端的IP地址。req.ips属性包括了客户端连接的IP地址的数组。启用它，信任代理的值查表[trust proxy options table](http://www.expressjs.com.cn/4x/api.html#trust.proxy.options.table)<br/>trust proxy的设置要proxy-addr包。更多信息看文档。|禁用
views|String or Array|应用程序视图的目录或目录数组。如果一个数组，视图会按照数组中出现的顺序查找。|process.cwd() + '/views'
view cache|Boolean|支持视图模板编译缓存。|生产环境下为true
view engine|String|当省略时使用的默认引擎扩展名。| 
x-powered-by|Boolean|启用"X-Powered-By: Express"HTTP 头。|true

##### trust proxy参数

Type|Value
-|-
Boolean|如果为true,客户端的IP地址是从X-Forwarded-* header的最左边进入。<br/>如果为false,程序是理解为直接面对互联网和来自req.connection.remoteAddress客户机的IP地址。这是默认设置。
IP addresses|一个IP地址，子网，或一个IP地址的数组，和信任的子网。下面是预配置的子网名称列表。<br/>loopback - 127.0.0.1/8, ::1/128<br/>linklocal - 169.254.0.0/16, fe80::/10<br/>uniquelocal - 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16, fc00::/7<br/>可通过以下方式设置IP地址<br/>`app.set('trust proxy', 'loopback') // specify a single subnet`<br/>`app.set('trust proxy', 'loopback, 123.123.123.123') // specify a subnet and an address`<br/>`app.set('trust proxy', 'loopback, linklocal, uniquelocal') // specify multiple subnets as CSV`<br/>`app.set('trust proxy', ['loopback', 'linklocal', 'uniquelocal']) // specify multiple subnets as an array`<br/>当指定的时候，IP地址或子网被排除在地址确定过程中，而与应用服务器最接近的不受信任的IP地址则被确定为客户端的IP地址。
Number|信任从前台代理服务器作为客户机的第n个跳转。
Function|自定义信任实现。只有当你知道你在做什么时才使用它。<br/>app.set("trust proxy", function (ip) {if (ip === "127.0.0.1" \|\| ip === "123.123.123.123") return true; // trusted IPselse return false;})

##### etag参数
Type|Value
-|-
Boolean|true启用弱的ETag。这是默认设置。<br/>false禁用ETag。
String|如果"strong"，启用强ETag。<br/>如果"weak"，启用弱ETag。
Function|定制ETag函数，仅当你知道自己在做什么时用<br/>`app.set('etag', function (body, encoding) {`<br/>`return generateHash(body, encoding); // consider the function is defined})`

### app.use([path,] function [, function...])
在路径上定义中间函数，如果路径未指定，默认是"/"。

_一个路由将以后面跟"/"的方式匹配任意路径，例如：app.use('/apple', ...)将匹配 “/apple”, “/apple/images”, “/apple/images/news”等等_

> 在中间件里的req.originalUrl是结合了req.baseUrl和req.path的。看下例：
>> `app.use('/admin', function(req, res, next) {`<br/>
>> `    // GET 'http://www.example.com/admin/new'`<br/>
>> `    console.log(req.originalUrl); // '/admin/new'`<br/>
>> `    console.log(req.baseUrl); // '/admin'`<br/>
>> `    console.log(req.path); // '/new'`<br/>
>> `    next();`<br/>
>> `});`

当请求路径匹配path时中间件就会执行。由于路径默认为“/”，没有路径的中间件将被执行到应用程序的每个请求。

    // this middleware will be executed for every request to the app
    app.use(function (req, res, next) {
      console.log('Time: %d', Date.now());
      next();
    })

中间件函数是按顺序执行的，因此中间件的包含顺序非常重要。

    // 未定义next()，这个先执行，完成后请求退出
    app.use(function(req, res, next) {
      res.send('Hello World');
    })
    
    // 这个将不会执行
    app.get('/', function (req, res) {
      res.send('Welcome');
    })

路径可以是表示路径的字符串、路径模式、匹配路径的正则表达式或其组合的数组。

_下面的中间件是简单的例子。_

Type|Example
-|-
Path|`// will match paths starting with /abcd`<br/>`app.use('/abcd', function (req, res, next) {`<br/>`next();`<br/>`})`<br/>
Path Pattern|`// will match paths starting with /abcd and /abd`<br/>`app.use('/abc?d', function (req, res, next) {`<br/>`next();`<br/>`})`<br/><br/>`// will match paths starting with /abcd, /abbcd, /abbbbbcd and so on`<br/>`app.use('/ab+cd', function (req, res, next) {`<br/>` next();`<br/>`})`<br/><br/>`// will match paths starting with /abcd, /abxcd, /abFOOcd, /abbArcd and so on`<br/>`app.use('/ab\*cd', function (req, res, next) {`<br/>`next();`<br/>`})`<br/><br/>`// will match paths starting with /ad and /abcd`<br/>`app.use('/a(bc)?d', function (req, res, next) {`<br/>`next();`<br/>`})`
Regular Expression|`// will match paths starting with /abc and /xyz`<br/>`app.use(/\/abc|\/xyz/, function (req, res, next) {`<br/>`next();`<br/>`})`
Array|`// will match paths starting with /abcd, /xyza, /lmn, and /pqr`<br/>`app.use(['/abcd', '/xyza', /\\/lmn\|\\/pqr/], function (req, res, next) {`<br/>` next();`<br/>`})`

函数可以是一个中间件函数、一系列中间件函数、一个中间件函数的数组，或者是所有这些函数的组合。由于路由器和应用程序实现中间件接口，您可以像任何其他中间件功能一样使用它们。

Usage|Example
-|-
Single Middleware|您可以在本地定义和安装中间件功能。<br/>`app.use(function (req, res, next) {`<br/>`next();`<br/>`})`<br/>路由器是有效的中间件。<br/>`var router = express.Router();`<br/>`router.get('/', function (req, res, next) {`<br/>`next();`<br/>`})`<br/>`app.use(router);`<br/>一个Express应用是有效的中间件。<br/>`var subApp = express();`<br/>`subApp.get('/', function (req, res, next) {`<br/>`next();`<br/>`})`<br/>`app.use(subApp);`
Series of Middleware|您可以在相同的路径中指定多个中间件函数。<br/>`var r1 = express.Router();`<br/>`r1.get('/', function (req, res, next) {`<br/>`next();`<br/>`})`<br/><br/>`var r2 = express.Router();`<br/>`r2.get('/', function (req, res, next) {`<br/>`next();`<br/>`})`<br/><br/>`app.use(r1, r2);`
Array|使用一个数组对中间件在逻辑上分组。如果你将一个中间件数组作为第一个或唯一的一个中间参数，你必须指定匹配的路径。<br/>`var r1 = express.Router();`<br/>`r1.get('/', function (req, res, next) {`<br/>`next();`<br/>`})`<br/><br/>`var r2 = express.Router();`<br/>`r2.get('/', function (req, res, next) {`<br/>`next();`<br/>`})`<br/><br/>`app.use('/', [r1, r2]);`
Combination|您可以将所有以上的安装中间件的方法组合在一起。<br/>`function mw1(req, res, next) { next(); }`<br/>`function mw2(req, res, next) { next(); }`<br/><br/>`var r1 = express.Router();`<br/>`r1.get('/', function (req, res, next) { next(); });`<br/><br/>`var r2 = express.Router();`<br/>`r2.get('/', function (req, res, next) { next(); });`<br/><br/>`var subApp = express();`<br/>`subApp.get('/', function (req, res, next) { next(); });`<br/><br/>`app.use(mw1, [mw2, r1, r2], subApp);`

下面的例子是在Express应用中使用express.static中间件。
在应用中提供静态内容的目录是“public目录”：

    // GET /style.css etc
    app.use(express.static(__dirname + '/public'));

仅仅当请求路径的前缀是“/static”时，中间件提供静态内容：

    // GET /static/style.css etc.
    app.use('/static', express.static(__dirname + '/public'));

禁用静态内容请求日志通过在静态中间件之后加载日志中间件：

    app.use(express.static(__dirname + '/public'));
    app.use(logger());

从多个目录里提供静态文件，但是使“./public”的优先级最高：

    app.use(express.static(__dirname + '/public'));
    app.use(express.static(__dirname + '/files'));
    app.use(express.static(__dirname + '/uploads'));