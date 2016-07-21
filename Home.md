#  Subo 应用整合架构

## 结构

* [简易部署](https://github.com/buzzerbeat/subo-apps/wiki/INSTALL)
* [目录结构](https://github.com/buzzerbeat/subo-apps/wiki/Structures)
* [环境部署](https://github.com/buzzerbeat/subo-apps/wiki/%E7%8E%AF%E5%A2%83%E9%85%8D%E7%BD%AE)
* [创建子应用](https://github.com/buzzerbeat/subo-apps/wiki/%E5%88%9B%E5%BB%BA%E5%AD%90%E5%BA%94%E7%94%A8)


## 子项目  

* [根项目](https://github.com/buzzerbeat/subo-apps/wiki/Common-Module)
* [图片相关](https://github.com/buzzerbeat/subo-apps/wiki/Media-Module)
* [脚本](https://github.com/buzzerbeat/subo-apps/wiki/Console-Module)
* 后台管理
* [壁纸API](https://github.com/buzzerbeat/subo-apps/wiki/Wallpaper-app)
* [小视频API](https://github.com/buzzerbeat/subo-apps/wiki/Micro-video-app)
* [用户](https://github.com/buzzerbeat/subo-apps/wiki/User-Module)
* 轻松一刻



## 开发说明

子模块一共有4个，代码ci到对应模块：

* 根项目：https://github.com/buzzerbeat/subo-apps
* 管理模块：https://github.com/buzzerbeat/backend
* 壁纸应用：https://github.com/buzzerbeat/wallpaper
* 小视频应用：https://github.com/buzzerbeat/microvideo


上线步骤：

1. 子模块pull最新更新
1. 子模块ci代码，push
1. 根项目pull最新更新
1. 根项目add子模块更新，pus
1. 线上机根项目下pull


脚本开发说明：

由于yii2高级模板目录结构的关系，脚本只能存放在/console/controllers目录下，没办法存入到对应的项目中。所以开发只能是提交到subo-apps中
