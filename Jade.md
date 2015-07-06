####简介

[官方网站](http://jade-lang.com/)

Jade是一门用来生成html模板的简单语言。它有如下特性

1. 生成html文件

2. 支持动态生成代码

3. 可复用

如下Jade代码 
```jade
doctype html
	html(lang="en")
	  head
	    title= pageTitle
	    script(type='text/javascript').
	      if (foo) {
	         bar(1 + 5)
	      }
	  body
	    h1 Jade - node template engine
	    #container.col
	      if youAreUsingJade
	        p You are amazing
	      else
	        p Get on it!
	      p.
	        Jade is a terse and simple
	        templating language with a
	        strong focus on performance
	        and powerful features.		
```
编译后可生成html代码

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <title>Jade</title>
    <script type="text/javascript">
      if (foo) {
         bar(1 + 5)
      }
    </script>
  </head>
  <body>
    <h1>Jade - node template engine</h1>
    <div id="container" class="col">
      <p>You are amazing</p>
      <p>
        Jade is a terse and simple
        templating language with a
        strong focus on performance
        and powerful features.
      </p>
    </div>
  </body>
</html>
```

####安装和使用
Jade通过npm安装

	npm install -g jade

查看当前版本

	jade --version
	
查看帮助

	jade --help

编译jade文件为html文件

	jade jade-to-html.jade

	
####常用语法

#####基本语法
```jade
doctype html
html
  head
    title my jade template
  body
    h1 Hello World
```
```html
<!DOCTYPE html>
<html>
  <head>
    <title>my jade template</title>
  </head>
  <body>
    <h1>Hello World</h1>
  </body>
</html>
```

#####选择器

```jade
#content
  .block
    input#bar.foo1.foo2
```

```html
<div id="content">
  <div class="block">
    <input id="bar" class="foo1 foo2"/>
  </div>
</div>
```

#####嵌套

```jade
ul#books
  li
    a(href="#book-a") Book A
  li
    a(href="#book-b") Book B
```

```html
<ul id="books">
  <li><a href="#book-a">Book A</a></li>
  <li><a href="#book-b">Book B</a></li>
</ul>
```

#####文本

```jade
p.
  foo bar
  hello world
```

```html
<p>
  foo bar
  hello world
</p>
```

#####属性

```jade
input(type="text", placeholder="your name")
input(checked=true, disabled=false)
```

```html
<input type="text" placeholder="your name"/>
<input checked="checked"/>
```

#####注释

```jade
// single line comment
//- invisible single line comment
```

```html
<!-- single line comment-->
```
#####条件判断
`if else`
```jade
if name == "Bob"
  h1 Hello Bob
else
  h1 My name is #{name}
```

```json
{"name": "Bob"}
```

```html
<h1>Hello Bob</h1>
```
`unlsee`
```jade
unless errors
  p no errors
```

```json
{"errors": false}
```

```html
<p>no errors</p>
```
`cese`

```jade
case name
  when "Bob"
    p Hi Bob!
  when "Alice"
    p Howdy Alice!
  default
    p Hello #{name}!
```

```json
{"name": "Bob"}
```

```html
<p>Hi Bob!</p>
```

#####循环判断
`for`
```jade
ul
  for book in books
    li= book
  else
    li sorry, no books!
```

```json
{"books": []}
```

```html
<ul>
  <li>sorry, no books!</li>
</ul>
```

`each`
```jade
select
  each book, i in books
    option(value=i) Book #{book}
```

```json
{"books": ["A", "B", "C"]}
```

```html
<select>
  <option value="0">Book A</option>
  <option value="1">Book B</option>
  <option value="2">Book C</option>
</select>
```

#####mixin(类似函数)
```jade
mixin book(name)
  div&attributes(attributes)= name
  
+book("Book A")#first
+book("Book B")(title="book b")
+book("Book C").last
```
```html
<div id="first">Book A</div>
<div title="book b">Book B</div>
<div class="last">Book C</div>
```