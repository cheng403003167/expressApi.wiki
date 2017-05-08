req对象代表HTTP请求，具有请求query string, parameters, body, HTTP headers等等的属性。在本文档和惯例中，这个对象总是指req（HTTP响应对象是res）但是它的实际名称是由您工作的回调函数的参数决定的。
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

When using cookie-parser middleware, this property is an object that contains cookies sent by the request. If the request contains no cookies, it defaults to {}.