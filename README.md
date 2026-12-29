# 酒店客房与前台管理系统

[99源码网 · 项目介绍](https://ym.maptoface.com/archives/51155) · [GitHub](https://github.com/ouyangxiaobai/hotel-frontdesk-ssm) · [Gitee](https://gitee.com/asdfasdasdfe/hotel-frontdesk-ssm)

系统面向酒店前台，管理房间、预订、入住和消费明细。房态看板用于核对入住结果，stayregister 与 stayregisterdetails 分别记录入住主表和明细。

## 原项目运行截图

以下界面来自项目的运行记录，初始化空库后需另行准备本地测试数据。

### 前台登录

![前台登录](docs/1.png)

### 客房状态看板

![客房状态看板](docs/2.png)

### 业务查询

![业务查询](docs/3.png)

### 统计趋势

![统计趋势](docs/4.png)

## 初始化数据库

[SQL 脚本](schema.sql) 包含 12 张表的结构。请从仓库根目录启动 MySQL 客户端，使用独立的空库。

~~~sql
CREATE DATABASE grogshop CHARACTER SET utf8mb4;
USE grogshop;
SOURCE schema.sql;
~~~

## 部署应用

按 Java Web 工程导入，设置 src 为源码和资源目录，WebContent 为站点根目录。编辑 [jdbc.properties](src/jdbc.properties) 的 url、username 和 password，访问 index.jsp。

建议使用隔离的 JDK 8、Tomcat 8.5 和 MySQL 5.7 环境。按文末清单补齐有权使用的依赖，将业务依赖放入 WEB-INF/lib。Servlet 和 JSP API 由容器提供。

若 Tomcat 使用 8080 端口，部署上下文设为 `/hotel`，访问 `http://localhost:8080/hotel/`。
请勿将本机数据库口令提交到仓库。

## 功能检查

添加测试客房，使用虚构旅客完成预订、入住、记账与退房。核对房态看板、消费明细及统计记录，切勿录入真实身份证或支付信息。

## 原工程依赖清单

下列文件名从原工程提取，仅用于定位依赖，不包含二进制文件。旧工程可能同时保留同一组件的多个版本，部署前请核对兼容性。

~~~text
aopalliance-1.0.jar
aspectjweaver-1.6.9.jar
c3p0-0.9.1.2.jar
cglib-nodep-2.2.jar
commons-beanutils-1.7.0.jar
commons-collections-3.2.jar
commons-dbcp-1.4.jar
commons-fileupload-1.2.jar
commons-httpclient-3.1.jar
commons-io-1.3.2.jar
commons-lang-2.5.jar
commons-logging-1.1.1.jar
commons-pool-1.5.3.jar
druid-1.0.1.jar
gson-2.7.jar
javax.servlet.jsp.jstl.jar
joda-time-2.4.jar
jsf-api.jar
jsf-impl.jar
json-lib-2.1-jdk15.jar
jstl-impl.jar
log4j-1.2.16.jar
mybatis-3.3.0.jar
mybatis-spring-1.3.0.jar
mysql-connector-java-5.1.14-bin.jar
mysql-connector-java-5.1.22-bin.jar
org.springframework.aop-3.1.1.RELEASE.jar
org.springframework.asm-3.1.1.RELEASE.jar
org.springframework.aspects-3.1.1.RELEASE.jar
org.springframework.beans-3.1.1.RELEASE.jar
org.springframework.context-3.1.1.RELEASE.jar
org.springframework.context.support-3.1.1.RELEASE.jar
org.springframework.core-3.1.1.RELEASE.jar
org.springframework.expression-3.1.1.RELEASE.jar
org.springframework.instrument-3.1.1.RELEASE.jar
org.springframework.instrument.tomcat-3.1.1.RELEASE.jar
org.springframework.jdbc-3.1.1.RELEASE.jar
org.springframework.jms-3.1.1.RELEASE.jar
org.springframework.orm-3.1.1.RELEASE.jar
org.springframework.oxm-3.1.1.RELEASE.jar
org.springframework.test-3.1.1.RELEASE.jar
org.springframework.transaction-3.1.1.RELEASE.jar
org.springframework.web-3.1.1.RELEASE.jar
org.springframework.web.portlet-3.1.1.RELEASE.jar
org.springframework.web.servlet-3.1.1.RELEASE.jar
org.springframework.web.struts-3.1.1.RELEASE.jar
standard-1.1.2.jar
testng-5.10-jdk15.jar
~~~

## 许可与验证范围

自有代码采用 [MIT](LICENSE) 许可，第三方声明与许可保留。安装步骤根据源码和原目录整理，未完成部署测试。旧版框架仅建议在隔离的本地环境中使用。
