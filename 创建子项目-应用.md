# 创建更多的应用

当需要在根目录下创建更多的子项目(例如壁纸应用 `wallpaper` )时，按照如下步骤：

1. 拷贝 `frontend` 到 `wallpaper`, `environments/dev/frontend` 到 `environments/dev/wallpaper` 同样 `environments/prod/frontend`
到 `environments/prod/wallpaper`.
2. 修改wallpaper目录下所有的 `frontend` 为 `wallpaper`.
3. 在 `common\config\bootstrap.php` 中 添加行 `Yii::setAlias('wallpaper', dirname(dirname(__DIR__)) . '/wallpaper');`.
