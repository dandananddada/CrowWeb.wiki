
Cascading Style Sheets,串接式排版样式（层叠样式表）。

CSS用于网页美化的设计，可以用于HTML,XHTML,XML 文件中。

CSS排版样式更加完善，且可以独立存档，多个文件共同调用。分为行内排版样式，内嵌排版样式和链接排版样式。


####排版样式分类

##### 行内排版样式

通用样式写法`<p style= "font-size:20pt;color:red;text-align:center">`

在标签内调用style属性设置样式，但是通常规范不允许这么使用。

 `<div> <span>` 排版专用标签

`<div>`是设计正行样式，会自动换行  一般作为区块使用。

`<span>`是只是包含文字，不会自动换行  一般作为内联使用。

区块和内联可以通过display属性相互转换 值block设置为区块，值inline设置为内联。

#####内嵌式排版样式

内嵌式排版样式定义在`<style></style>`之间，而`<style>`必须写在`<head>`里，对于样式较少的页面，或者部分特殊页面会使用此方法。大多数页面都使用外部链接排版样式。

其中有标记定义型，class定义型 ，id定义型。

标记定义型即重写标签样式，会影响整个页面对应的标签样式。

class和id是自定义的外观样式。

标记定义型直接写标签即可，class定义型用.自定义名称，id定义型用#自定义名称。

特别的对于具有相同属性的两个自定义内嵌样式可以采用分组定义型  即用" ,"分开两个样式名，一起定义属性。对于不同属性再分开定义，这是良好的编程习惯。
 

```css
<head>
	<style type=”text/css”>
	P{color:red;background:gray;font-size:22px;}
	.ClassName{color:green;font-size:12px;}
	#IdName{background:yellow;font-weight:bold;}
	.GroupOne..GroupTwo{color:blue;background:black;}
	.GroupOne{text-align:center;font-size:12px;}
	.GroupTwo{text-align:right;font-size:16px;}
	</style>
</head>
```
 
#####外部排版样式

外部排版样式是将css文件作为独立的文件，在相应的要使用的文档用外部排版样式语句调用css。调用语句用`<link>`标签写在`<head>`标签里。

```html
<link rel="stylesheet" type="text/css" href=URL />
<style type="text/css">		@import "style.css"		</style>
```

在外部排版样式编辑的css文件中会使用Html自带的标签（元素）、自定义的结构标签（xml标签）、ID（#IDName）、class（.ClassName）、以及各种符合标签（选择器）。 

####标签属性和值

#####文字属性

文字属性为html页面显示的字体效果，包括字体样式（加粗 斜体）大小 类型 大小 等。

|属性名称|	属性值|	属性效果|
|:---|:---|:---|
|font-style|	normal|	正常显示|
||	italic|	斜体|
|font-variant|	normal	|正常显示|
||small-caps	|英文大小写字母同宽|
|font-weight	|normal|	正常显示|
||bold|	粗体|
|font-size|	像素、百分比|	字体大小|
|font-family| 字体名称	| 字体类型| 

#####文本属性

|属性名称|	属性值|	属性效果|
|:---|:---|:---|
|color	|十六进制、颜色名、三原色|	字体颜色|
|letter-spacing|	normal|	正常显示|
||长度	|文本间长度间隔|
|word-spacing	|normal|	正常显示|
||	数字	|单词间长度间隔|
|white-space|	normal	|正常显示|
|	|pre|按代码中样式显示|
|	|nowrap|	无换行|
|text-align	|center|	居中|
|	|left	|居左|
|	|right	|居右|
|text-decoration|	normal	|正常显示|
||	underline	|加下划线|
||	overline|	加顶线|
||	line-through|	加删除线|
|text-indent|	百分比|	首行缩进占行比例|
||像素长度|	首行缩进像素距离|
|line-height	|百分比|	行高对应字符高度百分比|
||	像素长度|	行高为像素高度|
|vertical-align|	sub|	设置文字为下标|
||super|	设置文字为上标|
|	|top	|元件向上靠齐|
|	|middle	|元件中间靠齐|
|	|bottom	|元件向下靠齐|
	
#####背景属性

|属性名称|	属性值|	属性效果|
|:---|:---|:---|
|background-attachment|	scroll	|图像随滚动条滚动|
||	fixed|	图像固定于窗体静止不动|
|background-color|	十六进制 颜色名 三原色	|背景有颜色|
|	|transparent	|背景无颜色|
|background-image|  	URL（"url/bg.jpg"）|	背景图像路径|
|background-position|	top left right bottom center 及任2者组合|	设置图像的位置|
|background-repeat|	repeat|	图片填满整个背景|
||	repeat-x	|图片填满x轴|
||	repeat-y	|图片填满y轴|
||	no-repeat|	图片不重复|

#####列表属性

|属性名称|	属性值|	属性效果|
|:---|:---|:---|
|list-style-type	|none	|无符号|
||	circle	|空心小圆点|
||	disc	|实心小圆点|
||	square	|实心小方块|
||	decimal	|1 2 3|
||	lower-roman	|i ii iii|
||	upper-roman	|I II III|
||	lower-alpha	|a b c d e|
||	upper-alpha	|A B C D E|
|list-style-position|	inside	|清单项目右移|
||	outside|	正常显示|
|list-style-image|	URL(url/image.jpg)	|列表序号为图像|

#####边框属性
|属性名称|	属性值|	属性效果|
|:---|:---|:---|
|border-color	|十六进制 颜色名 三原色|	边框颜色
|border-style	|dotted	|点线
||	dashed|	虚线
||	solid|实线
||	double|	双线
|border-width	|长度|	边框宽度
|padding-bottom	|长度/百分比	|向内填充底部
|padding-left	|长度/百分比	|向内填充左边
|padding-right	|长度/百分比|	向内填充右边
|padding-top	|长度/百分比	|向内填充上部
|margin-bottom|	长度/百分比|	向外填充底部
|margin-left|	长度/百分比|	向外填充左边
|margin-right	|长度/百分比	|向外填充右边
|margin-top	|长度/百分比|	向外填充上部

#####区块 浮动 定位
|属性名称|	属性值|	属性效果|
|:---|:---|:---|
|区块|
|width|	像素/百分比/auto	|区块宽度|
|height|	像素/百分比/auto|	区块高度|
|min-height max-height	|像素/百分比/auto|	区块高度最大和最小限度
|min-width max-width	|像素/百分比/auto	|区块宽度最大和最小限度
|浮动|
|float|	none	|正常显示|
||	left/right	|位于页面左/右|
|clear|	none	|允许左右浮动|
||	left/right	|不允许左/右浮动|
||	both|	不允许浮动|
|定位|
|position|	relative|	相对定位|
||absolute	|绝对定位|
||	static|	静态定位|
||	fixed|	固定定位|
|left	|像素/百分比/auto	|以基准点定位居左
|right	|像素/百分比/auto	|以基准点定位居右
|top|	像素/百分比/auto|	以基准点定位居上
|bottom	|像素/百分比/auto	|以基准点定位居下
|z-index|	数字/auto	|叠加高度


#####溢出 滚动条
<table>
	<tr>
		<th>属性名称</th>
		<th>属性值</th>
		<th>属性效果</th>
	</tr>
	<tr>
		<td colspan="3">溢出</td>
	</tr>
	<tr>
		<td rowspan="3">overflow</td>
		<td>visible</td>
		<td>不切除内容 不添加滚动条</td>
	</tr>
	<tr>
		<td>hidden</td>
		<td>隐藏超出尺寸的内容</td>
	</tr>
	<tr>
		<td>scroll</td>
		<td>总是显示滚动条</td>
	</tr>
	<tr>
		<td>overflow-x overflow-y</td>
		<td>属性同上</td>
		<td>针对于x/y轴分别设定</td>
	</tr>
	<tr><td>scrollbar-3dlight-color		</td> <td rowspan="8">颜色名称/十六进制</td>	 <td>滚动条亮边框</td></tr>
	<tr><td>scrollbar-highlight-color	</td>	 <td>滚动条亮边框	滚动条3D 界面亮边</td></tr>
	<tr><td>scrollbar-face-color		</td>	 <td>滚动条亮边框滚动条3D 表面</td></tr>
	<tr><td>scrollbar-arrow-color		</td>	 <td>滚动条亮边框	滚动条方向箭头</td></tr>
	<tr><td>scrollbar-shadow-color		</td>	 <td>滚动条亮边框	滚动条3D 暗边</td></tr>
	<tr><td>scrollbar-darkshadow-color	</td>	 <td>滚动条亮边框滚动条暗边框</td></tr>
	<tr><td>scrollbar-base-color		</td>	 <td>滚动条亮边框滚动条基准颜色</td></tr>
	<tr><td>scrollbar-track-color		</td>	 <td>滚动条亮边框	滚动条的拖动区域</td></tr>

</table>

#####链接 光标 Dhtml  缩放

<table>
	<tr>
		<th>属性名称</th>
		<th>属性值</th>
		<th>属性效果</th>
	</tr>
	<tr>
		<td colspan="3">链接</td>
	</tr>
	<tr>
		<td>a:link</td>
		<td rowspan="4">定义其他标签属性和值</td>
		<td>超链接尚未被点选时的状态</td>
	</tr>
	<tr>
		<td>a:visited</td>
		<td>超链接已经被点选后的状态</td>
	</tr>
	<tr>
		<td>a:active</td>
		<td>超链接被点击时的状态</td>
	</tr>
	<tr>
		<td>a:hover	</td>
		<td>鼠标停留在超链接时的状态</td>
	</tr>
	<tr>
		<td colspan="3">光标</td>
	</tr>
	<tr>
		<td rowspan="8">cursor</td>
		<td>auto</td>
		<td>光标是手指</td>
	</tr>
	<tr>
		<td>crosshair</td>
		<td>光标是十字</td>
	</tr>
	<tr>
		<td>default</td>
		<td>光标是箭头</td>
	</tr>
	<tr>
		<td>hand/pointer</td>
		<td>光标是手型</td>
	</tr>
	<tr>
		<td>move</td>
		<td>光标是移动符号</td>
	</tr>
	<tr>
		<td>text</td>
		<td>光标是输入文字的符号</td>
	</tr>
	<tr>
		<td>wait</td>
		<td>光标是漏斗</td>
	</tr>
	<tr>
		<td>help</td>
		<td>光标是帮助</td>
	</tr>
	<tr>
		<td>behavior</td>
		<td>url("url/files.dhtml")</td>
		<td>引用dhtml动态效果</td>
	</tr>
	<tr>
		<td>zoom</td>
		<td>百分比/浮点</td>
		<td>放大缩小</td>
	</tr>
</table>


#####滤镜

<table>
	<tr>
		<th>属性名称</th>
		<th>属性值</th>
		<th>属性效果</th>
	</tr>
	<tr>
		<td colspan="3">Alpha，对象透明度</td>
	</tr>
	<tr>
		<td>opacity</td>
		<td>0-100</td>
		<td>对象的透明度</td>
	</tr>
	<tr>
		<td>style</td>
		<td>1 2 3</td>
		<td>滤镜样式</td>
	</tr>
	<tr>
		<td colspan="3">Blur，对象模糊度</td>
	</tr>
	<tr>
		<td>direction</td>
		<td>0-360</td>
		<td>模糊角度</td>
	</tr>
	<tr>
		<td>strength</td>
		<td>数字</td>
		<td>模糊模糊度</td>
	</tr>
	<tr>
		<td colspan="3">Glow，对象发光</td>
	</tr>
	<tr>
		<td>color</td>
		<td>颜色值</td>
		<td>发光色</td>
	</tr>
	<tr>
		<td>strength</td>
		<td>数字</td>
		<td>反光区域厚度</td>
	</tr>
	<tr>
		<td colspan="3">Shadow，对象阴影</td>
	</tr>
	<tr>
		<td>color</td>
		<td>颜色值</td>
		<td>阴影颜色</td>
	</tr>
	<tr>
		<td>direction</td>
		<td>0-360</td>
		<td>阴影方向</td>
	</tr>
</table>


####定义选择器
#####ID及其选择器
每个ID 在一个页面中只能使用一次,作为某个元素的唯一标识符.一般情况下,ID 只用于页面的唯一元素,如页眉,主导航条,布局区块等。

ID选择器 在html标签下紧接ID定义，只有在对应的标签下使用定义的ID才会有相应的效果。

```css
 /*适合所有h2 标题*/       h2{ color:# 333; font-size:16px;} 
 /*只适合title 的h2 标题*/  h2#title { color:# eee; }
```

```html
<h2>Title Of My Article</h2>
```

#####class及其选择器
和ID不同，一个class可以无数次的应用在一张页面里，同样class和ID一样可以形成选择器，效果同ID，只有在相应的标签下才会有对应的效果。

```html
<ul id=”drinks”>
<li class=”mix”>Beer</li>
<li class=”mix”>Spirtis</li>
<li class=”hot”>Cola</li>
<li class=”hot”>Lemonade</li>
</ul>
```

```css
ul#drinks {
color:FF6600;
}
.mix {
Color:# 999999;
}
.hot {
Color:# 333333;
}
```

#####分组和继承

分组：对于具有一定相同属性的几个样式。可以将样式的名称用逗号间隔，写在一起一同定义相同的规则。再分别定义不同的规则。

继承：对于重叠多个样式的字符，具有两个样式。即离他近的样式规则和离他远的样式规则。对于这种现象就仿佛近的样式在保持自己的定义的同时继承了远的样式的定义，具有了两种样式。

#####上下文选择器

又叫后台选择器，将两个样式名用空格间开写在一起，并定义规则。可以看做是class选择器和ID选择器的拓展。

效果一样，是指字符满足同时在这两个样式名下时才具有样式，且两个样式名必须满足定义时的先后顺序。
 
```html
<h1>Title Of<i> My</i> Article</h1>
```

```css
h1{
Color: #ccc;
 
}
i {
Color:# 000;
}
/*使用上下文选择器*/
h1 I {
Color:# 000;
}
```
 
#####子类选择器

即一个样式定义了几个不同的子样式，在使用该样式时选择其中一个子样式。
 
```html
<div class="box">Box</div>
<div class="box box1">Box1</d iv>
<div class="box box2">Box2</d iv>
```
```css
.box{ color:red;}
.box1{font-weight:bold;}
.box2 {font-style:italic;}
```

#####其他选择器
 类型选择器：就是给html原代的标签（标签又叫做元素）定义样式。
 
伪类：某些标签的子属性也具有相应的值，对于标签子属性的样式的定义叫做伪类。

```css
a:link{color:blue;}      	input:focus{background-color:yellow;}
```

通用选择器：所有字符都可以使用的样式 	如*{padding:0; margin:0;}

#####其他说明

1. 常用长度单位

		`px`像素

		`%`百分比
		
2. 颜色的三种表示方法
		
		`color:#ff000`十六进制
		`rgb(255,0,0)`三原色
		`color:red`颜色名

3. 优先级

	对于引用多个外部链接的样式，最后引用的优先级最高

#####Css外部排版样式常见定义汇总

|css样式定义|	作用	|实例
|:--|:--|:--
|`labelName{content:style；}`|	定义html原始标签的样式	|`p{color:red;}`
|`#IdName{content:style;}`|	自定义的唯一使用的样式|`#A{color:red;}`
|`ClassName{content:style}`	|自定义的多次使用的样式|	.A{color:red;}|
|`*NameOne *NameTwo{ Content:style; }`|	上下文选择器，满足`*NameTwo`在`*NameOne`下时，实现样式|`#A .B{color:red;}`
|`*NameOne,*NameTwo{ Content:style; } *NameOne{content:style;} *NameTwo{content:style;}`|分组定义型,对于具有相同样式的两个定义可以写在一起，不同的样式在分别定义|	`.A,.B{color:red;} .A{font-size:12px;} .B{font-size:16px;}`|
|`*Name{content:style} *Name1{content:style} *Name2{content:style} <adopt*="Name Name*">`|子类选择器,在调用父定义后，选择一个子定义，将显示选择自定义的样式.|	`.A{color:black;} .A1{color:red;} .A2{color:blue;} <class="A A3">`
|`<div adopt*="*"><*> content</*></div>` |	区块，区块内可以调用其他样式|`<div class="A"><p> A block</p></div>`
|`DivLabel{content:style;} <DivLabel> <*>content<*> <DivLabel>`|自定义标签,源自Xml，可以自定义标签及其样式从而实现代码样式的结构化|`A{color:red;} <a> <p>Red font</p> </a>`|
|`label:attribute {content:style;}` |伪类，对标签属性样式的定义|	`A:a{color:red;}`

