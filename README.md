# bakaku

bakaku 是一体化本地平板工具箱，面向 ZUI / 联想平板环境：把反制与系统增强、三大金刚键、蓝牙控制、应用管理、隐藏设置页、悬浮球、诊断日志和应用内更新放进一个 App。

> 个人自用项目，非官方应用。APK 使用自签证书签名，安装或升级前请核对下方 SHA-256。

## 下载

| 项目 | 值 |
|---|---|
| 最新版本 | **4.1.0 · Mochi Edition**（versionCode 16，minSdk 23，targetSdk 29） |
| APK | [`bakaku-4.1.0.apk`](./bakaku-4.1.0.apk)（11,280,596 字节，约 10.8 MB） |
| Release | <https://github.com/sweet328135/bakaku/releases/tag/v4.1> |
| SHA-256 | `1bf22be5e461e0ea23c0846b481fc5fedb6c578b3911e4d13f9f621f406b50b9` |
| 更新清单 | <https://raw.githubusercontent.com/sweet328135/bakaku/main/latest.json> |
| 更新说明 | [docs/更新说明.md](docs/更新说明.md) |

校验下载文件（Windows PowerShell）：

```powershell
Get-FileHash .\bakaku-4.1.0.apk -Algorithm SHA256
# 结果应为 1BF22BE5E461E0EA23C0846B481FC5FEDB6C578B3911E4D13F9F621F406B50B9
```

国内直连 GitHub 较慢或失败时，可尝试公共代理（第三方公益服务，随时可能限速或失联，**务必校验 SHA-256**）：

- `https://gh-proxy.org/https://github.com/sweet328135/bakaku/releases/download/v4.1/bakaku-4.1.0.apk`
- `https://gh-proxy.com/https://github.com/sweet328135/bakaku/releases/download/v4.1/bakaku-4.1.0.apk`
- `https://ghfast.top/https://github.com/sweet328135/bakaku/releases/download/v4.1/bakaku-4.1.0.apk`

> **升级提示**：4.0.0 可直接在应用内检查并升级到 4.1.0。若旧版在部分网络下出现「Unable to resolve host "gh-proxy.com"」，可从本页或 Release 手动下载 4.1.0 覆盖安装，数据与偏好设置会保留。3.x 没有内置更新中心，仍需先手动安装一次 4.x。所有版本使用同一签名证书，无需卸载。

## 4.1.0 更新内容

### 检查更新失败修复

- 针对系统 DNS 无法解析更新域名（截图中的 `Unable to resolve host "gh-proxy.com": No address associated with hostname`）加入 **DoH 加密域名解析回退**：系统 DNS 失败时，使用内置的阿里云 DNS（AliDNS）与腾讯 DNSPod HTTPS 解析服务查询 IPv4 地址，多个解析服务依次尝试；系统 DNS 正常时仍优先使用系统解析。
- DoH 服务使用固定引导 IP、真实 TLS SNI 与证书校验，不使用明文 DNS；解析出的地址用于连接时仍保留原 URL 的域名校验、Host 头与 HTTPS 证书校验，不会关闭证书验证。
- 新增 `gh-proxy.org` 清单源与下载代理，与 `gh-proxy.com`、`ghfast.top`、GitHub 直连和 GitHub Raw 组成更多回退线路。
- 更新页显示各清单源失败原因汇总，便于确认是 DNS、TLS、超时还是返回内容异常。

### 悬浮球回归

- **总开关**：设置页新增悬浮球开关；开启时如未授予「显示在其他应用上层」权限会给出提示并可直接前往授权。授权后启动前台悬浮窗服务，关闭后立即停止并移除悬浮球。
- **侧边隐藏**：悬浮球可在贴边后自动收起，只保留边缘小把手；点按或从边缘滑出即可恢复，再次停靠后重新自动隐藏。拖动可沿屏幕边缘移动。
- **自定义透明度**：设置页滑块可调 20%–100%，松手即生效并持久化；收起时保持低干扰的半透明外观。
- **大小与外观**：小 / 标准 / 大三档尺寸；恢复默认图标。
- **自定义图片**：从系统图片选择器导入 JPG / PNG，保存在应用私有目录；自动按中心裁切为圆形并保持比例，可选择更换或恢复默认。图片解码失败或文件损坏时回退默认图标，不影响悬浮球启动。

## 4.0 起已有的常用能力

- **界面**：Mochi Compose 前端，控制台 / 功能开关 / 更新中心 / 蓝牙控制 / 设置五个底部标签；跟随系统、浅色、深色与五种强调色。
- **应用内更新**：定时检查、仅 Wi-Fi、自动下载与通知、多清单源与 ETag/304、下载测速优选与回退、`.part` 断点续传、大小与 SHA-256 校验、系统安装器确认。4.1 的修复是在此基础上增强 DNS 容错与线路冗余。
- **功能开关**：逐项独立控制，反制暂停/继续、0.5 秒到 24 小时间隔、三个导航键独立开关、12 项增强能力、自动修复网络、分屏小窗和自动接管分享链接。
- **蓝牙、应用管理与隐藏设置**：MDM 蓝牙放行、原生蓝牙开关、扫描与配对；应用筛选、冻结/解冻、小窗、临时放行后卸载；136 条离线中文隐藏设置目录。
- **诊断与隐私**：运行日志与崩溃记录仅保存在本机，可分别开关与清空；没有统计或广告 SDK。

## 安装与升级

1. 要求 Android 6.0+（minSdk 23）。主要系统增强依赖 ZUI 私有管控服务（`csdk`），在普通 Android 上仅部分功能可用。
2. 与 3.x / 4.0 使用同一证书（证书 SHA-256 `2323015e7998113a74fb7cee2d3577e7d19ad7962dd6d09b99800ef2dc954808`），可直接覆盖安装并保留偏好设置。若设备上是同包名但证书不同的版本，需要先卸载。
3. 悬浮球首次开启需授予「显示在其他应用上层」；通知权限用于更新提醒（Android 13+）；扫描附近蓝牙设备需授予精确位置。
4. 后台定时检查更新需允许自启动并将应用移出电池优化限制；部分 ZUI 系统还需允许后台弹窗或悬浮通知。
5. 隐藏设置目录只列出本机实际存在且可打开的页面，不同 ROM 的集合不同。

## 验证记录（4.1.0）

- **构建**：`assembleRelease` 成功（AGP 9.0.1、Kotlin 2.3.21、Compose BOM 2026.02.00、Mochi 0.5.0、Gradle 9.3.0、JDK 21）；产物 `app-release.apk` 11,280,596 字节。
- **签名**：`apksigner verify --verbose` 通过：v1 JAR=true、v2=true；证书 DN `CN=bakaku, OU=bakaku, O=bakaku, C=CN`，证书 SHA-256 `2323015e7998113a74fb7cee2d3577e7d19ad7962dd6d09b99800ef2dc954808`，与 4.0.0 / 3.3 一致，可覆盖升级。
- **包信息**：`aapt2 dump badging` → 包名 `com.zui.appbox`，versionCode 16，versionName 4.1.0，targetSdk 29，应用名 `bakaku`。清单含 `SYSTEM_ALERT_WINDOW` 权限与 `com.zui.appbox.Float` 服务（`exported=false`）。
- **更新引擎**：JVM 回归 **43 PASS / 43 FAIL 0**，覆盖版本比较、清单回退、ETag/304、HTTPS 限制、取消与耗时、测速选路、断点续传、探针瞬时失败重试/回退、卡死/过慢、截断/超长、SHA-256 不匹配、状态机与安装确认，以及新增的 DoH 解析与多线路回归。DoH 解析器亦在 JVM 上以真实 HTTPS 服务做过实跑。
- **发行产物**：本仓库 APK 与 Release 资产字节一致；`SHA256SUMS.txt` 含 APK 与 `latest.json`。清单指向 v4.1 Release 资产；公共代理由客户端内置线路自动组合，不在清单里重复套代理。
- **说明**：当前环境没有 adb 设备，也没有可用的模拟器系统镜像，因此 **4.1.0 尚未在目标平板做真机运行时回归**。构建、签名、清单、纯 JVM 更新逻辑已验证；悬浮球 UI、权限请求、自定义图片选择器及不同 ROM 的 DNS/TLS 环境仍需在设备上实测。

## 已知边界与安全说明

- **系统依赖**：反制循环、定时放行、应用冻结/小窗/默认应用、临时放行卸载、三大金刚键、MDM 蓝牙放行及增强能力依赖 ZUI 私有 `csdk` 事务；不同 ROM 版本可能不接受或语义不同。单个开关失败会提示并回滚。
- **更新网络**：DoH 回退可缓解系统 DNS 解析失败，但不能保证绕过所有网络封锁或故障；若 DoH、GitHub 与所有代理线路都不可达，仍需切换网络后重试或手动下载。公共代理与本项目无关。清单与 APK 仍须通过大小与 SHA-256 校验，签名由系统安装器核验。
- **悬浮球**：需要系统悬浮窗权限与前台服务通知；部分 ROM 的后台限制可能停止服务或阻止悬浮窗显示。透明度下限为 20%，避免完全透明后无法找到悬浮球；可在设置页直接关闭。自定义图片只在本机处理与保存，不上传。
- **蓝牙范围**：只做经典蓝牙发现与系统配对，不做 BLE、音频编码/路由、设备改名或白名单。
- **隐藏设置**：只读取并打开本机已导出的系统设置页面，不修改系统设置、不绕过权限。
- **隐私**：更新检查访问 GitHub、内置公共代理与 DNS 解析服务；诊断日志、崩溃记录、偏好设置与悬浮球图片只保存在本机。
- **发布仓库**：本仓库只发布成品、更新清单与文档，不包含源代码、签名私钥或本地研究资料。

## 仓库结构

| 路径 | 说明 |
|---|---|
| [`bakaku-4.1.0.apk`](./bakaku-4.1.0.apk) | 最新安装包（与 Release 资产字节一致） |
| [`latest.json`](./latest.json) | 更新清单：版本、下载地址、镜像、SHA-256、大小、更新日志 |
| [`SHA256SUMS.txt`](./SHA256SUMS.txt) | APK 与清单校验和 |
| [`docs/更新说明.md`](docs/更新说明.md) | 4.1 改动、4.0 能力回顾、验证与边界 |
| [`docs/更新分发与免费代理方案.md`](docs/更新分发与免费代理方案.md) | 更新链路、DoH、清单源、代理测速与回退设计 |

## 更新清单怎么用

```json
{
  "versionCode": 16,
  "versionName": "4.1.0",
  "url": "https://github.com/sweet328135/bakaku/releases/download/v4.1/bakaku-4.1.0.apk",
  "mirrors": [],
  "sha256": "1bf22be5e461e0ea23c0846b481fc5fedb6c578b3911e4d13f9f621f406b50b9",
  "size": 11280596,
  "releasePage": "https://github.com/sweet328135/bakaku/releases/tag/v4.1",
  "publishedAt": "…",
  "changelog": "…"
}
```

清单入口包括 `gh-proxy.org` Releases、`gh-proxy.com` Releases、GitHub Releases 直连、GitHub Raw 直连和 `gh-proxy.com` Raw；客户端只接受比当前 `versionCode` 更高的清单，并在下载后校验 `size` 与 `sha256`。新版本必须使用相同证书签名才能覆盖安装。
