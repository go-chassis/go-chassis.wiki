本文章旨在帮助社区开发者了解Go chassis项目全貌，更好的参与项目开发，主要介绍以下几方面：
- Go chassis的项目理念
- 社区有哪些项目
- 如何参与开发

# 项目理念
从Go chassis的Logo可以看出，我们希望表达的是，go chassis作为云原生应用开发的“轮子”，它的灵活性使得他具备高度的定制化能力，通过不断积累的中间件与插件，让项目与产品跑的更快。

# 社区的项目
- 核心go-chassis：go语言云原生应用开发框架，通过bootstrap，plugin，middleware等多种能力为开发者提供灵活的开发方式
- 动态配置框架go-archaius： 可以支持配置运行时热加载，在分布式配置系统中起到关键作用。
- 扩展插件go-chassis-extension：包含了目前已经支持的插件，如gPRC, kubernetes，zipkin等

# 可以做哪些事情

# 分支管理
## master
go chassis use trunk based development, now we are wolking on version 2.0 on master branch

## 1.8.x
1.8 is the last 1.x release, we still supply bug fix and security fix on version 1.8.x, util 2.x is stable released

## 分支原则
- if there is any bug or security issue, please check in both branches
- 1.8.x refuse to merge new feature, enhancement or improvement

