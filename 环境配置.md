环境与配置
==============================


每个环境在 `environments` 目录下，有着一组自己的配置文件。这些文件由`init`命令在初始化时候生成，即按规则复制配置文件到指定的目录。

默认有两个环境: `dev` 和 `prod`，对应开发与线上环境。开发环境的配置中，`debug`开关之类的调试开关默认为开。`prod`环境的配置则相反。

每个环境配置都会包括一份后缀为`-local.php`的配置。这些是开发人员各自的配置，比如不同开发人员的`main-local.php`可能会不一样。但是规范上，`-local.php`的配置文件不该被push到版本库中。

为了避免配置的重复定义，前端的main.php配置应该按照下面顺序读取：

- `common/config/main.php`
- `common/config/main-local.php`
- `frontend/config/main.php`
- `frontend/config/main-local.php`


params.php按照下面顺序读取：

- `common/config/params.php`
- `common/config/params-local.php`
- `frontend/config/params.php`
- `frontend/config/params-local.php`

后面的配置覆盖前面的：

如下图:

![Advanced application configs](https://github.com/yiisoft/yii2-app-advanced/blob/master/docs/guide/images/advanced-app-configs.png)
