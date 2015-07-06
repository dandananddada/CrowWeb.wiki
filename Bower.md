

####介绍

[官网](http://bower.io/)
	
Bower是一个Web端的包管理工具。

简单的说你可以通过bower去下载一些web资源文件，比如jqueyr、bootstrap。

####安装和使用
bower通过npm进行安装。

	npm install -g bower

查看bower的帮助。

	bower help

创建bower配置文件。

	bower init

通过bower获取web资源，bower会将对应的资源文件下载到`bower_components`目录下。

	bower install <package>

	bower install jquery


在浏览器中打开某package官网。

	bower home <package>

查询某package。

	bower search <package>

更新某package。

	bower update <package>

删除某package。
	
	bower uninstall <package>