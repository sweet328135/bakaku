# bakaku

bakaku（合并增强版）是一款面向 ZUI / 联想平板 MDM 环境的安卓工具：把「应用盒子 2.0」的**应用列表 / 打开 / 冻结 / 小窗 / 默认应用 / 卸载放行**，和「MDM Keep 4.0」的**后台定时反制**合并成一个 App。3.1 起加入三大金刚键独立开关、暂停反制、蓝牙控制台与界面动效；3.2 把「功能」页做成**左功能、右滑块**的一列独立开关并支持反制间隔；3.3 加入**隐藏设置页入口开关**和**内置中文目录**。

> 这是个人自用项目，不是 ZUI 官方应用。APK 使用自签证书签名，安装前请核对下方 SHA-256。

## 下载

| 项目 | 值 |
|---|---|
| 最新版本 | **3.3-bakaku**（versionCode 14，minSdk 23，targetSdk 29） |
| APK | [`bakaku-3.3.apk`](./bakaku-3.3.apk)（1,209,843 字节，约 1.15 MB） |
| Release | <https://github.com/sweet328135/bakaku/releases/tag/v3.3> |
| SHA-256 | `ac7eea9dd3ae199f67a4f1720e23cf30bbc5317e5e878e58a0c0b312449b121d` |
| 更新清单 | <https://raw.githubusercontent.com/sweet328135/bakaku/main/latest.json> |

校验下载文件（Windows PowerShell）：

```powershell
Get-FileHash .\bakaku-3.3.apk -Algorithm SHA256
# 结果应为 AC7EEA9DD3AE199F67A4F1720E23CF30BBC5317E5E878E58A0C0B312449B121D
```

Release 资产还包含 [`latest.json`](./latest.json) 与 [`SHA256SUMS.txt`](./SHA256SUMS.txt)。国内直连 GitHub 较慢或失败时，可尝试公共代理（第三方公益服务，随时可能限速或失联，**务必校验 SHA-256**）：

- `https://gh-proxy.com/https://github.com/sweet328135/bakaku/releases/download/v3.3/bakaku-3.3.apk`
- `https://ghfast.top/https://github.com/sweet328135/bakaku/releases/download/v3.3/bakaku-3.3.apk`

当前 bakaku App 内**尚未内置“检查更新”**；本仓库提供的是更新清单、下载分发与校验信息，客户端更新检查留待后续版本。

## 3.3 更新内容

- **隐藏设置页入口开关**：「功能」页新增「隐藏设置」分区，一列左功能、右滑块；向右滑开约 140ms 后进入隐藏设置页，返回后自动复位。它是瞬时入口，不写偏好设置，不参与反制重放，暂停反制时也能用；切走标签或快速滑回可取消进入。
- **内置汉化**：APK 内置 116 个可从系统设置直接打开的隐藏页面中文目录（中文标题、一句用途说明、分类、图标），覆盖网络与连接、显示与声音、应用与通知、安全与隐私、电池与存储、系统与设备、语言与无障碍、其他系统页面。完全离线，不请求网络。
- **隐藏设置页**：独立 Activity（`exported=false`，不暴露给外部应用）；支持按中文标题、说明、关键词或原始类名搜索（空格分隔多关键词 AND），空态与清空搜索、旋转保留搜索词；只展示本机 `com.android.settings` 中已导出且启用的页面；未收录但有中文系统标题的厂商页面归入「其他系统页面」，没有可用中文标题的不显示英文类名；打不开的页面给出中文原因，不闪退。
- 版本号更新为 `versionCode 14` / `versionName 3.3-bakaku`，未新增权限。
- 3.2 的 15 个独立开关（自动修复网络、分享链接自动打开、分屏小窗、12 项增强）和反制间隔（1/3/5/10/30 秒、1/5 分钟、自定义 0.5 秒–24 小时）全部保留。

> 说明：内置汉化的是隐藏设置**目录页面的名称、分类与说明**；点进去后的系统 Settings 界面由系统自身绘制，本应用不替换或注入系统界面。

## 已包含的主要能力

- **应用管理**：列表、搜索、打开、冻结/解冻、小窗、默认应用、分享链接自动打开（独立开关）、单独放行卸载（按原版 appbox 的 90/91/89 事务流程，约 180 秒后自动收回）。
- **反制与增强**：暂停/恢复反制、定时重放卸载/安装/ADB/网络策略、网络白名单；3.2 起拆成 15 个独立滑块，失败会提示并回滚，不假装成功。
- **三大金刚键**：返回 / 主页 / 多任务各自独立开关（csdk 171 / 172 / 176）。
- **蓝牙控制台**：开关、扫描、配对（csdk 121/122 + 原生降级），管理 MDM 蓝牙放行与蓝牙网络共享（具体能力以设备 ROM 的 csdk 为准）。
- **界面**：3.1 的重力点阵、极光、雷达扫光等动效与主题切换；3.2 的「功能」页独立滑块列表。

## 安装与升级

1. 要求 Android 6.0+（API 23）。目标环境为带 ZUI MDM（`com.zui.mia` / `csdk`）的联想平板；普通 Android 上仅部分功能可用，详见[更新说明](docs/更新说明.md)。
2. 3.0 / 3.1 / 3.2 与本版使用同一自签证书，可直接覆盖安装并保留设置；若装的是最初的原版 appbox（签名不同），需先卸载旧版。
3. 首次使用按提示授予「悬浮窗」；扫描附近蓝牙设备时按提示授予「精确位置」。后台保活请在系统设置中允许自启动、关闭电池优化；MDM 能力依赖设备的 ZUI 服务。
4. 3.3 的隐藏设置目录只列出本机实际存在且可独立打开的页面；不同 ROM 的页面集合不同，部分页面可能需要额外参数或权限，点开会提示原因。本机没有连接真机，3.3 尚未做真机运行时回归。

## 验证记录（3.3）

- 构建成功：28 个 Java 源文件，`aapt2` → `javac`（Java 8 目标）→ `d8` → `apksigner` v1/v2/v3；`verified=true v1=true v2=true v3=true`。
- `aapt2 dump badging`：包名 `com.zui.appbox`，versionCode 14，versionName `3.3-bakaku`，minSdk 23，targetSdk 29，权限清单与 3.2 一致（未新增）。
- `aapt2 dump xmltree`：`queries` 已声明 `com.android.settings`；`HiddenSettingsActivity` 的 `exported=false`。
- 目录离线校验：对 227 个可解析的系统设置 Activity 应用过滤与映射，展示 116 个，116 个均有中文标题/说明/分类，未映射且无中文标题的页面为 0。
- 发布 APK 与本仓库 `bakaku-3.3.apk`、构建输出字节一致，SHA-256 如上。

## 已知边界与安全说明

- **系统依赖**：反制、冻结、小窗、默认应用、卸载白名单、金刚键、MDM 蓝牙放行及 12 项增强依赖 ZUI 私有 csdk 事务；不同 ROM 上可能不接受或语义不同。单个开关失败会明确提示并回滚，不影响其它功能。普通 Android 上至少可用应用列表、蓝牙基础开关/扫描/配对、主题、动效与隐藏设置目录。
- **蓝牙范围**：只做经典蓝牙发现与系统配对；不做 BLE、音频编码/路由、蓝牙白名单或改设备名。
- **隐藏设置**：不修改系统设置、不绕过系统权限；只读取系统设置导出的 Activity 并尝试 `startActivity`。不同厂商 ROM 的隐藏条目、标签与可用性不同；打不开时如实提示。
- **更新分发**：`latest.json` 的 `url` 指向 GitHub Release 直链，`mirrors` 指向公共代理；`gh-proxy.com`、`ghfast.top` 与本项目无关，可能随时不可用或被滥用，**任何下载都必须先校验 SHA-256**。下载后请只在本仓库或 Release 核对哈希，不要信任未知镜像的 `latest.json`。
- **源码说明**：本仓库仅用于发布成品与更新分发，**不包含源码、签名私钥或本地研究资料**。APK 内含对 ZUI 私有服务事务号、csdk 接口与部分原版 appbox 行为的兼容实现，仅供个人学习与自用；请在符合当地法律及设备管理政策的前提下使用，不提供任何明示或默示担保。
- **真机验证**：3.0 曾在 Android 15 模拟器验证安装启动；3.1 / 3.2 / 3.3 当前环境无 adb 设备，未做真机回归，尤其卸载放行、csdk 事务号、MDM 蓝牙与 3.3 隐藏设置入口需在目标平板上实测。

## 仓库结构

| 路径 | 说明 |
|---|---|
| [`bakaku-3.3.apk`](./bakaku-3.3.apk) | 最新安装包（与 Release 资产一致） |
| [`latest.json`](./latest.json) | 更新清单：versionCode、下载地址、镜像、SHA-256、大小 |
| [`SHA256SUMS.txt`](./SHA256SUMS.txt) | 校验和 |
| [`docs/更新说明.md`](docs/更新说明.md) | 3.1 / 3.2 / 3.3 完整改动、验证与已知边界 |
| [`docs/更新分发与免费代理方案.md`](docs/更新分发与免费代理方案.md) | 为什么选 GitHub Releases + 清单 + 公共代理兜底；免费平台额度与长期方案对比 |

## 更新清单怎么用

```json
{
  "versionCode": 14,
  "versionName": "3.3-bakaku",
  "url": "https://github.com/sweet328135/bakaku/releases/download/v3.3/bakaku-3.3.apk",
  "mirrors": ["https://gh-proxy.com/...", "https://ghfast.top/..."],
  "sha256": "ac7eea9dd3ae199f67a4f1720e23cf30bbc5317e5e878e58a0c0b312449b121d",
  "size": 1209843
}
```

清单主入口：`https://raw.githubusercontent.com/sweet328135/bakaku/main/latest.json`；备用：`https://gh-proxy.com/https://raw.githubusercontent.com/sweet328135/bakaku/main/latest.json`。客户端应比较 `versionCode`、校验 `size` 与 `sha256` 后再安装；同签名才能覆盖升级。

发布时匿名探测结果（2026-12-16，本机网络）：Raw 主清单、Release APK 直链、gh-proxy 清单与 APK 均正常（gh-proxy APK 返回 200、1,209,843 字节，与 SHA-256 一致）；`ghfast.top` 超时，保留为候选镜像但可能不可用；`cdn.jsdelivr.net` 连接被重置，已从推荐入口移除。公共代理可用性会变化，失败时请回退到 GitHub Raw / Release 直链。
