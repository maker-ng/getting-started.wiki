# 团队工具
## Gmail, Google Drive
 
## SLACK 团队沟通
1. 给出邮箱地址等待邀请
2. 选择 Get Started->Join an existing team 加入一个队伍, 并输入你提供的邮箱
3. 查看邮箱确认地址
4. 成功
 
## Trello 项目管理
### 注册并加入
### 内容
- Requirement 客户提出的需求
- TODO 根据需求转换的预备实施的任务
- Process 正在实施的任务
- Done 完成的任务
 
## Gitlab 代码托管
### 账号注册
1. 注册并激活账号
2. [设置SSH](https://gitlab.com/help/ssh/README)    
```
ssh-keygen -t rsa -C "your.email@example.com" -b 4096
xclip -sel clip < ~/.ssh/id_rsa.pub
```
3. 提供自己的用户名（邮箱）给管理员加入项目
4. 导入项目
```
cd existing_folder
git clone git@gitlab.com:USERNAME/PROJECTNAME.git
```
说明：
（1）请将上面的USERNAME和PROJECTNAME替换成用户名和项目的名称    
（2）existing_folder指的是项目在本地的路径（根路径）    

> git clone git@gitlab.com:ftl-group/ftl-oms.git    
> git clone git@gitlab.com:ftl-group/ftl-oms-admin.git
 
### [Git教程](http://www.liaoxuefeng.com/wiki/0013739516305929606dd18361248578c67b8067c8c017b000)
[Extend read](http://gitbook.liuhui998.com/index.html)    
branch 分支，在各自的分支上工作，避免互相影响或污染主分支    
In Git, there are two main ways to integrate changes from one branch into another: the merge and the rebase    
rebase 保存当前修改，从远程分支更新并重新将修改添加回新的本地分支    
Merge 合并分支    
 
# 开发工具
## Back-end 
### JDK Java开发环境
下载安装并配置
### IntelliJ IDE
1. 下载安装
2. 打开项目
跳转至之前git步骤中项目所在的目录，直接打开即可
ps:允许Maven自动更新项目依赖
3. 手动添加Lombok插件
    - 添加
    - 开启auto...
### PostgreSQL 数据库
(ps:目前有h2内存数据库做测试使用)
[下载并安装](https://www.postgresql.org/download/)    
将Import.sql文件中的SQL语句拷贝到控制器的SQL页面执行    

## Front-end
### Node.js
#### 先安装一个 [nvm](https://github.com/creationix/nvm)
```
$ curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.25.2/install.sh | bash
```
nvm 的全称是 **Node Version Manager**，之所以需要这个工具，是因为 Node.js 的各种特性都没有稳定下来，所以我们经常由于老项目或尝新的原因，需要切换各种版本。    
安装完成后，你的 shell 里面应该就有个 nvm 命令了，调用它试试    
```
$ nvm
```
当看到有输出时，则 nvm 安装成功。    
#### 安装 Node.js
使用 nvm 的命令安装 Node.js 最新稳定版。    
```
$ nvm install 7
```
安装完成后，查看一下    
```
$ nvm ls    
```
这时候可以看到自己安装的所有 Node.js 版本    
--------------------------
# 项目结构
PS： 后端只提供Webservice风格的接口，本项目中的前端为公司内部管理用
## Backend
### root
- lib 一些自己安装的额外的库
- src/docs 通过swagger生成的静态API文档
- src/main/java 代码源文件
- src/main/resourc 在本项目中主要存放配置文件等
- src/main/webapp 打包的前端项目，部署用
- src/test/java 测试代码的源文件
- src/test/resource maven生成的推荐结构
- target 生成的目标文件
- .gitignore 上传的git时会忽视的文件
- pom.xml maven项目的配置文件
### src/main/java
- Application Spring boot提供的入口类
- Config 存放java配置方式的配置类
- Domain 存放实体类，与数据库表一一对应
- Repository 存放通过Spring-data写的数据访问层，提供访问Domain的常用方法
- Service 业务逻辑层，主要的业务逻辑
- Controller SpringMVC编写的REST风格的展示层，暴露系统提供的服务接口提供给客户访问系统
- Exception 异常系统
- Security 安全系统，spring security
- Property 第三方服务等需要的参数
### src/test/java
- Controller 集成测试
- Service 单元测试
 
## Frontend

- Assets 静态资源文件
- Components: vue.js 编写的组件
- Filters: 过滤器
- I18n: 国际化
- ...
- Minxins
- Views: 视图层
--------------------------
# 涉及技术
## Backend
- Java8 (特性)
- Maven3 (项目构建和管理工具)
 
- Spring Frameworks, 简化Web开发的后端框架(容器)，提供依赖注入(bean管理)，切面编程(事物管理)等
- Spring boot, 简化Spring开发，组合的注解与Maven依赖等
- Spring Web
- Spring Security, spring提供的安全机制
- Spring Data, spring提供的持久方案
- Spring Rest
- Testing

## Frontend
- Html/css/Js 数据/格式/动态 
- bootstap(adminLTE) 简化Html页面设计的模版工具
- Vuejs 前端架构，提供动态响应数据，组建，模版等能力使前端具有MVC架构
 
# 额外阅读
## QueryDSL
 
1. QueryDSL仅仅是一个通用的查询框架，专注于通过Java API构建类型安全的SQL查询。
2. Querydsl可以通过一组通用的查询API为用户构建出适合不同类型ORM框架或者是SQL的查询语句，也就是说QueryDSL是基于各种ORM框架以及SQL之上的一个通用的查询框架。
3. 借助QueryDSL可以在任何支持的ORM框架或者SQL平台上以一种通用的API方式来构建查询。目前QueryDSL支持的平台包括JPA,JDO,SQL,JavaCollections,RDF,Lucene,hibernate Search。
 
## soap(cxf)
实现Webservice的一种方式。
部分物流企业的服务接口为SOAP方式
 
CXF 是 Apache 旗下非常优秀的 WebService 开源框架，具备轻量级的特性，能无缝整合到 Spring 中    
WSDL Web service description language  定义了一种创建契约的方式，用户应当注意并且服务器也承诺遵守该契约（服务地址，请求和响应的格式）。    
XSD XML Schema definition，用来编写契约    
 
# 推荐工具
- chrom插件
- https://jasonsavard.com/zh-CN/ 邮件提醒
