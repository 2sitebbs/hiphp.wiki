Welcome to the hiphp wiki!

## 使用步骤
* 到release页面下载最新版本：https://github.com/2sitebbs/hiphp/releases
* 将压缩包上传到服务器，解压之后，进入目录：v1.0/admin/db/
* 将schema_init.sql里的sql脚本，导入到用来做测试的MySQL数据库中（它将创建一个名为user的表并插入两条数据）
* 再分别进入目录：v1.0/admin/inc/和v1.0/home/inc/，编辑config_app.php文件，在数据库配置部分设置正确的连接信息


## 安装检查
* 分别访问网址：http://你的域名/hiphp目录/index.php、http://你的域名/hiphp目录/admin.php
* 访问结果应与官方线上演示一致：[HiPHP前台演示](http://hiphp.2sitebbs.com/?controller=demo)、[HiPHP后台演示](http://hiphp.2sitebbs.com/admin.php?controller=demo)；