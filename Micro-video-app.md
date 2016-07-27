视频类型
===

1. url直接播放
2. 网页正则播放
3. json匹配播放
4. 其他特殊情况


## 视频的数据结构

    "video": {
      "sid": "uMwp0g0Mwg0",
      "coverImg": {
        "width": 480,
        "height": 270,
        "mime": "image/jpeg",
        "md5": "f48f9fab992e65b0c1bcd837f969c8c6",
        "size": 20770,
        "dynamic": 0,
        "sid": "k7Wqg6YOEuk",
        "dotExt": ".jpg"
      },
      "length": 660,
      "width": 0,
      "height": 0,
      "size": 0,
      "url": "http://file.ws.126.net/3g/newsapp/panoVideo/default.mp4",
      "m3u8_url": "http://file.ws.126.net/3g/newsapp/panoVideo/default.mp4",
      "site_url": "http://3g.163.com/ntes/special/0034073A/wechat_article.html?spst=0&spss=newsapp&spsw=1&spsf=qq&videoid=VBQEV2H3C&token=null",
      "regexSetting": {
        "site": "meipai",
        "type": "1",
        "pattern": "data-video=\"(?<url>[^\"]+)\"",
        "matches_index": "url",
        "app_req_url": "",
        "headers": "Host:www.meipai.com\r\nUpgrade-Insecure-Requests:1\r\nUser-Agent:Mozilla/5.0 (iPhone; CPU iPhone OS 5_0 like Mac OS X) AppleWebKit/534.46 (KHTML, like Gecko) Version/5.1 Mobile/9A334 Safari/7534.48.3"
      }
     },


* site_url：原网页的url
* url：视频url，一般为mp4地址
* m3u8_url：视频m3u8的url，也可能无
* regexSetting：正则、json匹配、特殊处理类型时，该字段不为null
     * site：处理的网站来源，处理流程稍后解释
     * type:0为url播放，1为正则，2为json，3为其他
     * app_req_url：对于json和其他特殊处理的类型，app_req_url为app需要请求的url
     * pattern：对于正则类型，该值为正则的pattern；对于json类型，该值为json匹配的规则pattern
     * matches_index：对于正则类型，该值为正则的匹配的 index
     * headers：访问site_url或app_req_url，要将headers参数代入
    
视频解析流程
===
1. app解析api数据，如果regexSetting为null，则直接播放url（m3u8如果可用，ios可以选择播放m3u8_url）
2. regexSetting不为空，判断type类型
    3. type=1，则请求site_url原网页，用pattern和matches_index的匹配结果作为url播放。
    3. type=2，请求app_req_url地址，得到的json按照pattern 规则解析（客户端自己实现），得到的结果作为url播放。
    3. type=3，按照app对于每个源预定义的逻辑进行处理，播放。app中维护一个当前版本支持的site列表（例如：toutiao），如果当前的site不在列表中，则尝试直接播放url；如果失败，提示用户升级到最新版本。

今日头条(site:toutiao)的处理逻辑
===

接口示例：

     "regexSetting": {
        "site": "toutiao",
        "type": "3",
        "app_req_url": "http://i.snssdk.com/video/urls/1/toutiao/mp4/4bd534886dcf473ca31ebe72ac25e716?callback=tt__video__9vp4me",
        "pattern": "data > video_list > video_1 > main_url",
        "matches_index": "",
        "headers": "",
      }

##使用说明##

#如何获取toutiao视频地址的json#
对于今日头条的视频，由于有失效时间，过了时间视频地址就不可用了，所以需要客户端每次播放前请求toutiao的api地址，地址见`pattern`字段。
地址请求后返回的json(返回式jsonp，需要正则匹配下json)，用matches_index定义的规则取得的url即为视频播放地址的密文。

#如何将密文转换成可用视频地址#

将密文传参到我们服务器接口完成转换。

转换接口 `/video/decode/` 

参数：POST参数 `code` 

返回：HTML输出即为实际的视频url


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

### 视频详情\[GET\]\[REST\]
       
       /videos/{$sid}

参数：
       expand=relationVideos

### 分类列表\[GET\]\[REST\]
       
       /categories

### 收藏视频\[POST\]\[Auth\]

       /video/fav

参数
- sid : 资源sid

### 赞视频\[POST\]\[Auth\]

       /video/like

参数
- sid : 资源sid

### 我收藏的视频\[GET\]\[Auth\]

       /video/fav-list

### 我喜欢的视频\[GET\]\[Auth\]

       /video/like-list
