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
