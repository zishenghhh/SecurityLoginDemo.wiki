**# 部署说明：**
1、下载代码到本地
2、执行数据库脚本securitylogindemo.sql
3、找到src/config.properties，修改数据库配置信息
    db.url=jdbc\:mysql\://localhost\:3306/SecurityLoginDemo?useUnicode\=true&characterEncoding\=utf-8
    db.user=root
    db.password=admin
4、导入项目到eclipse，运行即可

**# 项目介绍**
  该项目是从工作中的一个项目抽取出来的登录模块,运用了spring+springmvc+mybatis框架
