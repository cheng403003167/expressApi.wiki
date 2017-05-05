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