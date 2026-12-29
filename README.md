<div align="center">

# 红果短剧 TV 定制版

**面向 Android TV 与电视盒子的第三方红果短剧大屏客户端（非官方）**

基于开源项目 [N3urda/hongguoTV](https://github.com/N3urda/hongguoTV)（GPL-3.0）深度定制，采用 Kotlin 原生 View 与 AndroidX Media3 构建，围绕遥控器焦点、播放工具箱、影院珊瑚视觉与自动更新做了系统增强。

[![Latest Release](https://img.shields.io/github/v/release/mmyy1793890844/hongguo-tv?style=flat-square&label=release)](https://github.com/mmyy1793890844/hongguo-tv/releases/latest)
[![License](https://img.shields.io/github/license/mmyy1793890844/hongguo-tv?style=flat-square)](LICENSE)
![Platform](https://img.shields.io/badge/platform-Android%20TV%20%7C%20TV%20Box-3DDC84?style=flat-square&logo=android&logoColor=white)
![Android](https://img.shields.io/badge/Android-6.0%2B%20(API%2023)-3DDC84?style=flat-square&logo=android&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-2.x-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![Media3](https://img.shields.io/badge/Media3-ExoPlayer-000000?style=flat-square)

[下载最新版本](https://github.com/mmyy1793890844/hongguo-tv/releases/latest) · [更新日志](CHANGELOG.md) · [问题反馈](https://github.com/mmyy1793890844/hongguo-tv/issues) · [上游项目](https://github.com/N3urda/hongguoTV)

</div>

---

## 项目简介

**红果短剧 TV 定制版（hongguo-tv）** 是一款面向 Android TV / 电视盒子的第三方短剧大屏客户端（非官方），包名 `com.hongguotv.nativeapp`。项目基于开源项目 [N3urda/hongguoTV](https://github.com/N3urda/hongguoTV) 进行定制开发，采用 **Kotlin + 原生 Android View + AndroidX Media3**，不包含 WebView、Node、React Native 或 JavaScript 引擎。

在保留上游完整播放与账号能力的基础上，本项目重点完善了以下体验：

- **大屏交互**：影院珊瑚视觉体系、焦点光晕、圆角海报与更顺滑的焦点移动动画。
- **品牌视觉**：桌面应用图标与软件内左侧栏品牌标识统一为「卡通红果播放键」（深墨黑影院圆底 + 珊瑚橙光环 + 3D 卡通红果 + 翠绿叶子 + 白色播放键）。
- **剧集浏览**：多季剧集完整标题与「第 X 季 · 多季连播」徽章、多季连播、选集分组原位切换。
- **播放器体验**：主控栏图标化、单层「播放工具箱」底部抽屉、清晰度 / 倍速 / 画面 / 旋转 / 定时 / 弹幕一站管理。
- **本地片库**：读取 NAS 上的短剧目录，按剧集与分集离线播放。
- **多端联动**：同一局域网内的手机可通过「手机控制台」搜索、遥控电视与管理账户片单。
- **自动更新**：NAS 主源 → 国内加速 → GitHub Releases 三源更新，下载后校验哈希与签名再覆盖安装。

> 当前最新版本：**v1.4.5-custom**（versionCode 81）。本仓库用于发布 APK、维护项目文档，并作为应用内自动更新源。本轮进展见 [今日工作总结（2026-12-30）](docs/今日工作总结_20261230.md)。

## 界面预览

<table>
  <tr>
    <td align="center" colspan="2"><img src="docs/screenshots/home.jpg" alt="红果短剧 TV 首页" width="100%" /></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/detail.jpg" alt="剧集详情页" width="100%" /></td>
    <td align="center"><img src="docs/screenshots/search.jpg" alt="多季搜索结果" width="100%" /></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/player.jpg" alt="播放器主控栏" width="100%" /></td>
    <td align="center"><img src="docs/screenshots/toolbox.jpg" alt="播放工具箱" width="100%" /></td>
  </tr>
  <tr>
    <td align="center" colspan="2"><img src="docs/screenshots/library.jpg" alt="本地片库" width="86%" /></td>
  </tr>
</table>

## 功能特性

### 首页与内容发现

- **首页**：顶部「接着看」继续观看大卡片（一键续播或查看详情）+ 个性化推荐流；支持「左右选剧 · 上下切换分区」。
- **随心看**：全屏沉浸式推荐流，支持自动播放。
- **找剧**：按类型、题材等多条件筛选，随时收起 / 展开筛选条件。
- **排行榜**：基于热播榜单展示，支持按题材筛选与完整榜单读取。
- **搜索**：支持剧名 / 拼音首字母输入、搜索联想、搜索历史、TV 屏幕键盘与手机输入；搜索结果支持分页，多季剧集分别展示并高亮「第 X 季」，窄卡片下集数独立成行不被截断。
- **我的**：观看历史（本机与账户合并、按最近观看排序）、收藏、账户预约、收藏更新提醒。
- **本地片库**：读取 NAS `duanju` 目录中的本地短剧文件，按剧集列表 → 分集列表 → 播放逐层浏览，支持离线播放与自动连播下一集。

### 剧集详情与选集

- 剧集详情页展示封面、完整标题、总集数、题材标签、简介与制作方信息。
- 主操作区：继续观看 / 开始观看、评论（按当前集）、账户收藏、完整简介、制作方作品。
- **更多操作底部抽屉**：账户收藏管理、稍后看、从头播放、展开 / 收起简介、制作方作品、完整信息统一收纳。
- **选集分组**：每 20 集一组，支持“跳转集数”，高亮当前集与上次续播位置；切换分组采用原位局部替换，不重载海报和简介、不闪屏。
- 相关作品列表向下浏览时焦点自动重绑，避免长列表焦点丢失。

### 播放器与弹幕

- **Media3 ExoPlayer**：支持多清晰度选档，按码率权重自动选择更优线路；可选默认清晰度、默认倍速、画面模式（完整画面 / 等比铺满 / 拉伸铺满）与画面旋转（仅旋转视频）。
- **播放工具箱**：主控栏由「播放 / 暂停、选集、倍速、弹幕设置、更多设置」5 个等宽图标按钮组成；「更多设置」进入单层底部抽屉，集中管理：
  - 清晰度、倍速、画面模式、画面旋转
  - 定时关闭（定时停止播放并保存观看位置）
  - 从头播放本集、常驻播放进度、弹幕设置
  - 伴机代解码（局域网电脑伴机转码，高级选项）
  - 重置设备能力记录
- **智能连播**：自动播放下一集、跨季自动连播；视频播完后自动接续下一集。
- **时间轴弹幕**：真实时间轴弹幕渲染与弹幕设置，无弹幕内容时不使用普通评论代替；画面顶部三行弹幕贴顶显示。
- **播放时钟**：支持关闭 / 操作时显示 / 始终显示三种模式。
- **设备兼容**：自动记录设备解码能力；遇到无法解码的视频时提示并可切换更低清晰度档位。

### 界面与主题

提供 7 套界面主题，默认为 **影院珊瑚**：

| 主题 | 风格 |
| --- | --- |
| 经典黑 | 中性深色，低干扰 |
| **影院珊瑚（默认）** | 深曜黑底 + 珊瑚渐变强调色 + 珊瑚光晕焦点环 |
| 极光紫 | 紫调霓虹氛围 |
| 纯净白 | 浅色清爽 |
| 暖米色 | 暖调护眼 |
| 森林绿 | 低饱和深绿 |
| 深海蓝 | 深蓝影院感 |

- 海报统一圆角裁剪，焦点卡片带光晕与轻量缩放（130ms 减速动画），列表焦点移动仅重绘焦点变化卡片，降低遥控器连续按键时的绘制与 GC 开销。
- 底部抽屉 / 弹窗打开即自动补齐初始焦点，第一次按方向键即可操作。
- 搜索页、详情页、播放器主控栏、本地片库均按同一套影院珊瑚视觉规范重做。

### 账户、手机控制台与同步

- **红果账号登录**：支持账号登录、扫码 / 手机验证码、登录态加密存储与退出登录。
- **云端同步**：登录后可同步账户收藏、观看历史与预约；未登录也可使用本机收藏与历史记录。
- **手机控制台**：将手机与电视连接到可互通的 Wi-Fi / 有线局域网后，可通过手机端控制台进行**搜索、遥控电视、管理账户片单**，并辅助输入与登录。

### 应用内更新

- **三级更新源**：NAS 局域网主源 → gh-proxy 国内加速 → GitHub Releases 原站；每个源独立短超时，失败原因清晰显示。
- **后台静默检查与下载**：下载、校验完成后在首页闲置时弹出「新版本已就绪」提示，同一版本只主动提示一次，不打断播放 / 详情 / 搜索 / 设置操作。
- **严格校验后安装**：校验 `SHA-256`、包名、版本号、`minSdk` 与签名；通过后拉起系统安装器覆盖安装，登录、历史、收藏与设置全部保留。
- **更新记录**：设置页「检查更新」行尾实时显示当前状态（检查中 / 下载中 / 校验中 / 已就绪 / 已是最新版本）。

## 下载与安装

### 系统要求

| 项目 | 要求 |
| --- | --- |
| 系统版本 | Android 6.0（API 23）及以上 |
| 设备形态 | Android TV、智能电视、电视盒子 |
| 应用包名 | `com.hongguotv.nativeapp` |
| 最新版本 | v1.4.5-custom（versionCode 81） |
| 安装包大小 | 约 3.9 MB（单个通用 APK） |

### 获取安装包

前往 [**Releases**](https://github.com/mmyy1793890844/hongguo-tv/releases/latest) 下载最新 APK：

- `hongguo-tv-v1.4.5-custom.apk`：定制版安装包
- `update.json`：应用内更新元数据

### 安装方式

**U 盘 / 电视文件管理器安装**

1. 将 APK 复制到 U 盘并接入电视或电视盒子。
2. 在电视文件管理器中打开 APK；首次安装需按系统提示允许「安装未知来源应用」。
3. 已安装旧版本时直接覆盖安装即可保留登录、历史、收藏与设置。

**ADB 安装（可选）**

```bash
adb install -r hongguo-tv-v1.4.5-custom.apk
```

### 首次使用建议

1. 首次打开应用后，在「设置 → 界面主题」确认使用默认的「影院珊瑚」主题。
2. 在「设置 → 登录与账户管理」登录红果账号，解锁收藏、历史、预约等云端同步能力。
3. 在「设置 → 播放」配置默认清晰度、默认倍速、自动连播与跨季连播。
4. 如需使用本地片库，请在 NAS 的 `duanju` 目录中放入剧集文件。

## 应用内更新

应用会定期读取 GitHub Releases 的 `update.json`，比较 `versionCode` 后决定是否下载更新：

- 更新入口：`https://github.com/mmyy1793890844/hongguo-tv/releases/latest/download/update.json`
- 更新包与 `update.json` 必须位于同一个 Release 下，且 `update.json` 为 **UTF-8（无 BOM）**。
- 当前 v1.4.5-custom 的 `update.json` 示例：

```json
{
  "schema": 1,
  "packageName": "com.hongguotv.nativeapp",
  "versionCode": 81,
  "versionName": "1.4.5-custom",
  "minSdk": 23,
  "tag": "v1.4.5-custom",
  "notes": "更新说明文字",
  "apk": {
    "name": "hongguo-tv-v1.4.5-custom.apk",
    "size": 4099097,
    "sha256": "1a93bed3b44dff5add3c85f9dae3acb22687c18d6aa202b5978630ed814ab480"
  }
}
```

| 字段 | 说明 |
| --- | --- |
| `schema` | 更新协议版本，当前固定为 `1` |
| `packageName` | 必须为 `com.hongguotv.nativeapp` |
| `versionCode` / `versionName` | 新版本版本号；`versionCode` 必须大于当前安装版本 |
| `minSdk` | 新版本最低 Android API；高于当前系统时停止更新并提示 |
| `tag` | GitHub Release 的 tag（通常为 `v<versionName>`） |
| `notes` | 更新日志，展示在更新对话框 |
| `apk.name` | Release 中的 APK 资产文件名 |
| `apk.size` | APK 字节数 |
| `apk.sha256` | APK 的 SHA-256（64 位小写十六进制） |

> 更新说明：请保持安装包签名一致，否则应用内更新会因签名校验失败而拒绝覆盖安装。

## 版本亮点

### v1.4.5-custom（versionCode 81）

- 统一卡通红果图标定稿：图标内红果主体放大（720→800px / 1024 画布），徽章更饱满、桌面小尺寸识别度更高。
- 桌面应用图标 = 软件内左侧栏 `brand_mark` 同款「卡通红果 + 白色播放键」，深墨黑影院圆底 + 珊瑚橙光环；TV 横版 Banner 同步。
- 包名、签名、功能、登录、历史、收藏与设置全部保留。

### v1.4.4-custom（versionCode 80）

- 按用户要求把桌面图标从写实红果徽章换成与软件内一致的卡通红果播放键，内外视觉统一；Banner 同步换新。

### v1.4.3-custom（versionCode 79）

- 应用图标重做为「红果影院徽章」：暗底 + 3D 写实红果 + 发光白色播放键 + 胶片 + 珊瑚橙光环。
- 补齐软件内左侧栏 `brand_mark.png`（旧像素苹果电视 → 透明底红果播放键）；新增 `BrandResourcesTest` 守护用例；深色影院 TV Banner。

### v1.4.2-custom（versionCode 78）

- 首次图标改版：珊瑚渐变圆底 + 白色线条小电视吉祥物 + 新 TV Banner（后续版本按用户反馈改为红果卡通红果风格）。

### v1.4.1-custom（versionCode 77）

- 修复底部抽屉 / 弹窗打开后第一次按方向键“失灵”的问题。
- 搜索结果多季卡片「第 X 季 · 多季连播」与「全 N 集」分为两行显示，集数不再被截断。
- 「本地片库」整页升级为影院珊瑚卡片界面：返回胶囊、卡片剧集行、圆角分集格与珊瑚焦点环，返回键逐层返回。
- 包名与签名不变，登录、历史、收藏与设置全部保留。

### v1.4.0-custom（versionCode 76）

- 新增默认主题「影院珊瑚」与「极光紫」主题，全面升级详情页、搜索页与播放器视觉。
- 详情页新增「更多操作」底部抽屉；选集分组原位局部切换。
- 播放器主控栏升级为 5 个「图标 + 文字」等宽按钮；原多层设置合并为单层「播放工具箱」。
- 海报圆角裁剪、焦点缩放动画与列表局部重绘，降低遥控器连续操作成本。

### v1.3.2-custom / v1.3.1-custom（versionCode 75 / 74）

- 修复中文搜索多季标题全部显示同一基础剧名的问题，优先取官方完整季名。
- 搜索接口被 HTTP 444 / 403 拦截时自动切换 App 搜索接口并缓存路由；修复搜索分页游标与空结果提示。
- 详情页被拦截时自动改用 App 完整分集目录加载。

### v1.3.0-custom（versionCode 73）

- 软件内更新升级：首页闲置时弹窗提示「新版本已就绪」，新增下载进度条，支持直接「立即更新」，不打断当前操作。

### v1.1.0–v1.2.0（versionCode 71–72）

- 播放缓冲参数调优（更短起播、更小内存占用）；同清晰度同编码下按码率选高码率档。
- 单集 `video_model/v1` 播放协议回移；信息流预览后台预取不再消耗注册配额。
- 源码结构整理、TV 控件工厂抽取、440+ 条单元测试回归通过。

完整版本记录见 [CHANGELOG.md](CHANGELOG.md)。

## 技术栈与工程

| 名称 | 说明 |
| --- | --- |
| 开发语言 | Kotlin |
| UI 体系 | Android 原生 View（TV 为大屏遥控器焦点设计，非 Compose / 非 WebView） |
| 播放器 | AndroidX Media3 / ExoPlayer |
| 网络 | OkHttp / Okio |
| 加密与协议 | Bouncy Castle（SM3）、原生签名实现（Argus / Ladon / Gorgon / Simon） |
| 二维码 | ZXing Core |
| 构建 | Gradle（Android Gradle Plugin、Kotlin Android） |
| 测试 | JUnit 4；JVM 单元测试覆盖 app 与 core 模块（app 342 条、core 427 条） |

工程核心模块：

- `app/`：TV 主界面、首页、找剧、排行榜、搜索、详情、播放器、本地片库、手机控制台与设置页。
- `core/`：内容接口、播放协议、账号与云同步、更新检查（`AppUpdateRepository` / `AppUpdateSource`）、缓存与数据模型。
- 原生代码不包含 JavaScript 运行时；所有界面与播放均在本机原生层完成，适合低内存电视盒子运行。

## 开源许可与致谢

- 本项目遵循 **GNU General Public License v3.0 only（GPL-3.0-only）**，详见 [LICENSE](LICENSE)。
- 第三方代码、协议移植来源与声明详见 [NOTICE.md](NOTICE.md)。
- 本仓库为定制版的发布文档与自动更新分发页，源码基于上游 [N3urda/hongguoTV](https://github.com/N3urda/hongguoTV) 定制；上游源码与构建说明见上游仓库。
- 功能同步参考：[tsukiyo-zero/hongguoTV](https://github.com/tsukiyo-zero/hongguoTV)
- 感谢所有向上游提交代码、协议修复与测试数据的开源贡献者。

## 免责声明

本项目为非官方第三方客户端，与红果短剧及其关联公司不存在任何隶属、合作或授权关系。应用名称、界面素材、影视内容与相关商标版权归其权利人所有。

本项目仅用于个人学习、研究与技术交流，不提供、不存储、不托管任何影视内容，所有播放内容均来自网络公开接口。使用者应遵守所在地法律法规及平台服务条款；因使用本软件产生的一切后果由使用者自行承担。

---

<div align="center">
  <sub>Red Fruit Short Drama TV · Custom Edition · Built with Kotlin & Media3</sub>
</div>