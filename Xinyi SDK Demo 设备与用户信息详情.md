# Xinyi SDK Demo 设备与用户信息详情

本文档基于提供的 JSON 数据，以结构化形式呈现 “Xinyi SDK Demo” 应用相关的设备参数、用户信息、隐私设置及广告配置等核心数据。

## 一、广告与请求基础信息



| 字段名称             | 字段值                                  | 说明                                           |
| ---------------- | ------------------------------------ | -------------------------------------------- |
| request\_id      | ffa9dea0-d498-460a-b74c-fea3542966f9 | 广告请求唯一标识，用于追踪单次广告请求的全流程                      |
| ad\_unit\_id     | F659DD00E21E44A7A309B3EF6BF9592C     | 广告单元 ID，用于定位具体的广告展示位置（如应用内某一 Banner 位、插屏位）   |
| sdk\_version     | local                                | 当前集成的广告 SDK 版本为本地测试版，非正式线上版本                 |
| is\_self\_render | true                                 | 广告渲染方式为 “自渲染”，即由应用端自行处理广告素材的展示逻辑，而非 SDK 托管渲染 |

## 二、设备标识信息



| 字段名称                     | 字段值                                  | 说明                                                    |
| ------------------------ | ------------------------------------ | ----------------------------------------------------- |
| oaid                     | d5e14120-6ee7-42b2-9649-8a909a7ab8c9 | 安卓设备唯一广告标识（Open Advertising ID），用于在保护用户隐私前提下进行广告定向与归因 |
| android\_advertising\_id | d5e14120-6ee7-42b2-9649-8a909a7ab8c9 | 与 OAID 值一致，同为安卓设备的广告标识，部分场景下用于兼容不同 SDK 的字段命名规范        |
| imei                     | 空字符串                                 | 国际移动设备识别码（IMEI），此处为空，符合隐私保护要求（非必要不获取敏感设备标识）           |
| android\_id              | 807b6c5d0415b6c6                     | 安卓系统级设备标识，由系统生成，用于区分不同设备，但可能随系统重置而变化                  |
| boot\_mark               | 5e886706-2ad0-4a24-a9c4-95712ee1c4fb | 设备启动标识，可能用于标记设备本次启动周期，辅助判断设备状态稳定性                     |
| update\_mark             | 1758857279.767000721                 | 设备更新标识（时间戳格式），对应时间需结合实际时区校准，可能标记系统或应用的最近更新时间          |

## 三、设备硬件与系统信息

### 1. 设备品牌与型号



| 字段名称  | 字段值                  | 说明                                            |
| ----- | -------------------- | --------------------------------------------- |
| model | sdk\_gphone64\_arm64 | 设备型号为谷歌 SDK 模拟器（64 位 ARM 架构），常用于应用与 SDK 的测试环境 |
| make  | Google               | 设备制造商为谷歌（Google）                              |
| brand | google               | 设备品牌为谷歌（Google）                               |

### 2. 系统版本与编译信息



| 字段名称                 | 字段值             | 说明                                     |
| -------------------- | --------------- | -------------------------------------- |
| os                   | android         | 设备操作系统为安卓（Android）                     |
| os\_version          | 16              | 安卓系统版本号为 16（对应 API Level 35，为较新的系统版本）  |
| rom\_version         | BP41.250822.007 | 设备 ROM 版本号，通常由设备厂商定制，包含系统补丁与厂商优化信息     |
| sys\_compiling\_time | 1756952097000   | 系统编译时间戳（毫秒级），对应时间需结合时区校准，标记系统固件的编译生成时间 |

### 3. 设备硬件资源



| 字段名称          | 字段值        | 说明                                 |
| ------------- | ---------- | ---------------------------------- |
| memory\_total | 2067193856 | 设备总内存大小，约 2GB（1GB=1073741824 字节）   |
| disk\_total   | 6228115456 | 设备总存储容量，约 5.8GB（1GB=1073741824 字节） |
| is\_root      | false      | 设备未获取 Root 权限，处于默认的系统安全权限状态        |

### 4. 屏幕参数



| 字段名称              | 字段值   | 说明                                             |
| ----------------- | ----- | ---------------------------------------------- |
| screen\_width     | 1080  | 屏幕宽度为 1080 像素                                  |
| screen\_height    | 2400  | 屏幕高度为 2400 像素                                  |
| screen\_dpi       | 420   | 屏幕像素密度（DPI）为 420，属于 “超高密度屏（XHDPI）” 范畴，显示精度较高   |
| screen\_px\_ratio | 2.625 | 屏幕像素比例（设备物理像素与逻辑像素的比值），即 1 个逻辑像素对应 2.625 个物理像素 |

### 5. 网络与位置信息



| 字段名称             | 字段值                | 说明                                                                          |
| ---------------- | ------------------ | --------------------------------------------------------------------------- |
| plmn             | 310260             | 公共陆地移动网络（PLMN）代码，“310” 为美国移动国家码（MCC），“260” 为具体运营商网络代码（MNC），表明设备当前接入美国某运营商网络 |
| connection\_type | 5g                 | 设备当前网络连接类型为 5G（第五代移动通信技术）                                                   |
| orientation      | portrait           | 屏幕显示方向为 “竖屏”（portrait 模式）                                                   |
| geo\_latitude    | 37.421998333333335 | 设备地理位置纬度，约为 37.422°（对应美国加利福尼亚州山景城附近，谷歌总部所在地周边）                              |
| geo\_longitude   | -122.084           | 设备地理位置经度，约为 - 122.084°（与上述纬度对应同一地理区域）                                       |
| geo\_accuracy    | 5                  | 地理位置精度为 5 米，即定位结果与设备实际位置的误差不超过 5 米，属于高精度定位                                  |

## 四、应用信息



| 字段名称         | 字段值               | 说明                                             |
| ------------ | ----------------- | ---------------------------------------------- |
| app\_name    | Xinyi SDK Demo    | 应用名称为 “Xinyi SDK Demo”，是用于测试 Xinyi SDK 功能的演示应用 |
| app\_bundle  | com.xy.sdk.sample | 应用唯一包名（Bundle ID），用于在应用商店和系统中唯一标识该应用           |
| app\_version | local-debug       | 应用版本为本地调试版，非正式发布版本，通常用于开发阶段的功能测试               |
| language     | en-US             | 应用当前使用的语言为 “英语 - 美国”（en-US），即应用界面与交互文本为美式英语    |

## 五、用户信息



| 字段名称          | 字段值              | 说明                                                          |
| ------------- | ---------------- | ----------------------------------------------------------- |
| user.id       | test\_id         | 用户唯一标识（测试环境下的模拟 ID，非真实用户 ID）                                |
| user.gender   | 1                | 用户性别标识，“1” 通常代表 “男性”（具体映射规则需结合业务定义，部分场景下 “0” 代表女性、“2” 代表未知） |
| user.age      | 18               | 用户年龄为 18 岁                                                  |
| user.keywords | \["sdk", "test"] | 用户兴趣关键词，表明该测试用户的标签为 “SDK” 和 “测试”，用于广告定向推荐（如推送 SDK 相关的工具类广告） |

## 六、隐私合规设置



| 字段名称           | 字段值  | 说明                                                                   |
| -------------- | ---- | -------------------------------------------------------------------- |
| privacy.ccpa   | 1    | 符合《加州消费者隐私法案》（CCPA）要求，“1” 通常代表用户同意相关数据处理权限（具体取值需结合合规规则，部分场景 “0” 为拒绝） |
| privacy.gdpr   | 1    | 符合《通用数据保护条例》（GDPR，欧盟）要求，“1” 通常代表用户授予数据处理许可                           |
| privacy.coppa  | 1    | 符合《儿童在线隐私保护法》（COPPA，美国）要求，“1” 通常代表应用已确认用户非儿童或已获取儿童监护人授权              |
| privacy.lgpd   | 2    | 符合《一般数据保护法》（LGPD，巴西）要求，“2” 的具体含义需结合业务合规规则（可能代表 “部分授权” 或 “特定场景下的许可”）  |
| privacy.gpp    | 空字符串 | 全球隐私平台（GPP）协议相关配置为空，表明当前未启用 GPP 统一隐私管理框架                             |
| privacy.gppsid | 0    | GPP 协议中的 SID（供应商 ID）为 0，通常代表未指定具体的隐私供应商                              |


# 淘宝测试广告信息详情

本文档基于提供的 JSON 数据，以结构化形式呈现 “淘宝测试广告” 的基础配置、素材信息、交互规则、追踪链接功能及有效期等核心数据，为广告投放与效果监测提供参考。

## 一、广告基础信息



| 字段名称                                               | 字段值                                  | 说明                                                       |
| -------------------------------------------------- | ------------------------------------ | -------------------------------------------------------- |
| request\_id                                        | 92e240f1-5240-40c1-a0aa-4e06f5e329f7 | 本次广告请求的唯一标识，用于关联广告投放全流程的配置与数据追踪                          |
| price                                              | 100                                  | 广告价格（单位需结合业务场景确认，通常为单次展示 / 点击的定价）                        |
| is\_html\_snippet\_rendered\_by\_our\_server\_side | false                                | HTML 片段渲染方式为 “非服务端渲染”，即由客户端（如应用端）自行处理广告 HTML 素材的渲染逻辑     |
| action                                             | 7                                    | 广告行为类型标识（具体含义需结合业务定义，可能代表 “应用跳转”“商品浏览” 等特定行为）            |
| sld\_action                                        | 2                                    | 深度链接（SLD）行为类型标识（具体含义需结合业务定义，可能代表 “已安装应用唤起”“未安装应用引导下载” 等） |
| app\_bundle                                        | com.taobao.taobao                    | 广告关联应用的唯一包名，对应 “淘宝” APP，用于定位目标应用                         |
| target\_url                                        | 【淘宝活动页面跳转链接】                         | 广告目标跳转 URL，用户点击广告后将跳转至淘宝特定活动页面                           |
| deeplink\_url                                      | 【淘宝 APP 深度唤起链接】                      | 广告深度链接，若用户已安装淘宝 APP，点击后将直接唤起 APP 并跳转至目标页面；未安装则通常引导至下载页   |
| expiration\_time                                   | 3600000                              | 广告配置有效期，单位为毫秒，对应 1 小时（3600000 毫秒 = 60 分钟），有效期内广告配置保持生效   |

## 二、广告素材预加载与原生信息

### 1. 素材预加载链接



| 字段名称         | 字段值                    | 说明                                                   |
| ------------ | ---------------------- | ---------------------------------------------------- |
| preloads\[0] | 【阿里云 OSS 存储的广告主图链接】    | 广告主图预加载链接，存储于阿里云 OSS，分辨率为 1280x720，用于提前加载素材以提升广告展示速度 |
| preloads\[1] | 【mobrtb CDN 存储的广告图标链接】 | 广告图标预加载链接，存储于 mobrtb CDN，用于提前加载图标素材，避免展示时出现加载延迟      |

### 2. 原生广告素材信息（native\_adm）



| 字段名称                  | 字段值                    | 说明                                                                  |
| --------------------- | ---------------------- | ------------------------------------------------------------------- |
| title                 | 淘宝测试广告                 | 广告标题，明确广告主题为 “淘宝测试”                                                 |
| description           | 一图 - 一图标 - 两文          | 广告素材结构描述，表明广告包含 1 张主图、1 个图标及 2 段文本内容                                |
| icon\_url             | 【mobrtb CDN 存储的广告图标链接】 | 广告图标 URL，与 preloads \[1] 对应，用于展示广告品牌 / 应用图标                         |
| image\_url            | 【阿里云 OSS 存储的广告主图链接】    | 广告主图 URL，与 preloads \[0] 对应，为广告核心视觉素材                               |
| images\[0]            | 【阿里云 OSS 存储的广告主图链接】    | 广告图片列表，仅包含 1 张主图，与 image\_url 对应，用于兼容多图展示场景的配置                      |
| app\_name             | 淘宝                     | 广告关联应用名称，明确为 “淘宝” APP                                               |
| app\_desc             | 一图 - 一图标 - 两文          | 应用 / 广告素材描述，与 description 一致，补充说明素材结构                               |
| app\_desc\_url        | 【淘宝活动页面跳转链接】           | 应用描述跳转 URL，与 target\_url 对应，点击后跳转至淘宝活动页面                            |
| video\_autoplay\_type | 1                      | 视频自动播放类型标识（具体含义需结合业务定义，可能代表 “静音自动播放”“点击后播放” 等规则，此处广告无视频素材，该字段为兼容配置） |

## 三、广告交互触发配置



| 字段名称                  | 字段值 | 说明                                                          |
| --------------------- | --- | ----------------------------------------------------------- |
| shake\_threshold      | 1.5 | 摇一摇交互触发阈值（单位通常为加速度值），当设备摇晃加速度达到 1.5 时，触发广告相关交互（如展示弹窗、跳转页面等） |
| shake\_target\_count  | 2   | 摇一摇交互触发次数要求，用户需完成 2 次符合阈值的摇晃动作，才会触发广告交互                     |
| twist\_target\_degree | 40  | 扭转设备交互触发角度，当设备扭转角度达到 40 度时，触发广告相关交互（如切换素材、展示详情等）            |

## 四、广告效果追踪链接

### 1. 基础追踪（胜负通知）



| 字段名称                  | 字段值          | 说明                                                                           |
| --------------------- | ------------ | ---------------------------------------------------------------------------- |
| win\_notice\_tracker  | 【广告竞价成功追踪链接】 | 广告竞价成功追踪链接，含动态参数`{xy_sdk_price}`（将替换为实际广告价格），用于记录竞价成功事件                      |
| loss\_notice\_tracker | 【广告竞价失败追踪链接】 | 广告竞价失败追踪链接，含动态参数`{xy_sdk_loss_reason}`（将替换为竞价失败原因，如价格低于对手、素材不匹配等），用于记录竞价失败事件 |

### 2. 核心行为追踪（展示、点击）



| 字段名称                     | 字段值        | 说明                                                                                                   |
| ------------------------ | ---------- | ---------------------------------------------------------------------------------------------------- |
| impression\_trackers\[0] | 【广告展示追踪链接】 | 广告展示追踪链接，含动态参数`{xy_sdk_price}`（将替换为实际价格），当广告成功展示时触发，用于统计展示量（IMP）                                     |
| click\_trackers\[0]      | 【广告点击追踪链接】 | 广告点击追踪链接，含动态参数（深度链接状态`sld`、广告尺寸`width/height`、点击坐标`down_x/down_y/up_x/up_y`），用户点击广告时触发，用于精准统计点击行为与位置 |

### 3. 应用生命周期追踪（下载、安装、唤起）



| 字段名称                                         | 字段值                   | 说明                                                             |
| -------------------------------------------- | --------------------- | -------------------------------------------------------------- |
| download\_begin\_trackers\[0]                | 【应用下载开始追踪链接】          | 应用下载开始追踪链接，用户触发淘宝 APP 下载时触发，用于统计下载启动量                          |
| download\_ended\_trackers\[0]                | 【应用下载完成追踪链接】          | 应用下载完成追踪链接，APP 下载完成时触发，用于统计下载完成量                               |
| installed\_trackers\[0]                      | 【应用安装完成追踪链接】          | 应用安装完成追踪链接，APP 成功安装到设备时触发，用于统计安装量（CPI 相关指标）                    |
| deeplink\_app\_installed\_trackers\[0]       | 【深度链接 - APP 已安装追踪链接】  | 深度链接 - APP 已安装追踪链接，检测到用户已安装淘宝 APP 时触发，用于判断深度链接适用场景             |
| deeplink\_app\_not\_installed\_trackers\[0]  | 【深度链接 - APP 未安装追踪链接】  | 深度链接 - APP 未安装追踪链接，检测到用户未安装淘宝 APP 时触发，用于引导下载流程                 |
| deeplink\_app\_invoke\_success\_trackers\[0] | 【深度链接 - APP 唤起成功追踪链接】 | 深度链接 - APP 唤起成功追踪链接，通过深度链接成功唤起淘宝 APP 时触发，用于统计唤起成功率             |
| deeplink\_app\_invoke\_failed\_trackers\[0]  | 【深度链接 - APP 唤起失败追踪链接】 | 深度链接 - APP 唤起失败追踪链接，尝试唤起 APP 但失败时触发（如 APP 版本过低、系统限制等），用于排查唤起问题 |


# json

## 请求
```
{
    "request_id": "ffa9dea0-d498-460a-b74c-fea3542966f9",
    "ad_unit_id": "F659DD00E21E44A7A309B3EF6BF9592C",
    "oaid": "d5e14120-6ee7-42b2-9649-8a909a7ab8c9",
    "android_advertising_id": "d5e14120-6ee7-42b2-9649-8a909a7ab8c9",
    "imei": "",
    "android_id": "807b6c5d0415b6c6",
    "codes": {},
    "code_versions": {},
    "sdk_version": "local",
    "boot_mark": "5e886706-2ad0-4a24-a9c4-95712ee1c4fb",
    "update_mark": "1758857279.767000721",
    "model": "sdk_gphone64_arm64",
    "make": "Google",
    "brand": "google",
    "plmn": "310260",
    "connection_type": "5g",
    "orientation": "portrait",
    "language": "en-US",
    "os": "android",
    "os_version": "16",
    "rom_version": "BP41.250822.007",
    "sys_compiling_time": 1756952097000,
    "memory_total": "2067193856",
    "disk_total": "6228115456",
    "is_root": false,
    "screen_width": 1080,
    "screen_height": 2400,
    "screen_dpi": 420,
    "screen_px_ratio": 2.625,
    "geo_latitude": 37.421998333333335,
    "geo_longitude": -122.084,
    "geo_accuracy": 5,
    "app_name": "Xinyi SDK Demo",
    "app_bundle": "com.xy.sdk.sample",
    "app_version": "local-debug",
    "is_self_render": true,
    "user": {
        "id": "test_id",
        "gender": 1,
        "age": 18,
        "keywords": [
            "sdk",
            "test"
        ]
    },
    "privacy": {
        "ccpa": 1,
        "gdpr": 1,
        "coppa": 1,
        "lgpd": 2,
        "gpp": "",
        "gppsid": 0
    }
}
```

## 返回

```
{
    "request_id": "92e240f1-5240-40c1-a0aa-4e06f5e329f7",
    "price": 100,
    "is_html_snippet_rendered_by_our_server_side": false,
    "preloads": [
        "http:\/\/xinyi-cdn.oss-cn-beijing.aliyuncs.com\/whale\/static\/2025\/BGY-%E6%B7%98%E5%AE%9D%E5%8E%9F%E7%94%9F-20250408-1280x720%20%20(1).jpeg",
        "https:\/\/cdn.mobrtb.com\/whale\/static\/2021\/11\/10\/618b8d1655d54.jpg"
    ],
    "native_adm": {
        "title": "淘宝测试广告",
        "description": "一图-一图标-两文",
        "icon_url": "https:\/\/cdn.mobrtb.com\/whale\/static\/2021\/11\/10\/618b8d1655d54.jpg",
        "image_url": "http:\/\/xinyi-cdn.oss-cn-beijing.aliyuncs.com\/whale\/static\/2025\/BGY-%E6%B7%98%E5%AE%9D%E5%8E%9F%E7%94%9F-20250408-1280x720%20%20(1).jpeg",
        "images": [
            "http:\/\/xinyi-cdn.oss-cn-beijing.aliyuncs.com\/whale\/static\/2025\/BGY-%E6%B7%98%E5%AE%9D%E5%8E%9F%E7%94%9F-20250408-1280x720%20%20(1).jpeg"
        ],
        "app_name": "淘宝",
        "app_desc": "一图-一图标-两文",
        "app_desc_url": "https:\/\/star-link.taobao.com?slk_actid=100000000323&spm=2014.ugdhh.2200803434034.219881-8308-32896&bc_fl_src=growth_dhh_2200803434034_219881-8308-32896",
        "video_autoplay_type": 1
    },
    "action": 7,
    "target_url": "https:\/\/star-link.taobao.com?slk_actid=100000000323&spm=2014.ugdhh.2200803434034.219881-8308-32896&bc_fl_src=growth_dhh_2200803434034_219881-8308-32896",
    "deeplink_url": "tbopen:\/\/m.taobao.com\/tbopen\/index.html?source=auto&action=ali.open.nav&module=h5&bootImage=0&spm=2014.ugdhh.2200803434034.219881-8308-32896&bc_fl_src=growth_dhh_2200803434034_219881-8308-32896&materialid=219881&h5Url=https%3A%2F%2Fstar-link.taobao.com%3Fslk_actid%3D100000000323%26spm%3D2014.ugdhh.2200803434034.219881-8308-32896%26bc_fl_src%3Dgrowth_dhh_2200803434034_219881-8308-32896",
    "app_bundle": "com.taobao.taobao",
    "sld_action": 2,
    "shake_threshold": 1.5,
    "shake_target_count": 2,
    "twist_target_degree": 40,
    "win_notice_tracker": "https:\/\/api.mobrtb.com\/tracker?request_id=d3b0kf4glugqi69ccms0&log_event_type=16&monetizer_id=71&monetizer_adx_transaction_price={xy_sdk_price}",
    "loss_notice_tracker": "https:\/\/api.mobrtb.com\/tracker?request_id=d3b0kf4glugqi69ccms0&log_event_type=17&monetizer_id=71&monetizer_adx_transaction_loss_reason={xy_sdk_loss_reason}",
    "impression_trackers": [
        "https:\/\/api.mobrtb.com\/tracker?request_id=d3b0kf4glugqi69ccms0&log_event_type=7&monetizer_id=71&monetizer_adx_transaction_price={xy_sdk_price}"
    ],
    "click_trackers": [
        "https:\/\/api.mobrtb.com\/tracker?request_id=d3b0kf4glugqi69ccms0&log_event_type=8&monetizer_id=71&sld={xy_sdk_sld}&width={xy_sdk_width}&height={xy_sdk_height}&down_x={xy_sdk_click_down_x}&down_y={xy_sdk_click_down_y}&up_x={xy_sdk_click_up_x}&up_y={xy_sdk_click_up_y}"
    ],
    "download_begin_trackers": [
        "https:\/\/api.mobrtb.com\/tracker?request_id=d3b0kf4glugqi69ccms0&log_event_type=13&monetizer_id=71"
    ],
    "download_ended_trackers": [
        "https:\/\/api.mobrtb.com\/tracker?request_id=d3b0kf4glugqi69ccms0&log_event_type=14&monetizer_id=71"
    ],
    "installed_trackers": [
        "https:\/\/api.mobrtb.com\/tracker?request_id=d3b0kf4glugqi69ccms0&log_event_type=15&monetizer_id=71"
    ],
    "deeplink_app_installed_trackers": [
        "https:\/\/api.mobrtb.com\/tracker?request_id=d3b0kf4glugqi69ccms0&log_event_type=20&monetizer_id=71"
    ],
    "deeplink_app_not_installed_trackers": [
        "https:\/\/api.mobrtb.com\/tracker?request_id=d3b0kf4glugqi69ccms0&log_event_type=19&monetizer_id=71"
    ],
    "deeplink_app_invoke_success_trackers": [
        "https:\/\/api.mobrtb.com\/tracker?request_id=d3b0kf4glugqi69ccms0&log_event_type=22&monetizer_id=71"
    ],
    "deeplink_app_invoke_failed_trackers": [
        "https:\/\/api.mobrtb.com\/tracker?request_id=d3b0kf4glugqi69ccms0&log_event_type=21&monetizer_id=71"
    ],
    "expiration_time": 3600000
}
```
