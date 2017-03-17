# webpack是什么
 
Webpack 是当下最热门的前端资源模块化管理和打包工具。
优势:
- 它可以将许多松散的模块按照依赖和规则打包成符合生产环境部署的前端资源。
- 还可以将按需加载的模块进行代码分隔，等到实际需要的时候再异步加载。
- 通过 loader 的转换，任何形式的资源都可以视作模块，比如 CommonJs 模块、 AMD 模块、 ES6 模块、CSS、图片、 JSON、Coffeescript、 LESS 等。


观察上图，webpack把所有的资源（js，css和图片等）都当做是模块——webpack中可以引用css，css中可以嵌入图片dataUrl，对于不同类型的资源，webpack有对应的模块加载器。webpack模块打包器会分析模块间的依赖关系，最后 生成了优化且合并后的静态资源。

# webpack核心原理

1.一切皆模块
正如js文件可以是一个“模块（module）”一样，其他的（如css、image或html）文件也可视作模 块。因此，你可以require('myJSfile.js')亦可以require('myCSSfile.css')。这意味着我们可以将事物（业务）分割成更小的易于管理的片段，从而达到重复利用等的目的。
2.按需加载
传统的模块打包工具（module bundlers）最终将所有的模块编译生成一个庞大的bundle.js文件。但是在真实的app里边，“bundle.js”文件可能有10M到15M之大可能会导致应用一直处于加载中状态。因此Webpack使用许多特性来分割代码然后生成多个“bundle”文件，而且异步加载部分代码以实现按需加载。

```javascript
//在entry中添加入口
entry: {
    index: './index',
    common: ['./c', './d'],  //其中c,d模块为通用功能模块
    vendor: ['jquery', 'bootstrap']
},
 
//在plugin中
plugins: [
    new webpack.optimize.AggressiveMergingPlugin(),//Merge chunks 
    new webpack.optimize.CommonsChunkPlugin(["common", "vendor"], "[name].js")  //[name]对应'common'和'vendor'
]

//ensure.js
var avalon = require("avalon")
 
avalon.define({
    $id: "test",
    aaa: "测试require.ensure效果",
    click: function () {
        avalon.log("进入点击事件回调")
        if (!avalon.vmodels.bbb) {
            require.ensure(["jquery"], function () {//这里是异步的
                console.log("进入require.ensure回调")
                require("./ensure_a.js")
                console.log("调用完require.ensure")
            })
        }
    }
})
```
这样则会打包出common.js和vendor.js两个文件。common为通用功能模块。require.ensure API是webpack异步加载模块接口。

# webpack怎么用

首先用 npm 安装 Webpack：

推荐使用国内淘宝镜像
$ npm install -g cnpm --registry=https://registry.npm.taobao.org
```shell
$ cnpm install webpack -g
```
安装OK后使用通过webpack -h命令验证是否安装成功。

webpack hello world：
1.先建立一个项目文件夹：
2.通过npm init创建一个package.json文件。

 
>npm init用来初始化生成一个新的package.json文件。它会向用户提问一系列问题，如果你觉得不用修改默认配置，一路回车就可以了。
如果使用了-f（代表force）、-y（代表yes），则跳过提问阶段，直接生成一个新的package.json文件。

通常我们会将 Webpack 安装到项目的依赖中，这样就可以使用项目本地版本的 Webpack
安装 webpack 依赖
```shell
$ npm install webpack --save-dev
```
>install命令可以使用不同参数，指定所安装的模块属于哪一种性质的依赖关系，即出现在packages.json文件的哪一项中。
–save：模块名将被添加到dependencies，可以简化为参数-S。
–save-dev: 模块名将被添加到devDependencies，可以简化为参数-D。

创建一个静态页面(index.html)和入口文件(entry.js)
```html
<!-- index.html -->
<html>
<head>
  <meta charset="utf-8">
</head>
<body>
  <script src="bundle.js"></script>
</body>
</html>
```

```javascript
// entry.js
document.write('Hello world!.')
```
执行命令：
```shell
$ webpack entry.js bundle.js
```

 


下面介绍webpack一些常用命令和技巧：

# 如何添加模块
有这样一个模块js,如何引用呢。

```javascript
// module.js
module.exports = 'It works from module.js.'
```

```javascript
// entry.js
document.write('It works.')
document.write(require('./module.js')) // 添加模块
```
Webpack 会分析入口文件，解析包含依赖关系的各个文件。这些文件（模块）都打包到 bundle.js 。Webpack 会给每个模块分配一个唯一的 id 并通过这个 id 索引和访问模块。在页面启动时，会先执行 entry.js 中的代码，其它模块会在运行 require 的时候再执行。

 

# 如何加载css等资源呢
Loader 转换器：
Webpack 本身只能处理 JavaScript 模块，如果要处理其他类型的文件，就需要使用 loader 进行转换。
Loader 可以理解为是模块和资源的转换器，它本身是一个函数，接受源文件作为参数，返回转换的结果。这样，我们就可以通过 require 来加载任何类型的模块或文件，比如 CoffeeScript、 JSX、 LESS 或图片。


Loader 可以在 require() 引用模块的时候添加，也可以在 webpack 全局配置中进行绑定，还可以通过命令行的方式使用。

引用模块时添加
```javascript
require("!style-loader!css-loader!./style.css") // 载入 style.css
document.write('It works.')
document.write(require('./module.js'))
```

命令行使用
```javascript
$ webpack entry.js bundle.js --module-bind 'css=style-loader!css-loader'
```

全局配置中绑定(webpack.config.js)
```javascript
  module:{
    loaders:[
    {
      test:/\.css$/,
      loaders:['style-loader','css-loader']   //loader: 'style-loader!css-loader'
      }
  ]
  }
```
>说明：
模块下定义大的loaders去loader需要的东西，它是一个数组，意味着它可以定义多个
一个对象就是一个loader，test用正则匹配文件后缀
loaders指定采用哪个loader,注意它是从右往左执行，所以这里先执行css-loader
css-loader处理css的一些url，包括相对的绝对的之类的东西
style-loader 是将css文件采用js动态写入html页面

# 如何引用插件

webpack进阶之插件篇
https://segmentfault.com/a/1190000005742122



 

 
# 如何使开发环境更加绚丽
当项目逐渐变大，webpack 的编译时间会变长，可以通过参数让编译的输出内容带有进度和颜色。

```javascript
$ webpack --progress --colors
```



# 怎样实时监听
 如果不想每次修改模块后都重新编译，那么可以启动监听模式。开启监听模式后，没有变化的模块会在编译后缓存到内存中，而不会每次都被重新编译，所以监听模式的整体速度是很快的。

访问路径：
file:///D:/work/sela-wp-demo1/index.html

当然，使用 webpack-dev-server 开发服务是一个更好的选择。它将在 localhost:8080 启动一个 express 静态资源 web 服务器，并且会以监听模式自动运行 webpack，在浏览器打开 http://localhost:8080/ 或http://localhost:8080/webpack-dev-server/ 可以浏览项目中的页面和编译后的资源输出，并且通过一个 socket.io 服务实时监听它们的变化并自动刷新页面。

```shell
# 安装
$ npm install webpack-dev-server -g
 
# 运行
$ webpack-dev-server --progress --colors
```
使用开发工具的访问路径：
http://localhost:8080/index.html


 
 

webpack-dev-server主要是启动了一个使用express的Http服务器。它的作用主要是用来伺服资源文件。此外这个Http服务器和client使用了websocket通讯协议，原始文件作出改动后，webpack-dev-server会实时的编译，但是最后的编译的文件并没有输出到目标文件夹。
 
```javascript
var path = require("path");
module.exports = {
  entry: {
    app: ["./app/main.js"]
  },
  output: {
    path: path.resolve(__dirname, "build"),
    publicPath: "/assets/",
    filename: "bundle.js"
  }
};
```
注意：你启动webpack-dev-server后，你在目标文件夹中是看不到编译后的文件的,实时编译后的文件都保存到了内存当中。因此很多同学使用webpack-dev-server进行开发的时候都看不到编译后的文件
 
# 故障处理
```javascript
$ webpack --display-error-details
```


# 总结
webpack是一个非常强大的打包工具，不仅可以将前端各个零碎的资源优化并合并，还能提高开发效率。

# 问题
next框架有个小痛点：修改一个css样式很多文件需编译上传，上传过程有点慢，不太实时。是不是可以在本地编写静态页面，觉得ok后再上传dev。和小程序开发模式类似那种。而且webpack可以实时监听页面，这样我们改动一点可以很及时的看到。


# 参考资料
webpack示例
https://github.com/ruanyf/webpack-demos

webpack手册
http://zhaoda.net/webpack-handbook/module-system.html

npm命令汇总
http://javascript.ruanyifeng.com/nodejs/npm.html#toc1

webpack详细使用教程
https://wohugb.gitbooks.io/webpack/content/GUIDES/optimization.html

webpack-dev-serve使用方法
https://segmentfault.com/a/1190000006670084

packagejson文件介绍
http://javascript.ruanyifeng.com/nodejs/packagejson.html

Webpack——令人困惑的地方
https://segmentfault.com/a/1190000005089993?utm_source=tuicool&utm_medium=referral

简单几步助你优化 React 应用包体
https://juejin.im/entry/587e14168d6d8100589b28c9

code splitting
https://segmentfault.com/a/1190000007479892

webpack 2.2中文文档
http://www.css88.com/doc/webpack2/plugins/banner-plugin/

webpack难点解析
http://blog.csdn.net/a1104258464/article/details/51914450

webpack 监听html文件
http://www.zkboys.com/2016/04/13/webpack-%E7%9B%91%E5%90%AChtml%E6%96%87%E4%BB%B6/

webpack异步加载
http://www.cnblogs.com/rubylouvre/p/4981929.html

