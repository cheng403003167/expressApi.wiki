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