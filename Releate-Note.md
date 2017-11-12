# Releate Note

软件经过各位使用者的使用和提出的建议，已经升级完善了很多。以下显示版本更替信息

### V3.5

* 增加了比较多的查询字段
* 增加了一些收集字段，e.g.摘要
* 将数据存储转成sqlite数据库，原先的excel方式以后再重新补充。
* fixbug:修复因为没登录导致一条请求没有请求到的bug.

### V3.0

* 解决了由于网站升级需要注册登录账号才能查询的问题。
* 实现了自动验证码识别

### V2.0

* 使用scrapy框架爬取
* 大幅度缩减代码
* 加快了爬取速度
* FixBug: 解决了首次爬取总是失败的问题
* 详细原理：http://blog.csdn.net/will4906/article/details/72625164

### V1.0

* 使用selenium模拟爬取
* javascript解析
* 简单介绍：csdn博客：http://blog.csdn.net/will4906/article/details/68955619