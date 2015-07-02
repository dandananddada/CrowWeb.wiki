####Bootstrap

[Bootstrap官网](http://getbootstrap.com/)

[Bootstrap中文网](http://www.bootcss.com/)

**HTML5文档类型**

Bootstrap使用到的某些HTML元素和CSS属性需要将页面设置为HTML5文档类型。在你项目中的每个页面都要参照下面的格式进行设置。

**移动设备优先**

在Bootstrap 2中，我们对框架中的某些关键部分增加了对移动设备友好的样式。而在Bootstrap 3中，我们重写了整个框架，使其一开始就是对移动设备友好的。

**响应式图片**

通过添加`.img-responsive` class可以让Bootstrap 3中的图片对响应式布局的支持更友好。其实质是为图片赋予了`max-width: 100%;`和`height: auto;`属性，可以让图片按比例缩放，不超过其父元素的尺寸。

**排版和链接**

Bootstrap设置了全局样式，包括显示、排版和链接。

#####基本页面

```html
<html>
<head>
	<meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
	<title>helloBootstrap</title>
	<link rel="stylesheet" type="text/css" href="bootstrap/css/bootstrap.min.css"/>
	<link rel="stylesheet" type="text/css" href="css/main.css"/>
</head>

<body>
	<header>
		<div class="navbar-wapper">
			<div class="container">

			</div>
		</div>
	</header>
</body>
</html>
```

#####栅格系统

栅格系统用于通过一系列的行（row）与列（column）的组合创建页面布局，你的内容就可以放入创建好的布局中。

```html
<div class="row"> 
	<div class="col-md-6">.col-md-6</div>
	<div class="col-md-6">.col-md-6</div> 
</div>
```

小屏幕设备上用`.col-xs-*`，左侧偏移像素用`.col-md-offset-*`，其中`*`为数字

```html
<div class="row">
	<div class="col-md-4">.col-md-4</div>
	<div class="col-md-4 col-md-offset-4">.col-md-4 .col-md-offset-4</div>
</div>
```

#####排版

HTML中的所有标题标签，从`<h1>` 到 `<h6>` 均可用。另外，还提供了`.h1` 到`.h6`，为的是给inline属性的文本赋予标题的样式。

在标题内还可以包含`<small>`标签或.small元素，可以用来标记副标题。
```html
<h1>h1. Bootstrap heading <small>Secondary text</small></h1>
<h3>h3. Bootstrap heading <small>Secondary text</small></h3>
```
Bootstrap将全局`font-size`设置为14px，`line-height`为1.428。这些属性直接赋给`<body>`和所有段落元素。另外，`<p>`（段落）还被设置了等于1/2行高的底部外边距（margin）。

通过添加.lead可以让段落突出显示。

```html
<p class="lead">...</p>
```

使用<small>标签包裹，其内的文本将被设置为父容器字体大小的85%。通过增加<strong>加强字体，通过<em>添加斜体
对齐class

```html
<!--对齐-->
<p class="text-left">Left aligned text.</p> 
<p class="text-center">Center aligned text.</p> 
<p class="text-right">Right aligned text.</p>

<!--强调-->
<p class="text-muted">...</p> 
<p class="text-primary">...</p>
<p class="text-success">...</p>
<p class="text-info">...</p>
<p class="text-warning">...</p>
<p class="text-danger">...</p>
```

缩略语 abbr

```html
<abbr title="attribute">attr</abbr>
```

地址 address

```html
<address> <strong>Full Name</strong><br> <a href="mailto:#">first.last@example.com</a> </address>
```

引用

```html
<blockquote> <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Integer posuere erat a ante.</p> </blockquote>
```

无样式列表

```html
<ul class="list-unstyled"> <li>...</li> </ul>
```

内联样表

```html
<ul class="list-inline"> <li>...</li> </ul>
```

描述

```html
<dl> <dt>...</dt> <dd>...</dd> </dl>
```

水平样式描述

```html
<dl class="dl-horizontal"> <dt>...</dt> <dd>...</dd> </dl> 
```

#####代码

内联代码

在正文中通过`<code>`标签包裹内联样式的代码片段。

基本代码块

多行代码可以使用`<pre>`标签。为了正确的展示代码，注意将尖括号做转义处理。


#####图片

为`<img>`元素增加不同的class，就可以轻松的改变其样式。


#####表格

基本表格

```html
<table class="table"> ... </table>
```

条纹表格

利用`.table-striped`可以给`<tbody>`之内的每一样增加斑马条纹样式。

带边框的表格

利用`.table-bordered`为表格和其中的每个单元格增加边框。

鼠标悬浮

利用`.table-hover`可以让`<tbody>`中的每一行响应鼠标悬停状态。

紧缩表格

利用`.table-condensed`可以让表格更加紧凑，单元格中的内部（padding）均会减半。

为行或单元格设置颜色

```html
<tr class="active">...</tr> 
<tr class="success">...</tr> 
<tr class="warning">...</tr> 
<tr class="danger">...</tr>
```

#####表单

单独的表单控件会被自动赋予一些全局样式。所有的设置了`.form-control`的`<input>`、`<textarea>`和`<select>`元素都将被默认设置为`width: 100%;`。将label和前面提到的这些控件包裹在`.form-group`中可以获得最好的排列。

```html
<form role="form"> 
	<div class="form-group">
		<label for="exampleInputEmail1">Email address</label> 
		<input type="email" class="form-control" id="exampleInputEmail1" placeholder="Enter email"> 
	</div> 
	<div class="form-group"> 
		<label for="exampleInputPassword1">Password</label> 
		<input type="password" class="form-control" id="exampleInputPassword1" placeholder="Password"> 
	</div>
	<div class="form-group"> 
		<label for="exampleInputFile">File input</label> 
		<input type="file" id="exampleInputFile"> <p class="help-block">Example block-level help text here.</p> 
	</div> 
	<div class="checkbox"> 
		<label> <input type="checkbox"> Check me out </label>
	</div> 
	<button type="submit" class="btn btn-default">Submit</button> 
</form>
```

内联表单

为`<form>`元素添加`.form-inline`可使其内容左对齐并且表现为`inline-block`级别的控件。

```html
<form class="form-inline" role="form">
	<div class="form-group">
		<label class="sr-only" for="exampleInputEmail2">Email address</label> 
		<input type="email" class="form-control" id="exampleInputEmail2" placeholder="Enter email"> 
	</div> 
	<div class="form-group">
		<label class="sr-only" for="exampleInputPassword2">Password</label> 
		<input type="password" class="form-control" id="exampleInputPassword2" placeholder="Password"> 
	</div> 
	<div class="checkbox">
		<label> <input type="checkbox"> Remember me </label> 
	</div> 
	<button type="submit" class="btn btn-default">Sign in</button> 
</form>
```

水平排列表单

通过为表单添加`.form-horizontal`，并使用Bootstrap预置的栅格class可以将label和控件组水平并排布局。

这样做将改变`.form-group`的行为，使其表现为栅格系统中的行（row）。

文本输入框

```html
<input type="text" class="form-control" placeholder="Text input"> 
<textarea class="form-control" rows="3"></textarea>
```

Radio和CheckBox

```html
<div class="checkbox"> 
	<label> <input type="checkbox" value=""> Option one is this and that&mdash;be sure to include why it's great </label> 
</div>
<div class="radio"> 
	<label> <input type="radio" name="optionsRadios" id="optionsRadios1" value="option1" checked> Option one is this and that&mdash;be sure to include why it's great </label> 
</div> 
<div class="radio"> 
	<label> <input type="radio" name="optionsRadios" id="optionsRadios2" value="option2"> Option two can be something else and selecting it will deselect option one </label> 
</div> 
```

inline checkbox和radio

通过将.checkbox-inline 或 .radio-inline应用到一系列的checkbox或radio控件上，可以使这些控件排列在一行 。
 

```html
<label class="checkbox-inline"> <input type="checkbox" id="inlineCheckbox1" value="option1"> 1 </label> <label class="checkbox-inline"> <input type="checkbox" id="inlineCheckbox2" value="option2"> 2 </label> <label class="checkbox-inline"> <input type="checkbox" id="inlineCheckbox3" value="option3"> 3 </label>
```

Select下拉框

```html
<select class="form-control"> 
	<option>1</option> 
	<option>2</option> 
	<option>3</option> 
</select> 
```

在水平布局的表单中，如果需要将一行纯文本放置于label的同一行，为`<p>`元素添加`.form-control-static`即可。

```html
<div class="form-group"> 
	<label class="col-sm-2 control-label">Email</label> 
	<div class="col-sm-10"> 
		<p class="form-control-static">email@example.com</p>
	</div>
</div>
```

禁用输入框

为输入框设置disabled属性可以防止用户输入，并能改变一点外观，使其更直观。

```html
<input class="form-control" id="disabledInput" type="text" placeholder="Disabled input here..." disabled>
```

状态校验

Bootstrap对表单控件的校验状态，如error、warning和success状态，都定义了样式。使用时，添加.has-warning、.has-error或.has-success到这些控件的父元素即可。

```html
<div class="form-group has-success">
	<label class="control-label" for="inputSuccess">Input with success</label> 
	<input type="text" class="form-control" id="inputSuccess">
</div>
<div class="form-group has-warning"> 
	<label class="control-label" for="inputWarning">Input with warning</label> 
	<input type="text" class="form-control" id="inputWarning"> 
</div>
<div class="form-group has-error"> 
	<label class="control-label" for="inputError">Input with error</label> 
	<input type="text" class="form-control" id="inputError"> 
</div>
```

#####按钮

```html
<button type="button" class="btn btn-default">Default</button>
<button type="button" class="btn btn-primary">Primary</button>
<button type="button" class="btn btn-success">Success</button>
<button type="button" class="btn btn-info">Info</button>
<button type="button" class="btn btn-warning">Warning</button>
<button type="button" class="btn btn-danger">Danger</button>
<button type="button" class="btn btn-link">Link</button>
```

使用`.btn-lg、.btn-sm、.btn-xs`可以获得不同尺寸的按钮

```html
<p> <button type="button" class="btn btn-primary btn-lg">Large button</button></p> 
<p> <button type="button" class="btn btn-primary">Default button</button></p> 
<p> <button type="button" class="btn btn-primary btn-sm">Small button</button></p> 
<p> <button type="button" class="btn btn-primary btn-xs">Extra small button</button></p>
```

激活按钮

```html
<button type="button" class="btn btn-primary btn-lg active">Primary button</button> 
<button type="button" class="btn btn-default btn-lg active">Button</button>
```

禁用

为`<button>`添加disabled属性。

```html
<button type="button" class="btn btn-lg btn-primary" disabled="disabled">Primary button</button> <button type="button" class="btn btn-default btn-lg" disabled="disabled">Button</button>
```

将HTML标签转换为按钮

```html
<a class="btn btn-default" href="#" role="button">Link</a> 
<button class="btn btn-default" type="submit">Button</button> 
<input class="btn btn-default" type="button" value="Input"> 
<input class="btn btn-default" type="submit" value="Submit">
```

#####工具Class

关闭按钮

```html
<button type="button" class="close" aria-hidden="true">&times;</button>
```

下拉按钮

```html
<span class="caret"></span>
```

设置浮动

```html
<div class="pull-left">...</div> <div class="pull-right">...</div>
```

居中

```html
<div class="center-block">...</div>
```

清除浮动

```html
<div class="clearfix">...</div>
```

显示隐藏内容

```html
<div class="show">...</div> <div class="hidden">...</div>
```

#####响应式导航

```html
<header>
	<div class="navbar navbar-default navbar-fixed-top yourCss">
		<div class="container">
			<div class="navbar-header">
				<button type="button" class="navbar-toggle" data-toggle="collapse" data-target=".navbar-collapse">
					<span class="icon-bar"></span>
					<span class="icon-bar"></span>
					<span class="icon-bar"></span>
				</button>
				<a class="navbar-brand" href="#">logo</a>
			</div>
			<div class="navbar-collapse collapse">
				<ul class="nav navbar-nav">
					<li class="active"><a href="#">Home</a></li>
					<li><a href="#">1</a></li>
					<li><a href="#">2</a></li>
					<li><a href="#">3</a></li>
					<li><a href="#">4</a></li>
				</ul>
				<ul class="nav navbar-nav navbar-right">
					<li><a href="#">1</a></li>
					<li><a href="#">2</a></li>
					<li class="active"><a href="#">3</a></li>
				</ul>
			</div>
		</div>
	</div>
</header>
```

#####响应式侧栏

```html
<div class="container">
	<div class="row row-offcanvas row-offcanvas-right">
		<!-- 小屏幕下显示右侧栏按钮 -->
		<div class="col-xs-12 col-sm-9">
			<p class="pull-right visible-xs">
				<button type="button" class="btn btn-primary btn-xs" data-toggle="offcanvas">Toggle nav</button>
			</p>
		</div>
		<div class="col-xs-6 col-sm-3 sidebar-offcanvas" id="sidebar" role="navigation">
			<div class="well sidebar-nav">
				<ul class="nav">
					<li>Sidebar</li>
					<li class="active"><a href="#">Link</a></li>
					<li><a href="#">Link</a></li>
					<li><a href="#">Link</a></li>
					<li>Sidebar</li>
					<li><a href="#">Link</a></li>
					<li><a href="#">Link</a></li>
					<li><a href="#">Link</a></li>
					<li>Sidebar</li>
					<li><a href="#">Link</a></li>
					<li><a href="#">Link</a></li>
				</ul>
			</div>
		</div><!--/span-->
	</div><!--/row-->
</div><!--/.container-->
```

#####簡單的頁面
```html
    <!DOCTYPE html>
<html>
	<head>
		<meta charset="utf-8">
		<meta content="Your web description" name="description">
		<meta content="Your web keywords" name="keywords">
		<link rel="stylesheet" href="bootstrap/css/bootstrap.min.css">
		<title>Your webpage title</title>
		<script>
			/*Your script*/
		</script>
	</head>
	<body>
		<header>
			<!-- 导航栏整体 导航栏样式 导航栏行为 -->
			<nav>
				<div class="navbar navbar-inverse navbar-fixed-top">
			        <div class="container">
				        <!-- 导航栏头部Logo&小屏幕下菜单按钮 -->
				        <div class="navbar-header">
				          <button type="button" class="navbar-toggle" data-toggle="collapse" data-target=".navbar-collapse">
				            <span class="icon-bar"></span>
				            <span class="icon-bar"></span>
				            <span class="icon-bar"></span>
				          </button>
				          <a class="navbar-brand" href="#">Project name</a>
				        </div>
				        <!-- 导航栏菜单项&小屏幕下链接到菜单按钮 -->
				        <div class="navbar-collapse collapse">
				          <ul class="nav navbar-nav">
				            <li class="active"><a href="#">Home</a></li>
				            <li><a href="#about">About</a></li>
				            <li><a href="#contact">Contact</a></li>
				            <!-- 二级菜单 -->
				            <li class="dropdown">
				              <a href="#" class="dropdown-toggle" data-toggle="dropdown">Dropdown <b class="caret"></b></a>
				              <ul class="dropdown-menu">
				                <li><a href="#">Action</a></li>
				                <li><a href="#">Another action</a></li>
				                <li><a href="#">Something else here</a></li>
				                <li class="divider"></li>
				                <li class="dropdown-header">Nav header</li>
				                <li><a href="#">Separated link</a></li>
				                <li><a href="#">One more separated link</a></li>
				              </ul>
				            </li>
				          </ul>
				          <!-- 右侧显示菜单项&表单菜单 -->
				          <form class="navbar-form navbar-right">
				            <div class="form-group">
				              <input type="text" placeholder="Email" class="form-control">
				            </div>
				            <div class="form-group">
				              <input type="password" placeholder="Password" class="form-control">
				            </div>
				            <button type="submit" class="btn btn-success">Sign in</button>
				          </form>
				        </div><!--/.navbar-collapse -->
			        </div><!-- end container -->
	    		</div><!-- end navicate -->
    		</nav>
		</header>
		
		<!-- 正文部分 -->
		<article>
			<section>	
				<!-- 大屏幕文本显示区域，可用作轮播器 -->
			    <div class="jumbotron">
			      <div class="container">
			        <h1>Hello, world!</h1>
			        <p>This is a template for a simple marketing or informational website. It includes a large callout called the hero unit and three supporting pieces of content. Use it as a starting point to create something more unique.</p>
			      </div>
			    </div>
		    </section>
		    <article>
		    	<div class="container">
		    		<div class="row">
		    			<div class="col-lg-9">
		    				<section>
			    				<div class="row">
					    			<div class="col-lg-4">
					    				<h2>Heading</h2>
								        <p>Donec id elit non mi porta gravida at eget metus. Fusce dapibus, tellus ac cursus commodo, tortor mauris condimentum nibh, ut fermentum massa justo sit amet risus. Etiam porta sem malesuada magna mollis euismod. Donec sed odio dui. </p>
								        <p><a class="btn btn-default" href="#">View details &raquo;</a></p>
					    			</div>
					    			<div class="col-lg-4">
					    				<h2>Heading</h2>
								        <p>Donec id elit non mi porta gravida at eget metus. Fusce dapibus, tellus ac cursus commodo, tortor mauris condimentum nibh, ut fermentum massa justo sit amet risus. Etiam porta sem malesuada magna mollis euismod. Donec sed odio dui. </p>
								        <p><a class="btn btn-default" href="#">View details &raquo;</a></p>
					    			</div>
					    			<div class="col-lg-4">
					    				<h2>Heading</h2>
								        <p>Donec id elit non mi porta gravida at eget metus. Fusce dapibus, tellus ac cursus commodo, tortor mauris condimentum nibh, ut fermentum massa justo sit amet risus. Etiam porta sem malesuada magna mollis euismod. Donec sed odio dui. </p>
								        <p><a class="btn btn-default" href="#">View details &raquo;</a></p>
					    			</div>
					    		</div><!-- end row -->
				    		</section>
				    		<section>
				    			<div class="row">
					    			<div class="col-lg-4">
					    				<h2>Heading</h2>
								        <p>Donec id elit non mi porta gravida at eget metus. Fusce dapibus, tellus ac cursus commodo, tortor mauris condimentum nibh, ut fermentum massa justo sit amet risus. Etiam porta sem malesuada magna mollis euismod. Donec sed odio dui. </p>
								        <p><a class="btn btn-default" href="#">View details &raquo;</a></p>
					    			</div>
					    			<div class="col-lg-8">
					    				<h2>Heading</h2>
								        <p>Donec id elit non mi porta gravida at eget metus. Fusce dapibus, tellus ac cursus commodo, tortor mauris condimentum nibh, ut fermentum massa justo sit amet risus. Etiam porta sem malesuada magna mollis euismod. Donec sed odio dui. </p>
								        <p><a class="btn btn-default" href="#">View details &raquo;</a></p>
					    			</div>
					    		</div><!-- end row -->
				    		</section>
		    			</div><!-- end lg-12 -->
			    		<aside>	
			    			<div class="col-lg-3">
			    				<nav>
			    					<div class="sidebar-nav">
			    						<ul class="nav">
								            <li>Sidebar1</li>
								            <li class="active"><a href="#">Link</a></li>
								            <li><a href="#">Link</a></li>
								            <li><a href="#">Link</a></li>
								            <li>Sidebar2</li>
								            <li><a href="#">Link</a></li>
								        </ul>
			    					</div>
			    				</nav>
			    			</div><!-- end md-12 -->
			    		</aside>
		    		</div><!-- end row -->
		    	</div><!-- end container -->
		    </article>
		    <hr>
		</article>
		<footer>
			<div class="container">
				<p>&copy; Company 2013</p>
			</div>
		</footer>	
	<!-- 引入所需Css文件 -->
	<script src="js/jquery.js"></script>
    <script src="js/bootstrap.min.js"></script>
	</body>
</html>  	
```