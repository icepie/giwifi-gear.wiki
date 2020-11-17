# 清单

GATEWAY = GiWiFi网关

|   请求地址  | 接口功能  | 请求方式  |
|  ----  | ----  | ----  |
| http://test.gwifi.com.cn/ | 初始连接时获取网关 | GET |
| GATEWAY/getApp.htm?action=getAuthState&os=? | 获取认证状态| GET |


# 详情
## 初始连接时获取网关

## 获取认证状态

### 已认证
``` json
{"resultCode":0,"data":"{\"app_url\":\"http:\/\/172.21.1.4\/gbapp\/20200729\/giwifi-2.4.1.3.apk\",\"auth_state\":2,\"online_time\":10,\"auth_sta_type\":1,\"custom_tips\":\"\u6709WiFi\u7684\u5730\u65b9\uff0c\u5c31\u662f\u5bb6\u56ed\"}"}
```

### 未认证
``` json
{"resultCode":0,"data":"{\"app_url\":\"http:\/\/172.21.1.2\/gbapp\/20200729\/giwifi-2.4.1.3.apk\",\"auth_state\":1,\"online_time\":0,\"redirect_url\":\"http:\/\/login.gwifi.com.cn\/cmps\/admin.php\/api\/login\/?gw_address=172.21.1.2&gw_port=8060&gw_id=GWIFI-luoyangligong2&ip=10.19.100.204&mac=20:f4:78:0b:4a:f9&url=&apmac=&ssid=&jump=account\",\"app_download_switch\":1,\"web_auth_switch\":0,\"custom_tips\":\"\u6709WiFi\u7684\u5730\u65b9\uff0c\u5c31\u662f\u5bb6\u56ed\"}"}% 
```
