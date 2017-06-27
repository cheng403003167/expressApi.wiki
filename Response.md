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

JSONP的回调函数默认名是callback,可以通过[jsonp callback name](http://www.expressjs.com.cn/4x/api.html#app.settings.table)设置这个名。

下面是相同JSONP的例子：

    // ?callback=foo
    res.jsonp({ user: 'tobi' })
    // => foo({ "user": "tobi" })
    
    app.set('jsonp callback name', 'cb');
    
    // ?cb=foo
    res.status(500).jsonp({ error: 'message' })
    // => foo({ "error": "message" })

### res.links(links)
连接作为参数属性的链接，以填充响应的链接HTTP头字段。

    res.links({
      next: 'http://api.example.com/users?page=2',
      last: 'http://api.example.com/users?page=5'
    });

yields:

    Link: <http://api.example.com/users?page=2>; rel="next", 
      <http://api.example.com/users?page=5>; rel="last"

### res.location(path)
用指定的path参数，设置HTTP头部的Location。

    res.location('/foo/bar');
    res.location('http://example.com');
    res.location('back');

当path的值为“back”时有特殊的意思，这时它代表URL被指定为请求头部的Referer。如果头部的Referer未指定，则参数代表“/”。

_Express将指定的URL字符串直接传递给位置标头中的浏览器，而不进行任何验证或操作，除非back。_
_浏览器负责从当前URL或引用URL中派生出预期的URL，以及在Location头文件中指定的URL，并相应地重定向用户。_

### res.redirect([status,] path)
URL根据指定的path和status重定向，如果你不指定status，状态码默认为“302”Found。

    res.redirect('/foo/bar');
    res.redirect('http://example.com');
    res.redirect(301, 'http://example.com');
    res.redirect('../login');

重定向可以是一个完全限定的URL，用于重定向到另一个站点:

    res.redirect('http://google.com');

重定向可以相对于主机名的根。例如,如果应用程序在http://example.com/admin/post/new上,以下将重定向到URL http://example.com/admin:

    res.redirect('/admin');

重定向能相对于当前URL。例如，从http://example.com/blog/admin/（注意后面的斜线），重定向到http://example.com/blog/admin/post/new。

    res.redirect('post/new');

根据以上例子，如果是从http://example.com/blog/admin (没有后面的斜线)，它将重定向到http://example.com/blog/post/new。
如果你对上面的行为感到困惑，可以将路径段看作是目录(带有斜杠)和文件。

相对路径重定向也是可以的。如果你想从http://example.com/admin/post/new重定向到http//example.com/admin/post:

    res.redirect('..');

“back”是请求的回退，当referer没有时默认是/。

    res.redirect('back');    

### res.render(view [, locals] [, callback])
渲染视图和发送HTML字符串给客户端。可选参数：
* locals, 一个定义视图局部变量的对象。
* callback, 一个回调函数。如果有，这个方法有两个参数，一个是error，一个是被渲染的字符串，但不会自动响应。当一个错误被捕获时，回调函数在内部调用next(err)。

_局部变量缓存启用视图缓存。设置为true时，在开发基部视图缓存；在生产环境下默认设为true。_

    // send the rendered view to the client
    res.render('index');
        
    // if a callback is specified, the rendered HTML string has to be sent explicitly
    res.render('index', function(err, html) {
      res.send(html);
    });
        
    // pass a local variable to the view
    res.render('user', { name: 'Tobi' }, function(err, html) {
      // ...
    });

### res.send([body])
发送HTTP响应。

body能是一个Buffer对象，一个字符串，一个对象或一个数组。例如：

    res.send(new Buffer('whoop'));
    res.send({ some: 'json' });
    res.send('<p>some html</p>');
    res.status(404).send('Sorry, we cannot find that!');
    res.status(500).send({ error: 'something blew up' });

这个方法对于简单的非流响应任务很用：例如，它自动分配HTTP响应头的Content-Length（除非定义了）和自动的HEAD和HTTP缓存刷新。

当参数是一个Buffer对象时，这个方法会将响应头的Content-Type设为“application/octet-stream”，除非如下所示定义了：

    res.set('Content-Type', 'text/html');
    res.send(new Buffer('<p>some html</p>'));

当参数是一个字符串时，Content-Type被设为“text/html”：

    res.send('<p>some html</p>');

当参数是一个数组或对象时，Express响应是一个JSON：

    res.send({ user: 'tobi' });
    res.send([1,2,3]);

### res.sendFile(path [, options] [, fn])
_res.sendFile()在Express 4.8.0 以上可用_

通过给定的path转移文件。根据文件名的扩展名设置Content-Type。除非在options对象里设置了root option，path必需是文件的绝对路径。

options对象的详细列表参见下表。

Property|Description|Default|Availability
-|-|-|-
maxAge|设置过期时间使用毫秒或一个[ms format](https://www.npmjs.com/package/ms)字符串|0| 
root|用于相对文件名的根目录。| | 
lastModified|设置头部的Last-Modified在OS。设为false是禁用。|启用|4.9.0+
headers|包含HTTP标头的对象，以服务于文件。| | 
dotfiles|为多文件服务的选项。可能的值是“allow”、“deny”、“ignore”。|“ignore”| 

当文件转移完成或发生错误时调用回调函数。如果回调函数指定了错误时的程序，回调函数必需显示的结束请求-响应过程，或用next跳到下一个路由。

下面是一个res.sendFile的例子，所有的参数都有。

    app.get('/file/:name', function (req, res, next) {
    
      var options = {
        root: __dirname + '/public/',
        dotfiles: 'deny',
        headers: {
            'x-timestamp': Date.now(),
            'x-sent': true
        }
      };
    
      var fileName = req.params.name;
      res.sendFile(fileName, options, function (err) {
        if (err) {
          console.log(err);
          res.status(err.status).end();
        }
        else {
          console.log('Sent:', fileName);
        }
      });
    
    })

res.sendFile提供了更细的文件服务，如下例：

    app.get('/user/:uid/photos/:file', function(req, res){
      var uid = req.params.uid
        , file = req.params.file;
    
      req.user.mayViewFilesFrom(uid, function(yes){
        if (yes) {
          res.sendFile('/uploads/' + uid + '/' + file);
        } else {
          res.status(403).send('Sorry! you cant see that.');
        }
      });
    });

更多信息看[send](https://github.com/pillarjs/send)。

### res.sendStatus(statusCode)
通过传递statusCode参数来设置HTTP响应的状态码：

    res.sendStatus(200); // equivalent to res.status(200).send('OK')
    res.sendStatus(403); // equivalent to res.status(403).send('Forbidden')
    res.sendStatus(404); // equivalent to res.status(404).send('Not Found')
    res.sendStatus(500); // equivalent to res.status(500).send('Internal Server Error')

如果指定的参数在状态码是没有，仍然发送这个参数，send的参数就是statusCode。

    res.sendStatus(2000); // equivalent to res.status(2000).send('2000')

[More about HTTP Status Codes](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes)

### res.set(field [, value])
设置HTTP响应头的参数。如果一次设置多个参数，可以用一个对象作为参数。

    res.set('Content-Type', 'text/plain');
    
    res.set({
      'Content-Type': 'text/plain',
      'Content-Length': '123',
      'ETag': '12345'
    })

是res.header(field [,value])的别名。

### res.status(code)
使用这个方法设置HTTP响应的状态。它是Node的response.statusCode的别名。

    res.status(403).end();
    res.status(400).send('Bad Request');
    res.status(404).sendFile('/absolute/path/to/404.png');

### res.type(type)
设置Content-Type，由[mime.lookup()](https://github.com/broofa/node-mime#mimelookuppath)确定的。如果type包含“/”，则直接以type作为Content-Type的值。

    res.type('.html');              // => 'text/html'
    res.type('html');               // => 'text/html'
    res.type('json');               // => 'application/json'
    res.type('application/json');   // => 'application/json'
    res.type('png');                // => image/png:

### res.vary(field)
如果没设置，则设置响应头的Vary。

    res.vary('User-Agent').render('docs');