res对象代表了HTTP响应，当Express应用发送了一个HTTP请求时。<br/>
在本文档和惯例中，这个对象总是指res（HTTP响应对象是req）但是它的实际名称是由您工作的回调函数的参数决定的。 例如：

    app.get('/user/:id', function(req, res){
      res.send('user ' + req.params.id);
    });
但你也能这样定义：

    app.get('/user/:id', function(request, response){
      response.send('user ' + request.params.id);
    });

## 属性
### res.app
该属性对使用中间件的express应用程序的实例进行了引用。
res.app代替了req.app属性在请求对象中。

###　res.headersSent
表示应用是否在响应中发送了HTTP头，返回布尔值。

    app.get('/', function (req, res) {
      console.log(res.headersSent); // false
      res.send('OK');
      console.log(res.headersSent); // true
    })

### res.locals
一个包含响应局部变量的对象，它作用于请求的范围，因此仅仅在请求/响应时渲染视图期间能用。否则，这个属性就与app.locals相同。

该属性对于公开请求级别信息非常有用例如请求路径名，用户身份验证，用户设置等等。

    app.use(function(req, res, next){
      res.locals.user = req.user;
      res.locals.authenticated = ! req.user.anonymous;
      next();
    });

## 方法
### res.append(field [, value])

_res.append()在Express 4.11.0以上被支持_

对于HTTP 响应头的field附加指定的值，如果头部没有设置，它用指定的值创建头部。value参数能是字符串或数组。

注意：调用res.append()之后又调用res.set()将会重设之前的值。
