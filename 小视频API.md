视频接口app端使用
===

接口相关字段：

     "regexSetting": {
        "site": "toutiao",
        "pattern": "http://i.snssdk.com/video/urls/1/toutiao/mp4/%s?callback=tt__video__9vp4me",
        "matches_index": "data > video_list > video_1 > main_url",
        "headers": "",
        "key": "4bd534886dcf473ca31ebe72ac25e716"
      }

##使用说明##

#如何获取toutiao视频地址的json#
对于今日头条的视频，由于有失效时间，过了时间视频地址就不可用了，所以需要客户端每次播放前请求toutiao的api地址，地址见`pattern`字段。
pattern字段中的%s要用key替换，拼成toutiao的api地址。地址请求后返回的json，用matches_index定义的规则取得的url即为视频播放地址的密文。

#如何将密文转换成可用视频地址#

将密文传参到我们服务器接口完成转换。

转换接口 `/video/decode` 参数 `url` ，返回即为实际的视频url


API
===

注：

**\[REST\]**表示接口为RESTful风格接口

**\[Auth\]**表示Header需要传Authorization参数

\*表示参数可选

### 视频列表\[GET\]\[REST\]
       
       /videos

参数：
       cat=[id]

### 分类列表\[GET\]\[REST\]
       
       /categories