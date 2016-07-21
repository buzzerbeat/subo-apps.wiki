    
## 腾讯视频采集

分类下视频列表接口：

     http://mobile.video.qq.com/fcgi-bin/dout_pc?auto_id=858&itype=-1&iarea=-1&iyear=-1&itrailer=-1&iedition=-1&sort=1&page=1&pagesize=18&otype=json&t=1469072477304


返回正文中，先正则匹配出json，再取每一项的c_vid填充到下面url：

    https://sec.video.qq.com/p/h5vv.video/getinfo?callback=tvp_request_getinfo_callback_362680&platform=11001&charge=0&otype=json&sphls=0&sb=1&nocache=0&_rnd=1469072259728&vids=[c_vid]&defaultfmt=auto&sdtfrom=v1010&callback=tvp_request_getinfo_callback_362680

返回的jsonp中，取出url，fvkey，fn 填充到下面，就得到了视频地址：

    [url][fn]?vkey=[fvkey]&br=60&platform=2&fmt=auto&level=0&sdtfrom=v1010