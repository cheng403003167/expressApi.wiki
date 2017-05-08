req对象代表HTTP请求，具有请求query string, parameters, body, HTTP headers等等的属性。<br/>
在本文档和惯例中，这个对象总是指req（HTTP响应对象是res）但是它的实际名称是由您工作的回调函数的参数决定的。
例如：

    app.get('/user/:id', function(req, res){
      res.send('user ' + req.params.id);
    });

但你也能这样写：

    app.get('/user/:id', function(request, response){
      response.send('user ' + request.params.id);
    });

## 特性

_在Express 4，req.files在req对象里不再默认可用。要在req.files里访问上传文件，使用一个multipart_handling中间件像busboy, multer, formidable, multiparty, connect-multiparty, 或 pez。_

### req.app
该属性对使用中间件的express应用程序的实例进行了引用。
如果你创建了一个模块，导出一个中间件。在主文件里调用模块时，中间件函数里能通过req.app访问Express实例。
例子：

    //index.js
    app.get("/viewdirectory", require("./mymiddleware.js"))

    //mymiddleware.js
    module.exports = function (req, res) {
      res.send("The views directory is " + req.app.get("views"));
    });

### req.baseUrl
URL路径匹配了一个路由实例。例如：

    var greet = express.Router();
    
    greet.get('/jp', function (req, res) {
      console.log(req.baseUrl); // /greet
      res.send('Konichiwa!');
    });
    
    app.use('/greet', greet); // load the router on '/greet'

即使你使用的路径模式或一组路径模式加载路由器,baseUrl属性返回匹配的字符串,而不是模式(s)。在下面的例子中，greet router匹配两个路径模式。

    app.use(['/gre+t', '/hel{2}o'], greet); // load the router on '/gre+t' and '/hel{2}o'

当请求路径是/greet/jp时，req.baseUrl是“/greet”。当请求路径是/hello/jp时，req.baseUrl是“/hello”。
req.baseUrl和app对象的mountpath属性相似，除了app.mountpath返回的是匹配的路径模式。

### req.body
包含在请求主体中提交的数据的键值对。默认它是undefined,当你使用[body-parser](https://www.npmjs.com/package/body-parser)和[multer](https://github.com/expressjs/multer/blob/master/doc/README-zh-cn.md)中间件时被填充。
下面的例子显示了使用body-parsing中间件填充req.body。

    var app = require('express')();
    var bodyParser = require('body-parser');
    var multer = require('multer'); 
    var upload = multer({dest:'uploads/'})
    
    app.use(bodyParser.json()); // for parsing application/json
    app.use(bodyParser.urlencoded({ extended: true })); // for parsing application/x-www-form-urlencoded
    
    app.post('profile/',upload.single('avatar'), function (req, res) {
      console.log(req.body);
      res.json(req.body);
    })

### req.cookies
当用cookie-parser中间件时，这个属性是通过请求发送的包含cookies的对象。如果请求内容中没有cookies，它默认为{}。

    // Cookie: name=tj
    req.cookies.name
    // => "tj"
更多信息，问题或概念，看[cookie-parser](https://github.com/expressjs/cookie-parser)。

### req.fresh
表明请求是否是“fresh”。相反的是req.stale。
如果cache-control请求头没有no-cache指令和以下任意一个为true,这个属性返回true:
* if-modified-since请求头已指定和last-modified请求头是等于或早于modified请求头。
* if-none-match请求头是*。
* if-none-match请求头被解析成它的指令后，不匹配etag响应头modified response header.

    req.fresh
    // => true
更多信息，问题或概念，看[fresh](https://github.com/jshttp/fresh)。

### req.hostname
包含hostname从 “Host“ HTTP 头。

    // Host: "example.com:3000"
    req.hostname
    // => "example.com"

### req.ip
请求的远程IP地址。
如果启用了trust proxy（信任代理），返回上游地址。通过[Express behind proxies](http://www.expressjs.com.cn/guide/behind-proxies.html)获取更多信息。

    req.ip
    // => "127.0.0.1"

### req.ips
当trust proxy（信任代理）设为true，这个属性包含了在“X-Forwarded-For”里指定的一个IP数组。否则，它包含一个空数组。
举个例子，如果“X-Forwarded-For”是“client,proxy1,proxy2”，req.ips就是["client","proxy1","proxy2"],“proxy2“是最远的。
更多trust proxy设置的信息，看[app.set](http://www.expressjs.com.cn/4x/api.html#app.set)。

### req.originalUrl
_req.url不是一个原生的Express属性，它是继承自Node的 http module。_
这个属性很像req.url；然而，它留原始的URL请求，对于内部的路由目际允许你自由的重写req.url。
例如，app.use()的“mounting”特性将重写req.url去掉mount point。

    // GET /search?q=something
    req.originalUrl
    // => "/search?q=something"

### req.params
一个映射了路由参数的对象。例如，如果有一个路由/user/:name，“name”的值可以在req.params.name里取到。属性返回的对象默认为{}。

    // GET /user/tj
    req.params.name
    // => "tj"
当用正则表达式定义路由时，捕获的内容在一个数组里，通过req.params[n]访问，n是第n个捕获组。该规则适用于未命名的通配符匹配字符串路由例如  /file/*：

    // GET /file/javascripts/jquery.js
    req.params[0]
    // => "javascripts/jquery.js"

### req.path
包含请求URL的路径部分。

    // example.com/users?sort=desc
    req.path
    // => "/users"
_当调用一个中间件时，匹配的点不包括req.path。在[app.use()](http://www.expressjs.com.cn/4x/api.html#app.use)里获取更多细节。_

### req.protocol
请求协议字符串，当是TLS请求时，返回“http”或“https”。当“trust proxy”设置信任的套接地址时，“X-Forwarded-Proto”的头部值将被信任和使用。

    req.protocol
    // => "http"

### req.query
一个包含了路由中每一个查询字符串参数的对象。如果没有查询字符串，它是空对象，{}。

    // GET /search?q=tobi+ferret
    req.query.q
    // => "tobi ferret"
    
    // GET /shoes?order=desc&shoe[color]=blue&shoe[type]=converse
    req.query.order
    // => "desc"
    
    req.query.shoe.color
    // => "blue"
    
    req.query.shoe.type
    // => "converse"

### req.route
当前匹配的路由，一个字符串。例如：

    app.get('/user/:id?', function userIdHandler(req, res) {
      console.log(req.route);
      res.send('GET');
    })
上面代码输出：

    { path: '/user/:id?',
      stack:
       [ { handle: [Function: userIdHandler],
           name: 'userIdHandler',
           params: undefined,
           path: undefined,
           keys: [],
           regexp: /^\/?$/i,
           method: 'get' } ],
      methods: { get: true } }

### req.secure
如果一个TLS连接成立了返回一个布尔值true。等效于：

    'https' == req.protocol;

### req.signedCookies
当使用cookie-parser中间件时,这个属性包含签署请求发送的cookie,无符号和准备使用。签名的cookie驻留在不同的对象中，以显示开发人员的意图;否则，可能会对req.cookie的值进行恶意攻击（这很容易被恶搞）。注意,签署一个cookie不让它“隐藏”或加密;只是防止篡改，（因为被用来签名的密码是私有的）。如果没有签名的cookie，默认为{}。

    // Cookie: user=tobi.CP7AWaXDfAKIRfH49dQzKJx7sKzzSoPq7/AcBBRVwlI3
    req.signedCookies.user
    // => "tobi"
更多信息，问题和内容看[cookie-parser](https://github.com/expressjs/cookie-parser)

### req.stale
表明请求是否是“stale”，与req.fresh是相反的。更多信息看[req.fresh](http://www.expressjs.com.cn/4x/api.html#req.fresh)。

    req.stale
    // => true

### req.subdomains
一个请求中子域的数组

    // Host: "tobi.ferrets.example.com"
    req.subdomains
    // => ["ferrets", "tobi"]

### req.xhr
如果“X-Requested-With”的头部是“XMLHttpRequest”，返回一个布尔值true，表示请求是由客户端库发出的如jQuery。

    req.xhr
    // => true

## 方法
### req.accepts(types)
基于请求的Accept HTTP头部，查询指定的样式是否是可接受的。这个方法返回最匹配的，如果在指定的内容样式中没有一个是可接受的，返回undefined（在这种情况下，应用应该返回406“Not Acceptable”）。

样式的值可能是单个MIME类型的字符串（例如“application/json”），一个扩展名例如“json”，一个逗号分隔的列表，或一个数组。对于一个列表或数组，这个方法返回最匹配的一个。

    // Accept: text/html
    req.accepts('html');
    // => "html"
    
    // Accept: text/*, application/json
    req.accepts('html');
    // => "html"
    req.accepts('text/html');
    // => "text/html"
    req.accepts(['json', 'text']);
    // => "json"
    req.accepts('application/json');
    // => "application/json"
    
    // Accept: text/*, application/json
    req.accepts('image/png');
    req.accepts('png');
    // => undefined
    
    // Accept: text/*;q=.5, application/json
    req.accepts(['html', 'json']);
    // => "json"
更多信息，或如果你有问题或想法，看[accepts](https://github.com/jshttp/accepts)。

### req.acceptsCharsets(charset [, ...])
基于请求的Accept-Charset HTTP 头部，返回指定字符集设置中的第一个被接受的字符集。如果没有一个字符集被接受，返回false。
更多信息，或如果你有问题或想法，看[accepts](https://github.com/jshttp/accepts)。

### req.acceptsEncodings(encoding [, ...])
基于请求的Accept-Encoding HTTP 头部，返回指定字符集设置中的第一个被接受的编码。如果没有一个编码被接受，返回false。
更多信息，或如果你有问题或想法，看[accepts](https://github.com/jshttp/accepts)。

### req.acceptsLanguages(lang [, ...])
基于请求的Accept-Language HTTP 头部，返回指定字符集设置中的第一个被接受的语言。如果没有一个语言被接受，返回false。
更多信息，或如果你有问题或想法，看[accepts](https://github.com/jshttp/accepts)。

### req.get(field)
返回指定的HTTP 请求头（不区分大小写）。引用和Referer字段是可互换的。

    req.get('Content-Type');
    // => "text/plain"
    
    req.get('content-type');
    // => "text/plain"
    
    req.get('Something');
    // => undefined
别名是req.header(field)。

### req.is(type)
如果传入请求的“Content-Type” HTTP 头匹配了MIME，返回true。否则返回false。

    // With Content-Type: text/html; charset=utf-8
    req.is('html');
    req.is('text/html');
    req.is('text/*');
    // => true
    
    // When Content-Type is application/json
    req.is('json');
    req.is('application/json');
    req.is('application/*');
    // => true

    req.is('html');
    // => false
更多信息，或如果你有问题或想法，看[type-is](https://github.com/jshttp/type-is)。

### req.param(name [, defaultValue])
_弃用，使用req.params,req.body或req.query_