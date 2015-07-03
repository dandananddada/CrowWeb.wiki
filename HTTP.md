Http是应用于万维网的网络传输协议。

参考资料
[HTTP Made Really Easy](http://www.jmarshall.com/easy/http/#httpspec)
[HTTP Watch](http://www.httpwatch.com/httpgallery/)

####HTTP

http(Hypertext Transfer Protocol)超文本传输协议是一种网络协议用于Web端传输数据和文件。

浏览器可以看做是http的客户端(client)，它向服务端(server)发出请求 ，服务端会接受请求并响应反馈给客户端。

默认情况下，http servere是监听80端口来处理http请求的。

####资源

http用来传输资源，不仅仅是文件。资源是一串可以通过URL唯一标识的信息，文件是最常见的资源，资源也可以是动态的查询结果，也可以是CGI脚本或者其他内容。

资源可以理解为文件或者服务端反馈的脚本。

####http结构

http协议采用c/s(client-server)方式进行数据的传输，首先客户端会打开一个链接然后向服务端发出一个http请求，服务端接受请求后会返回一个响应的信息，通常这个信息包含请求的资源，之后服务端就会关闭链接。

需要注意http是一个无状态的协议，也就是服务端不会记录客户端任何的状态信息。

http中请求和响应的报文格式是类似的，大多数报文都包含如下内容：

1. initial line

2. header line

3. blank line

4. message body

#####initial line

**请求报文initial line**

请求报文中initial line由三部分组成，每部分之间通过空格分隔，分别是请求方法，请求路径以及http版本。



```html
GET /path/to/file/index.html HTTP/1.0
```


**响应报文initial line**

响应报文的initial line也由三部分组成，每部分之间通过空格分隔，分别是http版本，响应状态吗以及状态码描述。

```html
HTTP/1.0 200 OK
```

**状态码说明**

|状态码|状态码类别|类别说明
|:--|:--|:--
|1xx|informational|服务端接收到请求，但仍在处理中并没有完成
|2xx|successful|服务器成功处理请求
|3xx|redirection|请求处理完成，但客户端需要从其他位置获取资源
|4xx|client error|客户端错误
|5xx|server error|服务端错误

**常见状态码**

|状态码|状态码描述|说明
|:--|:--|:--
|200|OK|请求成功
|301|Moved Permanently|永久重定向
|302|Moved Temporarily|临时重定向
|303|See Other|重定向
|304|Not Modified|从缓存读取
|401|CheckUpDown|未授权
|404|Not Found|资源不存在
|500|Server Error|服务器错误
|503|Service unavailable|服务不可用


#####header linse

header linse用来提供关于请求和响应报文的一些描述信息，一般以键值对的方式展现。

```html
User-Agent: Mozilla/5.0 (Windows NT 6.3; WOW64; Trident/7.0; rv:11.0) like Gecko
```

一些应用需要自定义header来添加相关的描述，这个时候需要在header的名称前加一个前缀`X-`。

```html
X-Powered-By: ASP.NET
X-AspNet-Version: 4.0.30319
```

#####message body
message body就是客户端请求到的资源数据，在请求报文中这部分就是需要传递到后太的用户输入的数据或文件。

####http method

http方法主要有 get、post、head

#####get

get是最常用的http方法，可以通过uri直接访问资源。

#####post

post请求用来向服务端传输数据，post请求和get请求的区别在于：

1. 通常有额外的header用来描述message body比如`Content-Type`和`Content-Length`。

2. post请求的uri通常是一段处理请求数据的代码，而不是直接访问的静态文件。

3. post请求响应的内容通常都是动态输出的，而不是一个静态的文件。

最常用的post方法就是提交表单数据到服务器。

#####head

head请求和get请求类似，不同的是head请求只需要服务端返回响应报文中的header即可。当你不需要文件内容的时候可以使用head方法。
