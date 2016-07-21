# 部署/安装

## Git快速部署

    git clone git@github.com:buzzerbeat/subo-apps.git #git拉取subo-apps版本库

    git submodule update --init --recursive #对子模块的部署

   



## 系统要求

PHP版本需要5.4以上

## 使用 Composer 安装

    composer global require "fxp/composer-asset-plugin:~1.1.1"
    composer create-project --prefer-dist yiisoft/yii2-app-advanced subo-apps

subo-apps 为项目目录名称

## 部署步骤

### 1. 初始化：

    /path/to/php-bin/php /path/to/yii-application/init

然后选择dev(开发环境)作为部署环境，也可以用下面命令执行自动化部署：

    /path/to/php-bin/php /path/to/yii-application/init --env=Production --overwrite=All


### 2. 数据库准备


* 创建数据库subo-apps，作为通用数据库，在common目录下config/main-local.php中定义db变量；
* 切换到项目根目录，执行 `./yii migrate` 进行表的创建和数据初始化；

### 3. nginx配置

   示例配置如下：

        server {
            charset utf-8;
            client_max_body_size 128M;

            listen 8085; ## listen for ipv4

            server_name qy1.appcq.cn;
            root /home/work/www/subo-apps/frontend/web/;
            index       index.php;

            access_log  /home/work/log/subo-apps_frontend_access.log;
            error_log   /home/work/log/qsyk_yii2_error.log;

           location / {
                # Redirect everything that isn't a real file to index.php
                try_files $uri $uri/ /index.php?$args;
            }

            # uncomment to avoid processing of calls to non-existing static files by Yii
            #location ~ \.(js|css|png|jpg|gif|swf|ico|pdf|mov|fla|zip|rar)$ {
            #    try_files $uri =404;
            #}
            #error_page 404 /404.html;

            location ~ \.php$ {
                fastcgi_pass  unix:/home/work/tmp/phpfpmsocket;
                include conf/nginx.conf.fastcgi;
               try_files $uri =404;
           }

           location ~ /\.(ht|svn|git) {
                deny all;
           }
        }



