> ***News***: **v2**接口支持自定义`header`
# Overview
- [v1](#v1%E4%BB%A3%E7%90%86%E6%8E%A5%E5%8F%A3)
- [v2](#v2%E4%BB%A3%E7%90%86%E6%8E%A5%E5%8F%A3)
- [ip](#ip%E5%9C%B0%E5%9D%80%E6%9F%A5%E8%AF%A2%E6%8E%A5%E5%8F%A3)
- [joke](#joke%E7%AC%91%E8%AF%9D%E6%8E%A5%E5%8F%A3)
- [mobile](#mobile%E6%89%8B%E6%9C%BA%E5%8F%B7%E7%A0%81%E6%8E%A5%E5%8F%A3)
- [netease](#netease%E7%BD%91%E6%98%93%E4%BA%91%E9%9F%B3%E4%B9%90%E6%8E%A5%E5%8F%A3)
- <s>[weather](#weather%E5%A4%A9%E6%B0%94%E6%9F%A5%E8%AF%A2%E6%8E%A5%E5%8F%A3)</s> 


## `v1`代理接口：
- 请求方式：`GET/POST`
- 请求地址：https://bird.ioliu.cn/v1
- 返回值类型：`json/jsonp`  

|名称|类型|必须|说明|  
|----|----|----|----|
|url|string|是|需要代理的目标接口|
|callback|string|否|需要用到`jsonp`时加此参数(**`POST`方式请求时`jsonp`无效**)|

## `v2`代理接口：
- 请求方式：`GET/POST`
- 请求地址：https://bird.ioliu.cn/v2
- 返回值类型：`json/jsonp`  

|名称|类型|必须|说明|  
|----|----|----|----|
|url|string|是|需要代理的目标接口|
|callback|string|否|需要用到`jsonp`时加此参数(**`POST`方式请求时`jsonp`无效**)|
|[custom headers]|string|否|自定义请求头，按需使用|

## `ip`地址查询接口
- 请求方式：`GET/POST`
- 请求地址：https://bird.ioliu.cn/ip
- 返回值类型：`json/jsonp/xml`

|名称|类型|必须|说明|  
|----|----|----|----|
|ip|string|否|要查询的ip，(不带ip参数则查询当前浏览者ip)|
|type|string|否|返回数据的格式,`xml`或`json`，默认`json`|
|callback|string|否|需要用到`jsonp`时加此参数(**`POST`方式请求时`jsonp`无效**)|

## `joke`笑话接口
- 请求方式：`GET/POST`
- 趣图地址: https://bird.ioliu.cn/joke/
- 笑话地址: https://bird.ioliu.cn/joke/?type=text
- 随机趣图: https://bird.ioliu.cn/joke/rand
- 随机笑话: https://bird.ioliu.cn/joke/rand?type=text
- 返回值类型：`json/jsonp`

|名称|类型|必须|说明|  
|----|----|----|----|
|type|string|否|类型, (pic:趣图, text:笑话, 默认pic)|
|page|int|否|当前页数,默认1|
|pagesize|int|否|每次返回条数,默认1,最大20|
|sort*|string|否|类型，desc:指定时间之前发布的，asc:指定时间之后发布的|
|time*|string|否|时间戳（10位），如：1418816972|
|callback|string|否|需要用到`jsonp`时加此参数(**`POST`方式请求时`jsonp`无效**)|
> ⚠️若sort存在，则time必须同时存在  
⚠️ 随机获取链接不需要参数page、pagesize、sort、time

## `mobile`手机号码接口
- 请求方式：`GET/POST`
- 请求地址：https://bird.ioliu.cn/mobile
- 返回值类型：`json/jsonp/xml`

|名称|类型|必须|说明|  
|----|----|----|----|
|phone|string|是|需要查询的手机号码或手机号码前7位|
|type|string|否|返回数据的格式,`xml`或`json`，默认`json`|
|callback|string|否|需要用到`jsonp`时加此参数(**`POST`方式请求时`jsonp`无效**)|

## `netease`网易云音乐接口
- 请求方式：`GET`
- 歌曲接口：https://bird.ioliu.cn/netease/song?id=222222
- 歌单接口：https://bird.ioliu.cn/netease/playlist?id=222222
- 返回值类型：`json/jsonp`

|名称|类型|必须|说明|  
|----|----|----|----|
|id|string|是|`id`:需要查询的歌曲或者歌单`id`|
|callback|string|否|需要用到`jsonp`时加此参数|

## `weather`天气查询接口
> ⚠️ 由于聚合数据接口不稳定，并于2017-02-27下线了该接口，现估计无法正常使用，请知悉！

- 请求方式：`GET/POST`
- 请求地址：https://bird.ioliu.cn/weather
- 返回值类型：`json/jsonp/xml`

|名称|类型|必须|说明|  
|----|----|----|----|
|city|string|是|要查询的城市，如：温州、上海、北京|
|type|string|否|返回数据的格式,`xml`或`json`，默认`json`|
|callback|string|否|需要用到`jsonp`时加此参数(**`POST`方式请求时`jsonp`无效**)|
