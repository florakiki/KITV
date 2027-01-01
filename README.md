# KITV 2.0.2

<p>
  <a href="https://github.com/florakiki/KITV/releases/latest"><img alt="release" src="https://img.shields.io/github/v/release/florakiki/KITV?display_name=tag&label=release&color=25D1DA"></a>
  <img alt="platform" src="https://img.shields.io/badge/platform-Android%20TV%20%7C%20手机%20%7C%20平板-25D1DA">
  <img alt="license" src="https://img.shields.io/badge/license-GPL--3.0-green">
</p>

> 📢 **KITV 影音交流群：https://t.me/kitvchat**

下载见 [Releases](https://github.com/florakiki/KITV/releases/latest)。

## 界面

### 电视版

![电视首页](docs/screenshots/tv-home.jpg)
![电视选集](docs/screenshots/tv-episode.jpg)
![电视设置](docs/screenshots/tv-settings.jpg) ![电视直播](docs/screenshots/tv-live.jpg)

### 手机版

<p>
  <img src="docs/screenshots/mobile-home.jpg" width="32%" alt="手机点播">
  <img src="docs/screenshots/mobile-episode.jpg" width="32%" alt="手机选集">
  <img src="docs/screenshots/mobile-live.jpg" width="32%" alt="手机直播">
</p>

## 四个版本

| 版本 | 适用设备 | 说明 |
| --- | --- | --- |
| 电视版 2.0.2 | Android TV / 电视盒子 | 正式版，轻量纯净 |
| 手机版 2.0.2 | 手机 / 平板 | 正式版，轻量纯净 |
| 电视版Pro 2.0.2 | Android TV / 电视盒子 | 内置智能代理 |
| 手机版Pro 2.0.2 | 手机 / 平板 | 内置智能代理 |

KITV 是为电视、手机和平板打造的影音播放器，分正式版和 Pro 版。正式版轻量纯净，Pro 版内置智能代理，其它功能两版一致。点播支持 JS、Py 蜘蛛，新旧写法都兼容。

## 电视大屏体验
- 首页专区、分类海报一目了然，遥控器焦点清晰，上下左右顺手
- 选集页上半视频、下半选集，片名完整显示，倒序、范围、线路、收藏一排搞定
- 直播三列：上一级、栏目、频道，换台快，记住上次看的台
- 设置页二维码扫码配置，手机浏览器就能填点播、直播、壁纸
- 网页已存地址点选切换，点播青色、直播绿色、壁纸紫色分清，使用中一眼看到，删除先确认防误删
- 壁纸可保存、本地用作，专区里有选配置，直接选已添加的点播

## 手机平板体验
- 深蓝青整套界面，点播、直播、最近、收藏、设置五大栏
- 顶栏只显示当前专区，点开切换，旁边搜索
- 选集页视频在上、选集在下，线路、收藏、倒序、全屏一排
- 横屏自动全屏，竖屏退出，左边缘右拉返回
- 直播小窗加栏目台名，海报大小可调
- 启动图手机平板都居中正常显示，不拉伸不变形

## 蜘蛛兼容
- 新版 JS、旧版 JS、Py 蜘蛛都能读，旧协议自动适配
- 请求失败自动翻路线重试，空结果不覆盖好缓存
- 迅雷磁力、种子播放支持
- 搜索、分类、详情、选集、播放全链路打通

## 支持的协议和格式
### 蜘蛛协议
- 新版 JS 蜘蛛：模块协议，init、home、category、detail、play、search 全支持
- 旧版 JS 蜘蛛：旧协议自动适配，homeVod、category、detail、play、search 都能读
- JS 常用能力：req 同步请求、local 本地存储、md5X、自定义请求头、Cookie、重定向
- Py 蜘蛛：Spider 基类，homeContent、categoryContent、detailContent、playerContent、searchContent 全支持
- Py 旧写法兼容：fetch、post、html、getName、localProxy、少参数方法、返回值字符串都能读
- Node 蜘蛛：Pro 版内置 Node 运行环境，正式版不带
- 请求失败自动翻路线：直连失败走代理，代理失败走直连，成功路线记住

### 配置和直播列表
- 点播配置：JSON 格式，站点、分类、解析、直播、壁纸一并配置
- 直播列表：m3u、txt 分组格式，台名、台标、分组、回看参数
- vstc 台号列表：裸台号自动转本地网关播放
- TVBus、HSJ 网关流：本地 HLS 网关组装播放
- 已保存点播、直播、壁纸多份切换，网页点选、删除确认

### 播放协议
- HTTP、HTTPS 直链播放
- HLS：m3u8 直播和点播，含多码率、加密分片、直播偏移
- DASH：mpd 播放
- 常见文件：MP4、MKV、AVI、MOV、FLV、TS、WebM
- 磁力链接、种子文件：迅雷引擎边下边播
- YouTube 直播：纯取视频流，720p 限码率防缓冲，机器人墙换节点
- 自定义请求头、User-Agent、Referer、Cookie 播放
- CENC 加密流支持

### 分流和代理（Pro 版）
- 代理协议：VMess、VLESS、Trojan、Shadowsocks、Hysteria2 等主流节点
- 订阅格式：Clash YAML、Base64 通用订阅
- 分流规则：域名、后缀、关键词、IP 段，国内直连国外代理
- 规则文件导入，最多100条，非法自动丢弃

### 字幕和其它
- 外挂字幕加载，字幕偏移可调
- 倍速播放、画面比例、填充模式
- 预载下集、续播、收藏、历史、搜索记录

## 播放能力
- 直播、点播、YouTube 新闻直播纯取视频流，出画面快
- 画质增强：锐化、伽马、暗部，多档预设，默认关不影响原画
- 预载下集默认开，续播记住位置
- 去片头片尾可手动设秒数，源支持时自动跳
- 退出播放页声音立即停，不后台偷播

## 智能恢复
- 播放中断自动重试最多6轮：Pro 版换节点、重取交替，正式版重新取流
- 缓冲低于10秒后台提前备新地址，旧画面继续播，备好无缝切
- 直播缓冲加大，节点抖动不容易断
- 还没出第一帧失败也继续重试，不停在无法播放

## Pro 版智能代理
- 内置代理核心，开 App 后台自动列队测速，播放中不抢带宽
- 队列1+4不锁死，卡住自动切下一条
- 真实下载测速挑节点，不拿延迟冒充速度
- 国内直连、国外代理自动判断，判断不准默认代理
- 未知域名直连失败自动走代理并记住路线
- 分流规则可网页导入文件、添加删除，最多100条
- Logo 圆圈外代理点，关白开绿，短按开关、长按看状态
- 机器人墙自动换节点重取

## 其它
- 检查更新按本机平台只显示本机版本
- 正式版无代理更轻量，Pro 版适合需要代理的网络
- 电视版、手机版、电视版Pro、手机版Pro，全部 2.0.2

## 致谢

- 基于 [FongMi/TV](https://github.com/FongMi/TV)
