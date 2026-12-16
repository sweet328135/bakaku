# bakaku

bakaku 是一体化本地平板工具箱，面向 ZUI / 联想平板环境：把反制与系统增强、三大金刚键、蓝牙控制、应用管理、隐藏设置页和诊断日志放进一个 App，并在 4.0 加入**应用内自动更新**。

> 个人自用项目，非官方应用。APK 使用自签证书签名，安装或升级前请核对下方 SHA-256。

## 下载

| 项目 | 值 |
|---|---|
| 最新版本 | **4.0.0 · Mochi Edition**（versionCode 15，minSdk 23，targetSdk 29） |
| APK | [`bakaku-4.0.0.apk`](./bakaku-4.0.0.apk)（11,247,781 字节，约 10.7 MB） |
| Release | <https://github.com/sweet328135/bakaku/releases/tag/v4.0> |
| SHA-256 | `6a29678a54a4056e9e0c7699d1b71d7cce1802824eabf437e8f517bd11678b24` |
| 更新清单 | <https://raw.githubusercontent.com/sweet328135/bakaku/main/latest.json> |
| 更新说明 | [docs/更新说明.md](docs/更新说明.md) |

校验下载文件（Windows PowerShell）：

```powershell
Get-FileHash .\bakaku-4.0.0.apk -Algorithm SHA256
# 结果应为 6A29678A54A4056E9E0C7699D1B71D7CCE1802824EABF437E8F517BD11678B24
```

国内直连 GitHub 较慢或失败时，可尝试公共代理（第三方公益服务，随时可能限速或失联，**务必校验 SHA-256**）：

- `https://gh-proxy.com/https://github.com/sweet328135/bakaku/releases/download/v4.0/bakaku-4.0.0.apk`
- `https://ghfast.top/https://github.com/sweet328135/bakaku/releases/download/v4.0/bakaku-4.0.0.apk`

> **升级提示**：3.x 没有内置更新中心，需要先手动安装一次 4.0.0；此后检查更新、下载、校验、安装都可在「更新中心」完成。4.0 与 3.x 签名相同，可直接覆盖安装并保留原偏好设置。

## 4.0 更新内容

- **全新 Mochi Compose 前端**：五个底部标签——控制台、功能开关、更新中心、蓝牙控制、设置；应用管理、隐藏设置页和诊断日志通过独立子页进入。支持跟随系统 / 浅色 / 深色与极光、星蓝、暮紫、熔岩、绯红五种强调色。
- **应用内自动更新**：
  - 默认每 6 小时自动检查（可选 1 / 6 / 12 / 24 小时），首启与重启后自动恢复计划；默认仅 Wi-Fi 下自动检查，不消耗蜂窝流量。
  - 默认从 gh-proxy 的 Releases 入口、GitHub Releases、GitHub Raw、gh-proxy 的 Raw 入口四个清单源读取 `latest.json`，支持 ETag / 304 复用；单个来源失败会依次回退，其中 Releases 入口优先可避免公共代理缓存的 Raw 清单滞后。
  - 发现新版本后可一键测速：对已启用的直连与代理线路分别读取 APK 前 256 KiB，依据吞吐、延迟与稳定性综合评分；下载时自动按得分尝试，失败线路自动回退。若全部路线探针失败会先整体重试一轮；仍无结果时，仅对超时、样本截断、过慢等瞬时失败线路做 best-effort 完整下载，404/500 或内容类型/大小硬性不符仍直接拒绝。支持 `.part` 断点续传、卡死/过慢线路中止与服务端忽略 Range 时安全重下。
  - 安装包必须同时通过文件大小与 SHA-256 校验；下载完成后由系统安装器弹出确认，不静默覆盖。默认全程 HTTPS，HTTP 线路必须由用户显式开启。
  - 更新页可独立开关内置更新源与下载代理、增删自定义 HTTPS 清单与代理模板，自定义清单优先尝试；可开启「自动下载」，下载完成后发通知，点按通知直接进入系统安装确认。
  - 需要 Android 13+ 的通知权限用于更新通知（不授予也能手动检查和安装）；首次安装更新需允许「安装未知应用」。
- **功能页重做**：左侧功能名、右侧滑块，逐项独立调节并即时下发。支持反制暂停 / 继续、0.5 秒到 24 小时执行间隔；返回键 / 主页键 / 多任务键三个独立开关；12 项增强能力、自动修复网络、允许分屏与小窗、自动接管分享链接。
- **蓝牙控制台**：MDM 蓝牙放行、原生蓝牙开关、附近设备扫描、本机可发现、经典蓝牙配对、已配对/附近设备列表与系统蓝牙管理入口。
- **应用管理**：按用户/系统/已冻结筛选与搜索，打开、冻结/解冻、小窗、应用信息、复制信息，以及临时放行后卸载。
- **隐藏设置页**：内置 136 条中文目录（标题、说明、分类），离线搜索、分类筛选并直接打开；只列出本机实际存在且可导出的设置页面。
- **诊断、主题与动效**：可选记录运行日志和崩溃记录，仅保存在本机；支持清空日志、恢复默认外观。极光背景、能量球、分段进度、扫光与错峰入场等动效贯穿界面。
- **更干净的内容**：界面与发布文档移除来源性说明和旧版页面，统一为 bakaku 4.0 文案。

## 安装与升级

1. 要求 Android 6.0+（minSdk 23）。主要能力依赖 ZUI 私有管控服务（`csdk`），在普通 Android 上仅部分功能可用，详见[更新说明](docs/更新说明.md)。
2. 与 3.x 使用同一证书（证书 SHA-256 `2323015e7998113a74fb7cee2d3577e7d19ad7962dd6d09b99800ef2dc954808`），可覆盖安装并保留偏好设置。若设备上存在同包名但签名不同的旧版本，需要先卸载它。
3. 首次使用按界面提示授予悬浮窗、通知（Android 13+）；扫描附近蓝牙设备时授予精确位置；在「应用管理」里对目标应用执行「放行并卸载」。
4. 想要后台定时检查更新，请在系统设置中允许自启动，并将本应用移出电池优化限制。部分 ZUI 系统还需允许后台弹窗 / 悬浮通知，才能可靠显示更新通知。
5. 隐藏设置目录只列出本机实际存在且可独立打开的页面；不同 ROM 的页面集合不同，打不开时会给出原因。

## 验证记录（4.0.0）

- **构建**：`assembleRelease` 成功（AGP 9.0.1、Kotlin 2.3.21、Compose BOM 2026.02.00、Mochi 0.5.0、Gradle 9.3.0、JDK 21）；产物 `app-release.apk` 11,247,781 字节，与仓库 APK 字节一致。
- **签名**：`apksigner verify --verbose` 通过：v1 JAR=true、v2=true；证书 DN `CN=bakaku, OU=bakaku, O=bakaku, C=CN`，证书 SHA-256 `2323015e7998113a74fb7cee2d3577e7d19ad7962dd6d09b99800ef2dc954808`，与 3.3 一致，可覆盖升级。
- **包信息**：`aapt2 dump badging` → 包名 `com.zui.appbox`，versionCode 15，versionName 4.0.0，targetSdk 29，应用名 `bakaku`，入口 `com.zui.appbox.Main`。
- **更新引擎**：与独立测试的 `UpdateEngine.kt` 字节一致；JVM 回归 **42 PASS / 42 FAIL 0**，覆盖版本比较、评分、清单回退、ETag/304、HTTPS 限制、取消与耗时、测速选路、断点续传、回退、探针瞬时失败重试与 best-effort 回退、卡死/过慢、截断/超长、SHA-256 不匹配、状态机与安装确认。
- **真实网络实测（2026-12-16）**：独立更新引擎从远端 `latest.json` 检查到 4.0.0，构造直连、gh-proxy、ghfast 三条下载线路并测速，最终经 gh-proxy 完整下载 11,247,781 字节、SHA-256 校验通过（约 55.8 秒）。实测中 gh-proxy 的 256 KiB Range 探针多次被截断（1–8 KiB），而完整 GET 正常，验证了「重试 + 瞬时探针失败线路 best-effort 回退」路径。
- **发布产物**：`SHA256SUMS.txt` 含 APK 与 `latest.json`；`latest.json` 指向 v4.0 Release 资产；直连与 gh-proxy / ghfast 两个公共代理由客户端内置线路自动组合，不在清单里重复套代理。
- **说明**：当前环境无 adb 设备，也未安装模拟器系统镜像，因此 **4.0 尚未做真机运行时回归**；Compose 页面编译、打包、签名与清单合入均已验证，但悬浮窗、系统安装器、蓝牙配对、通知与 ZUI 管控接口仍需在目标平板上实测。

## 已知边界与安全说明

- **系统依赖**：反制循环、定时放行、应用冻结/小窗/默认应用、临时放行卸载、三大金刚键、MDM 蓝牙放行及 12 项增强依赖 ZUI 私有 `csdk` 事务；不同 ROM 版本可能不接受或语义不同。单个开关失败会提示并回滚，不影响其它功能。普通 Android 上至少可用应用列表、基础蓝牙开关/扫描/配对、主题、动效、隐藏设置目录与更新中心。
- **暂停语义**：开启暂停后，定时循环、轮询和设置观察者停止；手动拨动单个功能开关仍会立即生效，这是为了让逐项调整随时可用而保留的行为。
- **蓝牙范围**：只做经典蓝牙发现与系统配对，不做 BLE、音频编码/路由、设备改名或蓝牙白名单；配对确认和连接由系统完成。
- **隐藏设置**：只读取本机系统设置导出且启用的 Activity 并尝试 `startActivity`，不修改系统设置、不绕过权限；未收录但带中文标题的页面会进入「其他系统页面」，无可用中文标题的页面不显示英文类名。
- **更新来源与校验**：APK 只从 `latest.json` 里列出的 URL 与代理下载，大小和 SHA-256 均通过才交给安装器。`gh-proxy.com`、`ghfast.top` 等公共代理与本项目无关，可能随时不可用；请以本仓库或 Release 的 `latest.json` 与 SHA-256 为准，不要信任未知镜像下发的清单。
- **隐私**：更新检查会访问 GitHub 与内置公共代理，以及用户自行添加的 HTTPS 清单源/代理；诊断日志、崩溃记录、偏好设置只保存在本机，不上传。应用没有统计或广告 SDK。
- **发布仓库**：本仓库只发布成品、更新清单与文档，不包含源代码、签名私钥或本地研究资料。

## 仓库结构

| 路径 | 说明 |
|---|---|
| [`bakaku-4.0.0.apk`](./bakaku-4.0.0.apk) | 最新安装包（与 Release 资产字节一致） |
| [`latest.json`](./latest.json) | 更新清单：版本、下载地址、镜像、SHA-256、大小、更新日志 |
| [`SHA256SUMS.txt`](./SHA256SUMS.txt) | APK 与清单校验和 |
| [`docs/更新说明.md`](docs/更新说明.md) | 4.0 完整改动、升级提示、验证与边界 |
| [`docs/更新分发与免费代理方案.md`](docs/更新分发与免费代理方案.md) | 更新链路、清单源、代理测速与回退设计 |

## 更新清单怎么用

```json
{
  "versionCode": 15,
  "versionName": "4.0.0",
  "url": "https://github.com/sweet328135/bakaku/releases/download/v4.0/bakaku-4.0.0.apk",
  "mirrors": [],
  "sha256": "6a29678a54a4056e9e0c7699d1b71d7cce1802824eabf437e8f517bd11678b24",
  "size": 11247781,
  "releasePage": "https://github.com/sweet328135/bakaku/releases/tag/v4.0",
  "publishedAt": "2026-12-16T03:15:00Z",
  "changelog": "…"
}
```

清单主入口：`https://gh-proxy.com/https://github.com/sweet328135/bakaku/releases/latest/download/latest.json`；备用入口：`https://github.com/sweet328135/bakaku/releases/latest/download/latest.json`、`https://raw.githubusercontent.com/sweet328135/bakaku/main/latest.json`、`https://gh-proxy.com/https://raw.githubusercontent.com/sweet328135/bakaku/main/latest.json`。客户端只接受比当前 `versionCode` 更高的清单，并在下载后校验 `size` 与 `sha256`；新版本必须使用相同证书签名才能覆盖安装。
