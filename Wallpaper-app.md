API
===

注：
**\[REST\]**表示接口为RESTful风格接口
**\[Auth\]**表示Header需要传Authorization
参数\*表示参数可选

### 图片列表\[GET\]\[REST\]
       
       /images

参数：
       cat=[id]

### 分类列表\[GET\]\[REST\]
       
       /albums

### 收藏图片\[POST\]\[Auth\]

       /image/fav

参数
- sid : 资源sid


### 收藏图集\[POST\]\[Auth\]

       /album/fav

参数
- sid : 资源sid


### 赞资源\[POST\]\[Auth\]

       /image/like

参数
- sid : 资源sid

### 收藏图集\[POST\]\[Auth\]

       /album/fav

参数
- sid : 资源sid

### 我收藏的图集\[POST\]\[Auth\]

       /album/fav-list

参数
- sid : 资源sid


### 我收藏的图片\[POST\]\[Auth\]

       /image/fav-list

参数
- sid : 资源sid

