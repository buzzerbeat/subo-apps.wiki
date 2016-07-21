#  Subo 应用整合架构

## 结构

* [简易部署](https://github.com/buzzerbeat/subo-apps/wiki/Install-&-Deploy)
* [目录结构](https://github.com/buzzerbeat/subo-apps/wiki/Project-structures)
* [环境配置](https://github.com/buzzerbeat/subo-apps/wiki/Environment-config)
* [创建子应用](https://github.com/buzzerbeat/subo-apps/wiki/Creating-new-application)


## 子项目  

* [根项目](https://github.com/buzzerbeat/subo-apps/wiki/Common-Module)
* [图片相关](https://github.com/buzzerbeat/subo-apps/wiki/Media-Module)
* [脚本](https://github.com/buzzerbeat/subo-apps/wiki/Console-Module)
* 后台管理
* [壁纸](https://github.com/buzzerbeat/subo-apps/wiki/Wallpaper-app)
* [小视频](https://github.com/buzzerbeat/subo-apps/wiki/Micro-video-app)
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
