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

    res.append('Link', ['<http://localhost/>', '<http://localhost:3000/>']);
    res.append('Set-Cookie', 'foo=bar; Path=/; HttpOnly');
    res.append('Warning', '199 Miscellaneous warning');

### res.attachment([filename])
设置HTTP响应的附加头字段“附件”，如果filename有了，Content-Type的值是通过res.type()设置的，基于filename的扩展名，和设置Content-Disponsition的“filename=”参数。

    res.attachment();
    // Content-Disposition: attachment
    
    res.attachment('path/to/logo.png');
    // Content-Disposition: attachment; filename="logo.png"
    // Content-Type: image/png

### res.cookie(name, value [, options])
设置cookie的name和对应的value。值参数可能是一个字符串或通过JSON转换的对象。

options　参数是一个对象，能有以下属性。

Property|Type|Description
-|-|-
domain|String|cookie的域名，默认的是应用的域名
expires|Date|cookie的到期时间，如果没有指定或设为0，则创建了一个会话
httpOnly|Boolean|将cookie标记为只能通过web服务器访问。
maxAge|String|在以毫秒为单位的时间内设置过期时间的方便选项。
path|String|cookie的路径，默认为“/”
secure|Boolean|标记cookie仅仅在HTTPS下才使用
signed|Boolean|表示cookie是否应该被签名。

res.cookie()能设置HTTP Set-Cookie头里的所有选项，没有提供的选项默认值参考[RFC 6265](https://tools.ietf.org/html/rfc6265)。

例子：

    res.cookie('name', 'tobi', { domain: '.example.com', path: '/admin', secure: true });
    res.cookie('rememberme', '1', { expires: new Date(Date.now() + 900000), httpOnly: true });

在以毫秒为单位的时间内设置过期时间的方便选项。下面是上面第二个例子的另一种写法：

    res.cookie('rememberme', '1', { maxAge: 900000, httpOnly: true })

你能通过一个对象定义value参数；它是作为JSON序例化，需要bodyParser()中间件解析。

    res.cookie('cart', { items: [1,2,3] });
    res.cookie('cart', { items: [1,2,3] }, { maxAge: 900000 });

当使用cookie-parser中间件时，这个方法也支持cookies签名。
When using cookie-parser middleware, this method also supports signed cookies. 简单地将已签名的选项设置为true。res.cookie()将通过cookieParser(secret)使用secret签名值。

    res.cookie('name', 'tobi', { signed: true });

之后你可能接收这个值通过[req.singedCookie](http://www.expressjs.com.cn/4x/api.html#req.signedCookies)对象。

### res.clearCookie(name [, options])
通过name清除指定的cookie。options对象的细节，看[res.cookie()](http://www.expressjs.com.cn/4x/api.html#res.cookie)。

    res.cookie('name', 'tobi', { path: '/admin' });
    res.clearCookie('name', { path: '/admin' });

### res.download(path [, filename] [, fn])
作为一个“附件”跟据路径转移文件。通常，用户下载时浏览器将给出提示。默认的，Content-Disposition头部的“filename=”参数是path（通常在浏览器对话框中出现）。覆盖默认的filename参数。

当一个错误信息或转移完成，这个方法调用参数里的回调函数fn。这个方法使用res.sendFile()转移文件。

    res.download('/report-12345.pdf');
    
    res.download('/report-12345.pdf', 'report.pdf');
    
    res.download('/report-12345.pdf', 'report.pdf', function(err){
      if (err) {
        // Handle error, but keep in mind the response may be partially-sent
        // so check res.headersSent
      } else {
        // decrement a download credit, etc.
      }
    });

### res.end([data] [, encoding])
结束响应进程。这个方法实际上是来自Node的核心，具体的说这个response.end()方法是[http.ServerResponse](https://nodejs.org/api/http.html#http_response_end_data_encoding_callback)。
快速结束请求不需要任何数据。如果你需要用数据来响应，可使用res.send()和res.json()方法。

    res.end();
    res.status(404).end();

### res.format(object)
对请求对象上的Accept HTTP头执行内容协商，它使用req.accepts()去选择请求头，基于它们的质量值所要求的可接受的类型。如果头部没有指定，第一个回调函数执行。当没有匹配到时，服务端响应406或调用默认回调函数。

当一个回调被选中时，content-type响应头将被设置。然而,你可能会改变这个回调使用方法如res.set()或res.type()。

当Accept 头设置为“application/json”或“*/json”时，下面的例子将响应{"message":"hey"}（然而，如果它设置为"*/*"，响应就是“hey”）。

    res.format({
      'text/plain': function(){
        res.send('hey');
      },
    
      'text/html': function(){
        res.send('<p>hey</p>');
      },
    
      'application/json': function(){
        res.send({ message: 'hey' });
      },
    
      'default': function() {
       // log the request and respond with 406
       res.status(406).send('Not Acceptable');
      }
    });

除了标准化的MIME类型，您还可以使用映射到这些类型的扩展名来实现稍微不那么详细的实现:

    res.format({
      text: function(){
        res.send('hey');
      },
    
      html: function(){
        res.send('<p>hey</p>');
      },
    
      json: function(){
        res.send({ message: 'hey' });
      }
    });

### res.get(field)
返回通过field指定的HTTP响应头，匹配不分大小写。

    res.get('Content-Type');
    // => "text/plain"

### res.json([body])
发送一个JSON响应，这个方法和res.send()是相同的接收一个数组或对象作为参数。然而，你能使用它去转换JSON的值，例如null,或undefined。（虽然从技术上讲，这些都不是有效的JSON）

    res.json(null)
    res.json({ user: 'tobi' })
    res.status(500).json({ error: 'message' })

### res.jsonp([body])
使用JSONP支持发送JSON响应。这个方法和res.json()一样，除了它选择加入JSONP回调支持。

    res.jsonp(null)
    // => null
        
    res.jsonp({ user: 'tobi' })
    // => { "user": "tobi" }
    
    res.status(500).jsonp({ error: 'message' })
    // => { "error": "message" }