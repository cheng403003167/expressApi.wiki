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

如果名称是一个数组，那么这个回调触发器将在声明的每个参数中注册，以声明它们的顺序。此外，对于每个声明的参数，除了最后一个参数之外，回调中的next()将调用下一个声明参数的回调。