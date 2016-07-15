## 结构

### Image使用

接口Json:

    {
      width:580
      height:326
      mime:image/jpeg
      md5:6c95228e5eb7dd000aff56d36f372cea
      size:22984
      dynamic:0
      sid:fp_UNGzslfa
      dotExt:.jpg
    }

图片url规则:

    原图： /thumb/[sid]/[md5][dotExt]
    缩略图： /thumb/[需要的width]/[需要的Height]/[mode:默认1]/[sid]/[md5][dotExt]



### 模型(AR)

无

### Controllers

* ImgController 图片展示controller

### 配置

* 图片的url路径
