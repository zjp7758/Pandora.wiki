## JSON格式，其中, key后面有星号后缀("*")，表示该项是required，不能为空，否则可以为空。值的类型目前支持两种: 整型("i"), 字符串(s)，长整形("int64")
## device info for mobile
+ schema-deviceinfo-1.0.0.json
```
{
"name":"deviceinfo",
"version":"1.0.0",
"items":[
  [0,"IMEI","s","International Mobile Equipment Identity"],
  [1,"IMSI","s","International Mobile Subscriber Identification Number"],
  [2,"Brand","s"],
  [3,"DeviceModel","s"],
  [4,"Resolution","s"],
  [5,"Carrier","s"],
  [6,"Access","s"],
  [7,"AccessSubType","s"],
  [8,"Locale","s"],
  [9,"Mac","s"],
  [10,"WireMac","s"],
  [11,"DataSensoringVersion","s"],
  [12,"OSVersion","s"],
  [13,"UserName","s"],
  [14,"UserID","s"],
  [15,"LLUserName","s"],
  [16,"LLUserID","s"],
  [17,"Timezone","s"],
  [18,"UUID*","s"],
  [19,"Args","s"]
 
]
}
```
+ systemsnapshot //系统性能探测
```
schema-systemsnapshot-1.0.0.json
{
"name":"systemsnapshot",
"version":"1.0.0",
"items":[
  [0,"MemoryAvail","int64"],
  [1,"SystemAvail","int64"],
  [2,"DataAvail","int64"],
  [3,"SdCardAvail","int64"],
  [4,"ExtSdCardAvail","int64"],
  [5,"CacheAvail","int64"],
  [6,"BatteryAvail","i"],
  [7,"SdCardEmulated","i"],
  [8,"ExtSdCardIsPrimary","i"],
  [9,"Args","s"]
]
}
```
+ cmns (compatible to previous format)
```
schema-cmns-1.0.0.json
{
"name":"cmns",
"version":"1.0.0",
"items":[
  [0,"AppKey*","s"],
  [1,"AppName*","s"],
  [2,"Channel","s"],
  [3,"AppVersion","s"],
  [4,"SubEventId","i"],
  [5,"ModuleName","s"],
  [6,"Args","s"]
]
}
```
+ locationrequest
```
schema-locationrequest-1.0.0.json
{
"name":"locationrequest",
"version":"1.0.0",
"items":[
  [0,"AppName*","s"],
  [1,"Method*","s"],
  [2,"Client","s"],
  [3,"Priority","i"],
  [4,"Interval","i"],
  [5,"FastestInterval","i"],
  [6,"NeedAddr","i"],
  [7,"Timeout","i"],
  [8,"Displacement","i"],
  [9,"Listsize","i"],
  [10,"LocId","s"],
  [11,"Args","s"]
]
}
```
+ session info//app级的session信息，在操作系统上体现为activity或者page,根据应用或者服务所属行业的不同可以做不同的扩展定义
```
schema-sessioninfo-1.0.0.json
{
"name":"sessioninfo",
"version":"1.0.0",
"items":[
  [0,"AppKey","s","appkey"],
  [1,"AppVersion","s","app_version"],
  [2,"AppVersionCode","s"],
  [3,"AppName*","s"],
  [4,"AppType","i", "0-host, 1-container"],
  [5,"Channel","s"],
  [6,"Channel_name","s"],
  [7,"UserId","s"],
  [8,"UserNick","s"],
  [9,"SessionId","s"],
  [10,"PreSession","s"],
  [11,"StartTs","s","开始时间"],
  [12,"StopTs","s","结束时间"],
  [13,"Args","s"]
]
}
```
+ page enter
```
schema-pageenter-1.0.0.json
{
"name":"pageenter",
"version":"1.0.0",
"items":[
  [0,"PageName*","s","Page name or activity/service name"],
  [1,"LaunchTime","i"],
  [2,"LaunchType*","i","0-cool launch; 1-warm launch"],
  [3,"SessionId*","s"],
  [4,"Args","s"]
]
}
```
+ page leave
```
schema-pageleave-1.0.0.json
{
"name":"pageleave",
"version":"1.0.0",
"items":[
  [0,"PageName*","s","Page name or activity/service name"],
  [1,"SessionId*","s"],
  [2,"Args","s"]
]
}
```
+ download
```
schema-download-1.0.0.json
{
"name":"download",
"version":"1.0.0",
"items":[
  [0,"Title*","s"],
  [1,"Source*","s"],
  [2,"StartTs","int64"],
  [3,"StopTs","int64"],
  [4,"Status","i","0-success, 1-failure"],
  [5,"Duration","i","download time in seconds"],
  [6,"Type","i","0-normalData, 1-appPackage, 3-video, 4-audio"],
  [7",SessionId","s"],
  [8,"Args","s"]
]
}
```
+ packagechange
```
schema-packagechange-1.0.0.json
{
"name":"packagechange",
"version":"1.0.0",
"items":[
  [0,"PackageName*","s","应用包名"],
  [1,"PackageVersion","s","应用版本"],
  [2,"PackageVersionCode","s"],
  [3,"PackageType","i", "0-host, 1-container"],
  [4,"Description","s","应用描述"],
  [5,"Trigger","s","通过哪些应用安装与更新"],
  [6,"Path","s","应用的安装路径"],
  [7,"Source","s","PageCenter, etc."],
  [8,"Operation","i","0-install, 1-uninstall, 2-upgrade"],
  [9,"SessionId","s"],
  [10,"Args","s"]
]
}
```
+ app crash
```
schema-crash-1.0.0.json
{
"name":"crash",
"version":"1.0.0",
"items":[
  [0,"AppName*","s"],
  [1,"PageName*","s"],
  [2,"Type*","s"],
  [3,"CallStack","s"],                  //可选
  [4,"Detail","s"],
  [5,"Args","s"]
]
}
```
+ select
```
schema-select-1.0.0.json
{
"name":"select",
"version":"1.0.0",
"items":[
  [0,"PageName*","s"],
  [1,"ControlName*","s"],
  [2,"Index*","i"],
  [3,"X","i"],
  [4,"Y","i"],
  [5,"SessionId*","s"],
  [6,"Args","s"]
]
}
```
+ click
```
schema-click-1.0.0.json
{
"name":"click",
"version":"1.0.0",
"items":[
  [0,"PageName*","s"],
  [1,"ControlName*","s"],
  [2,"e_type*","i"],
  [3,"subcontent","s"],
  [2,"SessionId*","s"],
  [3,"Args","s"]
 
]
}
```
+ text
```
schema-text-1.0.0.json
{
"name":"text",
"version":"1.0.0",
"items":[
  [0,"PageName*","s"],   // 桌面： page://homeshell.yunos.com/homeshell
  [1,"ControlName*","s"],
  [2,"Content","s"],
  [3,"Type","i", "0-typing, 1-voice"],
  [4,"SessionId*","s"],
  [5,"Args","s"]
]
}
```
+ customized // 自定义事件
```
schema-customized-1.0.0.json
{
"name":"customized",
"version":"1.0.0",
"items":[
  [0,"EventName*", "s"],
  [1,"PageName","s"],
  [2,"SessionId*","s"],
  [3,"Args","s"]
]
}
```
+ viewenter
```
schema-viewenter-1.0.0.json
{
"name":"viewenter",
"version":"1.0.0",
"items":[
  [0,"ViewName","s"],
  [1,"FromPage","s"],
  [2,"LaunchTime","i"],
  [3,"SessionId*","s"],
  [4,"Args","s"]
]
}
```
+ viewleave
```
schema-viewleave-1.0.0.json
{
"name":"viewleave",
"version":"1.0.0",
"items":[
  [0,"ViewName","s"],
  [1,"FromPage","s"],
  [2,"SessionId*","s"],
  [3,"Args","s"]
]
}
```
+ systemstatus // 开关机事件
schema-systemstatus-1.0.0.json
```
{
"name":"systemstatus",
"version":"1.0.0",
"items":[
  [0,"Status*", "i"], // 1表示开机，0表示关机
  [1,"Uptime","int64"], // 关机时才有，表示从开机到关机的运行时间
  [2,"Args","s"]
]
}
```
+ preinstalledpackage // 预装应用
```
schema-preinstalledpackage-1.0.0.json
{
"name":"preinstalledpackage",
"version":"1.0.0",
"items":[
  [0,"PackageName*","s"],
  [1,"PackageVersion","s"],
  [2,"Path","s"],
  [3,"Args","s"]
]
}
```
+ trafficstat //流量监控
```
schema-packagechange-1.0.0.json
{
"name":"trafficstat",
"version":"1.0.0",
"items":[
  [0,"AppName*","s","应用名"],
  [1,"Type*","s","流量统计周期"],
  [2,"MobileDataUse*","s","移动数据使用"],
  [3,"WifiUse*","s", "wifi使用"],
  [4,"Time*","s","统计时间"],
  [5,"Args","s","预留"]
]
}
```

## data driver 之数据采集上传策略
## 备注：
+ 1.数据存储满10万条开始删除
+ 2.数据上传带优先级标签
+ 3.全量实时上传可以标签实现
+ 4.全量的数据不限制流量
+ 5.非全量数据流量上限100K
+ 6.静默时候不上传数据（wifi不受静默限制）
+ 7.服务端错误信息返回时间等待为30秒

## DataDriver日志上传

DataDriver收集到的日志实时写到metaq里(根据param的实时优先级，决定是否写到磁盘上)

加密方式：RSA加密AES的秘钥，AES加密数据内容

压缩方式：gzip

返回码：

0：正常

11：http header没有“X-K"

12：http header没有”X-A“

21：key解密异常或者为null

22：内容解密异常或者为null

30：消息转发失败

99：http body读取异常或者为空

日志内容格式：

growingio ，诸葛io用的是https协议

日志上传协议	优点	缺点
http+rsa+aes	http优点： 
标准化，文本化协议
开发效率高，简单，稳定
能很容易与其他语言或框架进行对接；有成熟的编程框架；有现成的版本升级与兼容的方案；有配套的中间件	http的缺点：定义自己的包头，会有几十个字节

加密：需要自己实现加密算法
https=http +ssl	自带加密功能	流量消耗大，一次请求，光证书就差不多5k了
UT基于TNet网络库的自定义协议+slight ssl加密 
省掉了包头的流量 
+ 省掉了一次证书传输	1、不对外开放 
2、也不一定适合IOT多端设备
自定义协议+加密算法（适合性能要求非常苛刻的场景）	省掉包头的流量，按多端网络情况来设计  
1、开发周期较长+客户端服务端都要改 