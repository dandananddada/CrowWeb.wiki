[官方网址](http://compass-style.org/)

[官方API](http://compass-style.org/reference/compass/)

[官方示例](http://compass-style.org/examples/)

[参考博客](http://www.ruanyifeng.com/blog/2012/11/compass.html)

####简介
Compass是一个开源的CSS Authoring Framework。

所谓的CSS Framework是指提供了一系列Css样式定义的库，而这里的Authoring Framework则提供了常用的Css标准，方便你用这些标准的代码段去定义Css样式的库。所以这里采用了Authoring，取意你也是作者的含义。

简单的说Compass可以看做是Sass的工具库，因为Compass底层采用的Sass，因为其作者本身也是Sass团队的成员。

所以在compass的基础上开发css效率将有本质上的提升。

####安装和使用
因为Sass是基于Ruby的，所以Compass也是需要Ruby环境支持的。

	gem install compass
	
查看当前版本

	compass version

查看帮助
	
	compass help

创建一个基于compass的项目。

	compass create <your-project>

开启compass自动监视，当sass文件发生有效修改时compass会自动将sass语法编译为css语法写入对应的css文件。

	compass watch

编译，将项目目录下的sass文件编译后写入对应的css文件。
	
	compass compile
	

####模块
compass提供五个模块，每个模块对应不同的功能如下表。

|模块名称|模块作用
|:--|:--
|css3| 常用css属性模块
|layout| 提供布局模块
|reset| 浏览器样式重置模块
|typography| 样式排版模块
|utilities| 其他工具模块 

比如我们想引用css3模块绘制25像素圆角div，就可以使用如下sass代码。

```sass
@import compass/css3
#border-radius
  +border-radius(25px)
```

compass会编译生成如下css

```css
#border-radius {
  -moz-border-radius: 25px;
  -webkit-border-radius: 25px;
  border-radius: 25px;
}
```

####函数
除了模块外，compsass还提供了一系列函数。

这些函数无需引用任何模块，直接调用即可。

如下将`id = example`的`div`下所有的`block`元素添加边框，所有的`inline`元素设置为红色。

```
.example
  #{elements-of-type(block)}
    border: 1px solid #777777
    margin: 1em 3em
  #{elements-of-type(inline)}
    color: #cc0000
```

compass将会编译如上文件为

```css
.example address, .example article, .example aside, .example blockquote, .example center, .example dir, .example div, .example dd, .example details, .example dl, .example dt, .example fieldset, .example figcaption, .example figure, .example form, .example footer, .example frameset, .example h1, .example h2, .example h3, .example h4, .example h5, .example h6, .example hr, .example header, .example hgroup, .example isindex, .example main, .example menu, .example nav, .example noframes, .example noscript, .example ol, .example p, .example pre, .example section, .example summary, .example ul {
  border: 1px solid #777777;
  margin: 1em 3em;
}
.example a, .example abbr, .example acronym, .example audio, .example b, .example basefont, .example bdo, .example big, .example br, .example canvas, .example cite, .example code, .example command, .example datalist, .example dfn, .example em, .example embed, .example font, .example i, .example img, .example input, .example keygen, .example kbd, .example label, .example mark, .example meter, .example output, .example progress, .example q, .example rp, .example rt, .example ruby, .example s, .example samp, .example select, .example small, .example span, .example strike, .example strong, .example sub, .example sup, .example textarea, .example time, .example tt, .example u, .example var, .example video, .example wbr {
  color: #cc0000;
}
```