本文章旨在帮助社区开发者了解Go chassis项目全貌，更好的参与项目开发，主要介绍以下几方面：
- Go chassis的项目理念
- 社区有哪些项目
- 如何参与开发

# 项目理念
Go chassis的Logo希望表达的是，go chassis作为云原生应用开发的“轮子”，它的灵活性使得他具备高度的定制化能力，通过不断积累的中间件与插件，让项目与产品跑的更快。

# 社区的项目
- 核心go-chassis：go语言云原生应用开发框架，通过bootstrap，plugin，middleware等多种能力为开发者提供灵活的开发方式
- 动态配置框架go-archaius： 可以支持配置运行时热加载，在分布式配置系统中起到关键作用。
- 扩展插件go-chassis-extension：包含了目前已经支持的插件，如gPRC, kubernetes，zipkin等

# 可以做哪些方向：
## 中间件
https://go-chassis.readthedocs.io/en/latest/middleware.html
目前提供了jwt，basicauth，audit等多个插件，也包含限流，金丝雀发布等流向治理相关的插件。开发者可以结合自己地业务场景，贡献显得中间件进来，比如skywalking，oauth2等

## bootstrap
https://go-chassis.readthedocs.io/en/latest/dev-guides/bootstrap.html
go chassis可以在启动时运行所有的bootstrap插件，开发者可以通过这个机制对运行时进行任意的灵活定制，加载新的模块，替换已存在的模块等等

## 插件
go chassis的几乎所有功能都是插件化的，比如注册发现，配置管理，配额管理，通信协议。开发者可以按需对接自己的后端服务，自己的私有协议或者thrift等协议。

## go chassis架构与能力演进：在社区中开issue记录你的用户故事并讨论如何与go chassis结合

# 分支管理
## master
go chassis use trunk based development, now we are wolking on version 2.0 on master branch

## 1.8.x
1.8 is the last 1.x release, we still supply bug fix and security fix on version 1.8.x, util 2.x is stable released

## 分支原则
- if there is any bug or security issue, please check in both branches
- 1.8.x refuse to merge new feature, enhancement or improvement

