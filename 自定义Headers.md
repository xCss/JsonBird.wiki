## 自定义headers

在`v2`接口中目前支持两种`自定义headers`方式：
### 1. 将`自定义headers`写在请求头里

```json
POST /v2 HTTP/1.1
Host: bird.ioliu.cn
Content-Type: application/x-www-form-urlencoded
Cache-Control: no-cache
...
somekey: 1
somekeys: 2 
```

### 2. 将`自定义headers`作为参数发送
```json
s:女儿情
offset:10
limit:10
type:1
headers:{
    somekey:1,
    somekeys:2
}
```