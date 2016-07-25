## API


type=1[设备类型]的用户是没有查看个人信息，评论以及其他权限的。越权均返回401


### 用户信息\[GET\]\[Auth\]

       /user/info  
       
参数
- client : client id


返回

    {
      "status": 0,
      "message": "",
      "user": {
        "accessToken": "",
        "refreshToken": "",
        "username": "test",
        "avatarImg": {
          "width": 400,
          "height": 500,
          "mime": "image/jpeg",
          "md5": "9ee20304d23ca7b148983001ed5719c6",
          "size": 22984,
          "dynamic": 0,
          "sid": "O4EcMkVvHYw",
          "dotExt": ".jpg"
        },
        "personal_sign": "",
        "mobile": "18513557207",
        "bindQq": false,
        "bindWeibo": false,
        "bindWeixin": false,
        "nameEditable": {
          "editable": false,
          "editable_time": 7776000
        }
      }
    }

### 手机号注册\[POST\]

       /user/register   
参数
- mobile : 手机号
- password : 密码
- client : client id
- client_secret : client secret
- username : 昵称，中英文数字下划线，长度2-12
- avatarFile\* : 上传头像文件

返回
- status : 0成功1失败
- message : 消息
- user\* : 成功时返回userInfo，参考/user/info


### 设备注册\[POST\]

       /user/device-register
参数
- device_uuid : 设备的uuid
- client : client id
- client_secret : client secret

### 第三方注册\[POST\]

       /user/third-register   
参数
- from : 值为qq，weixin，weibo
- oid : 第三方唯一标示
- third_token : 第三方access_token
- client : client id
- client_secret : client secret
- username : 昵称，第三方请求的昵称
- avatarFile\* : 上传头像文件
- avatar\* : 上传头像url

返回
- status : 0成功1失败
- message : 消息
- user\* : 成功时返回userInfo，参考/user/info


### 手机号登录\[POST\]

       /user/login   
参数
- mobile : 手机号
- password : 密码
- client : client id
- client_secret : client secret

返回
- status : 0成功1失败
- message : 消息
- user\* : 成功时返回userInfo，参考/user/info


### 第三方登录\[POST\]

       /user/third-login   
参数
- from : 值为qq，weixin，weibo
- oid : 第三方唯一标示
- third_token : 第三方access_token
- client : client id
- client_secret : client secret

返回
- status : 0成功1失败
- message : 消息
- user\* : 成功时返回userInfo，参考/user/info


### 请求短信验证码\[POST\]

       /user/request-code   
参数
- mobile : 手机号

返回
- status : 0成功1失败
- message : 消息

### 验证短信验证码\[POST\]

       /user/verify-code   
参数
- mobile : 手机号
- code : 验证码

返回
- status : 0成功1失败
- message : 消息

### 修改资料：密码，昵称，性别，头像\[POST\]\[Auth\]

       /user/edit
参数
- username\* : 昵称，中英文数字下划线，长度2-12，不允许重复，3个月只能改一次
- sex\* : 性别
- avatarFile\* : 头像文件
- password\* : 密码
- personal_sign\* : 个人签名

返回
- status : 0成功1失败
- message : 消息

说明：
    需要改哪项传对应字段，不需要修改的字段千万不要传！
    
### 昵称验证\[POST\]

       /user/name-valid
参数
- username : 昵称
- client : client id
- client_secret : client secret

返回
- status : 0成功1失败
- message : 消息

### 手机号验证\[POST\]

       /user/mobile-valid
参数
- mobile : 手机号
- client : client id
- client_secret : client secret

返回
- status : 0成功1失败
- message : 消息

### 手机号绑定\[POST\]\[Auth\]

       /user/bind
参数
- mobile : 手机号
- password : 密码

返回
- status : 0成功1失败
- message : 消息

### 第三方验证\[POST\]

       /user/third-valid
参数
- oid : 第三方oid
- from : 值为qq，weixin，weibo
- client : client id
- client_secret : client secret

返回
- status : 0成功1失败
- message : 消息


### Token过期更新\[POST\]

       /user/refresh
参数
- refresh_token : 刷新token
- client : client id
- client_secret : client secret

返回
- status : 0成功1失败
- message : 消息
- user\* : 成功时返回userInfo，参考/user/info


### Token检查\[GET\]

       /user/token-check

参数
- client : client id，默认old_version
- token : access_token
返回
- status : 0成功,未过期1失败，已过期
- message : 消息


### 评论\[POST\]\[Auth\]

       /comment/send

参数
- content : 评论内容
- sid : 资源sid
- \*reply : 回复评论sid
返回
- status : 0成功,未过期1失败，已过期
- message : 消息
- data : 评论实体


### 评论\[REST\]

     /comments

参数
- item: 评论实体类别