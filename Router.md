路由器对象是中间件和路由的一个独立实例。你可以把它想像成一个“迷你应用”，只能够执行中间件和路由功能。每一个Express应用都有一个app路由。

路由的行为像中间件，因此你能将它作为一个参数传进app.use()或另一个router的use()方法里。

可以用Router()函数创建一个高级的新路由对象。

### Router([options])
创建一个新路由：

    var router = express.Router([options]);

可选的参数指定路由的行为。

Property|Description|Default|Availability
-|-|-|-
caseSensitive|启用大小写敏感。|默认是禁用的，“/Foo”和“/foo”是一样的。| 
mergeParams|保存父路由的req.params参数。如果父子的参数名冲突了，用子路由的。|false|4.5.0+
strict|启用严格的路由|默认禁用，“/foo”和“/foo/”在路由里是相同的| 

你能增加中间件和HTTP路由方法（例如get,put,post等等）使路由看起来像一个应用。

    // invoked for any requests passed to this router
    router.use(function(req, res, next) {
      // .. some logic here .. like any other middleware
      next();
    });
    
    // will handle any request that ends in /events
    // depends on where the router is "use()'d"
    router.get('/events', function(req, res, next) {
      // ..
    });

你可以使用路由器为特定的根URL，这样就可以将你的路径分成文件，甚至是迷你应用程序。

    // only requests to /calendar/* will be sent to our "router"
    app.use('/calendar', router);

## 方法
### router.all(path, [callback, ...] callback)
这个方法函数与router.METHOD()方法一样，除了它匹配所有的HTTP verbs。

这个方法是非常有用的去映射“全局”的逻辑对于指定的路径前缀或任意的匹配。例如，如果将以下路由放置在所有其他路由定义的顶部，则需要从该点开始的所有路由都需要身份验证，并自动加载用户。记住,这些回调函数不需要作为结束点;loadUser可以执行一个任务,然后调用next()继续匹配后续路线。

    router.all('*', requireAuthentication, loadUser);

或下面这样写：

    router.all('*', requireAuthentication)
    router.all('*', loadUser);

另一些例子是“全局”白名单。下面这个例子很像之前的，但它仅仅只在“/api”下执行：

    router.all('/api/*', requireAuthentication);

### router.METHOD(path, [callback, ...] callback)
router.METHOD()方法在Express里提供了一个路由的功能，METHOD可以是HTTP方法里的任意一个方法，如GET,PUT,POST等等的小写。因此，实际的方法是router.get(),router.put(),router.post()等等。

你能提供多个回调函数，所有的都是等价的，这个行为像中间件，除了回调函数可能调用next('route')的跳到另一个路由上。您可以使用此机制在路由上执行前置条件，然后在没有理由继续匹配路由时将控制权传递给后续路由。

下面的代码片段说明了可能的最简单的路由定义。Express将路径字符串转换为正则表达式，用于内部匹配传入的请求。在执行这些匹配时，不考虑查询字符串，例如"GET /"和"GET /?name=tobi"下面的代码都将匹配到。

    router.get('/', function(req, res){
      res.send('hello world');
    });

如果你有非常具体的约束，也能使用正则表达式，例如下面这段代码既匹配"GET /commits/71dbb9c"又匹配"GET /commits/71dbb9c..4c08f9"。

    router.get(/^\/commits\/(\w+)(?:\.\.(\w+))?$/, function(req, res){
      var from = req.params[0];
      var to = req.params[1] || 'HEAD';
      res.send('commit range ' + from + '..' + to);
    });

### router.param([name,] callback)
为路由参数添加回调触发器，其中名称是参数的名称或它们的数组，而函数是回调函数。回调函数的参数是请求对象、响应对象、下一个中间件，以及参数的值。

如果名称是一个数组，那么这个回调触发器将在声明的每个参数中注册，以声明它们的顺序。此外，对于每个声明的参数，除了最后一个参数之外，回调中的next()将调用下一个声明参数的回调。对于最后一个参数，对next的调用将调用当前正在处理的路由的下一个中间件，就像如果名称只是一个字符串一样。

例如，当:user出现在路由路径时，您可能会映射用户加载逻辑，以自动提供req.user到路由，或者在参数输入上执行验证。

    router.param('user', function(req, res, next, id) {
    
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

Param回调函数在定义它们的路由器上是本地的。它们不是由安装的应用程序或路由器继承的。因此，在路由器上定义的param回调只能由路由器路由上定义的路由参数触发。

一个Param回调函数在一个请求响应循环中只调用一次，即使这个参数在多个路由中被匹配，如下例。

    router.param('id', function (req, res, next, id) {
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

GET请求/user/42，结果如下：

    CALLED ONLY ONCE
    although this matches
    and this matches too

    router.param(['id', 'page'], function (req, res, next, value) {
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

GET请求 /user/42/3，结果如下：

    CALLED ONLY ONCE with 42
    CALLED ONLY ONCE with 3
    although this matches
    and this matches too

_还有一部分描述在版本4.11.0被废除，[可以在此处看到](http://www.expressjs.com.cn/4x/api.html#router.param)_

### router.route(path)
返回一个单一路由的实例，您可以使用它来处理带有可选中间件的 HTTP verbs。使用router.route()来避免重复路线命名,因此拼写错误。

前面的例子基于router.param()，如下是使用router.route()的例子指定 HTTP方法的代码。

    var router = express.Router();
    
    router.param('user_id', function(req, res, next, id) {
      // sample user, would actually fetch from DB, etc...
      req.user = {
        id: id,
        name: 'TJ'
      };
      next();
    });
    
    router.route('/users/:user_id')
    .all(function(req, res, next) {
      // runs for all HTTP verbs first
      // think of it as route specific middleware!
      next();
    })
    .get(function(req, res, next) {
      res.json(req.user);
    })
    .put(function(req, res, next) {
      // just an example of maybe updating the user
      req.user.name = req.params.name;
      // save user ... etc
      res.json(req.user);
    })
    .post(function(req, res, next) {
      next(new Error('not implemented'));
    })
    .delete(function(req, res, next) {
      next(new Error('not implemented'));
    })

这种方法再利用单/user/:user_id路径和为各种HTTP方法添加处理程序。

### router.use([path], [function, ...] function)
使用给定的中间件功能,可选的安装路径的路径,默认为“/”。

这个方法和app.use()相似。一个简单的例子和用例如下。更多信息看[app.use()](http://www.expressjs.com.cn/4x/api.html#app.use)。

中间件就像一个管道，请求在第一个定义的中间件开始流经每一个匹配的中间件。

    var express = require('express');
    var app = express();
    var router = express.Router();
    
    // simple logger for this router's requests
    // all requests to this router will first hit this middleware
    router.use(function(req, res, next) {
      console.log('%s %s %s', req.method, req.url, req.path);
      next();
    });
    
    // this will only be invoked if the path starts with /bar from the mount point
    router.use('/bar', function(req, res, next) {
      // ... maybe some additional /bar logging ...
      next();
    });
    
    // always invoked
    router.use(function(req, res, next) {
      res.send('Hello World');
    });
    
    app.use('/foo', router);
    
    app.listen(3000);

“mount”路径被剥离，对于中间件功能来说是不可见的。此功能的主要作用是安装中间件可能没有代码更改无论其“前缀”路径名。

在router.use()中定义的中间件的顺序非常重要，它们是按顺序调用的，因此顺序定义了中间件的优先级。例如，通常一个日志记录器是您使用的第一个中间件，因此每个请求都被记录下来。

    var logger = require('morgan');
    
    router.use(logger());
    router.use(express.static(__dirname + '/public'));
    router.use(function(req, res){
      res.send('Hello');
    });

现在假定你要忽略静态文件的日志请求，但要继续之后的路由和中间件的日志请求。仅仅只需要将static()移到日志请求之上就行了：

    router.use(express.static(__dirname + '/public'));
    router.use(logger());
    router.use(function(req, res){
      res.send('Hello');
    });

另一个具体的例子是提供来自多个目录的文件，给“./public”最高优先级:

    app.use(express.static(__dirname + '/public'));
    app.use(express.static(__dirname + '/files'));
    app.use(express.static(__dirname + '/uploads'));

router.use()方法还支持命名参数,这样你的挂载点其他路由器可以受益于预加载使用命名参数。