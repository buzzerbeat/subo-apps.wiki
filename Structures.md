目录结构
-------------------

```
common
    config/              整个项目公用的配置，包括：数据库、公用类用到的参数
    models/              整个项目公用的类，包括：用户、图片、视频
console
    config/              控制台所需要的配置
    controllers/         控制台脚本 (commands)
    migrations/          全部的数据库初始化/升级脚本
    models/              控制台需要用到的类
    runtime/             主要存储运行生成的日志
backend                  后端模块
    assets/              资源文件,包括js,css,图标文件等
    config/              后端模块的配置
    controllers/         后端模块的controllers
    models/              后端模块的model
    runtime/             主要存储运行生成的日志
    views/               后端模块的模板文件
    web/                 入口脚本及web资源文件
frontend[qsyk,wallpaper] 前端模块，其他子模块也是从这个模板派生来的
    assets/              资源文件,包括js,css,图标文件等
    config/              前端模块的配置
    controllers/         前端模块的controllers
    models/              前端模块的model
    runtime/             主要存储运行生成的日志
    views/               前端模块的模板文件
    web/                 入口脚本及web资源文件
    widgets/             前端模块的widgets
vendor/                  第三方依赖的包，composer生成
environments/            环境配置，包括两套：prod(线上)和dev(开发)，每一套里面又包括不同项目的配置，方便部署切换
tests                    测试用例
```
