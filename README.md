<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/xuni288/BiliRoaming/355c5ca26d5988d7d283182beb677eee4bb7dc91/assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/xuni288/BiliRoaming/355c5ca26d5988d7d283182beb677eee4bb7dc91/assets/banner-light.svg">
  <img alt="哔哩漫游 BiliRoaming · BiliClean 樱澈毛玻璃 UI" src="https://raw.githubusercontent.com/xuni288/BiliRoaming/355c5ca26d5988d7d283182beb677eee4bb7dc91/assets/banner-light.svg" width="100%">
</picture>

**专为新版哔哩哔哩打造的 BiliRoaming 移植增强版 · 免 Root LSPatch 内嵌安装**

[![Release](https://img.shields.io/badge/Release-v1.8.4-D6336C?style=for-the-badge&labelColor=1F2328&logo=github&logoColor=white)](https://github.com/xuni288/BiliRoaming/releases/latest)
[![Hosts](https://img.shields.io/badge/适配宿主-9.25.0_%2F_HD_2.5.1-3B4252?style=for-the-badge&logo=bilibili&logoColor=white)](https://github.com/xuni288/BiliRoaming/releases/latest)
[![Runtime](https://img.shields.io/badge/LSPatch-v1.2-0E7490?style=for-the-badge&labelColor=1F2328)](https://github.com/xuni288/BiliRoaming/releases/latest)
[![Verified](https://img.shields.io/badge/Android_15~17-16KB_对齐支持-1F883D?style=for-the-badge&logo=android&logoColor=white)](#安装与覆盖升级)

<br>

[![下载手机粉版](https://img.shields.io/badge/下载手机粉版_9.25.0-整包_APK-D6336C?style=for-the-badge&logo=android&logoColor=white)](https://github.com/xuni288/BiliRoaming/releases/download/v1.8.4/BiliBili_9.25.0_LSPatch1.2_BiliRoaming1.8.4.apk)
[![下载平板 HD](https://img.shields.io/badge/下载平板_HD_2.5.1-整包_APK-1F2328?style=for-the-badge&logo=android&logoColor=white)](https://github.com/xuni288/BiliRoaming/releases/download/v1.8.4/BiliBiliHD_2.5.1_LSPatch1.2_BiliRoaming1.8.4.apk)
[![独立模块](https://img.shields.io/badge/独立模块-APK_备用-525866?style=for-the-badge&logo=android&logoColor=white)](https://github.com/xuni288/BiliRoaming/releases/download/v1.8.4/BiliRoaming_1.8.4_module.apk)

[界面预览](#界面预览) · [核心亮点](#核心亮点) · [安装与覆盖升级](#安装与覆盖升级) · [快速上手](#快速上手) · [常见问题](#常见问题)

</div>

<br>

## 界面预览

以下为**（Android 17）** 实装实拍，界面自动跟随 B 站宿主深浅色模式：

<table>
  <tr>
    <td width="50%" valign="top" align="center">
      <img src="https://raw.githubusercontent.com/xuni288/BiliRoaming/b27b557cb42a2c87ce24b5cf63089f0a519887a9/assets/shot-overview.webp" alt="漫游首页概览：状态卡片与高频总控" width="420"><br>
      <sub><b>首页概览 · Home Overview</b></sub><br>
      <sub>状态 Hero 卡、已启用统计与 4 枚高频总控，一键直达常用工具</sub>
    </td>
    <td width="50%" valign="top" align="center">
      <img src="https://raw.githubusercontent.com/xuni288/BiliRoaming/b27b557cb42a2c87ce24b5cf63089f0a519887a9/assets/shot-category.webp" alt="双栏 Master-Detail 分类列表" width="420"><br>
      <sub><b>双栏导航 · Master-Detail</b></sub><br>
      <sub>左侧 11 个业务分类分组清晰，右侧开关与联动项层次明确</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top" align="center">
      <img src="https://raw.githubusercontent.com/xuni288/BiliRoaming/b27b557cb42a2c87ce24b5cf63089f0a519887a9/assets/shot-filter.webp" alt="毛玻璃首页过滤弹窗" width="420"><br>
      <sub><b>毛玻璃过滤弹窗 · 正则与胶囊池</b></sub><br>
      <sub>首页 / 动态 / 评论 / 搜索四大过滤统一升级，支持 <code>.*</code> 正则校验</sub>
    </td>
    <td width="50%" valign="top" align="center">
      <img src="https://raw.githubusercontent.com/xuni288/BiliRoaming/b27b557cb42a2c87ce24b5cf63089f0a519887a9/assets/shot-subtitle.webp" alt="自定义字幕实时预览画布" width="420"><br>
      <sub><b>自定义字幕 · 实时预览画布</b></sub><br>
      <sub>暗画面 / 亮画面 / 透明格三种画布实时预览字号、描边与偏移</sub>
    </td>
  </tr>
</table>

---

## 核心亮点

| | |
|---|---|
| **极速冷启动架构（1.8.4 新增）** | 引入 `AuxHookCache` 持久化缓存（消除每次冷启主线程重复解压扫描 31–39 个 DEX，稳态冷启 DEX 解压归零）、两阶段 `JsonHook` 字符串分发、Tier 0 / Tier 1 启动分级与深链同步屏障；手机粉版 9.25.0 稳态冷启提速 **64%**（约 `4.25 s → 1.52 s`），平板 HD 2.5.1 提速 **48%**（`Tier0` 仅 **13–17 ms**）。 |
| **BiliClean 樱澈毛玻璃 UI & 双启动提示** | 纯 Android Framework Views 原生绘制，零第三方库；Android 12+ 跨窗口实时毛玻璃，自动跟随宿主日 / 夜间模式。1.8.4 全新重设计启动提示：每次冷启顶部轻闪**极简灵动微徽章**（1.6s 轻隐、点击穿透、热切不重复），首次安装弹出**三要点樱澈毛玻璃欢迎卡**（支持一键直达设置）。 |
| **新版客户端深度适配 · 117 项纯净开关** | 全面对齐粉版 9.25.0 与 HD 2.5.1：双通道接管底栏与首页框架（经典 `CachedResourceResolver` + `khome`）、详情页同步/异步 gRPC 与 `ViewUnite` 相关推荐过滤、11 项直播间浮窗净化、HD 评论自由复制与大会员专区隐藏；1.8.4 在 **0 功能丢失**前提下深度精简 33% 源码文件与 32% 废弃布局资源。 |
| **内嵌版本更新检测** | 首页点击版本胶囊 `v1.8.4` 即可检查本仓库最新 Release（纯手动触发，绝不影响列表渲染）；标题栏 GitHub 图标直达本仓库。 |

> **1.8.4 更新说明**：完成**极速启动重构**（稳态冷启 0 次 DEX 扫描，符号缓存耗时缩减 **260×–290×**）、**代码深度精简**（源码文件 `87 → 58`，死布局与旧演示图全清，独立模块缩减 24 KB，117 项开关 0 丢失）、**双启动提示樱澈毛玻璃重设计**（极简微徽章 + 首装三要点欢迎卡），并顺手修复开启评论评分/大家都在搜净化时对 Java `MainListReply` 误查 Kotlin getter 的报错。已在 Android 15 手机（粉版 9.25.0）与两台 Android 17 平板（HD 2.5.1）全量实装验收通过（`fatals=0`、`E/BiliRoaming=0`）。

---

## 安装与覆盖升级

### 1. 下载对应安装包

| 安装包文件 | 适用客户端（arm64） | 体积 | 类型 |
|---|---|---:|---|
| [`BiliBili_9.25.0_LSPatch1.2_BiliRoaming1.8.4.apk`](https://github.com/xuni288/BiliRoaming/releases/download/v1.8.4/BiliBili_9.25.0_LSPatch1.2_BiliRoaming1.8.4.apk) | 手机粉版 `9.25.0`（`tv.danmaku.bili`） | 373.8 MB | 内嵌模块整包 |
| [`BiliBiliHD_2.5.1_LSPatch1.2_BiliRoaming1.8.4.apk`](https://github.com/xuni288/BiliRoaming/releases/download/v1.8.4/BiliBiliHD_2.5.1_LSPatch1.2_BiliRoaming1.8.4.apk) | 平板 `HD 2.5.1`（`tv.danmaku.bilibilihd`） | 298.2 MB | 内嵌模块整包 |
| [`BiliRoaming_1.8.4_module.apk`](https://github.com/xuni288/BiliRoaming/releases/download/v1.8.4/BiliRoaming_1.8.4_module.apk) | 任意官方原版客户端（需已有 LSPosed / Vector 框架） | 624 KB | 独立模块备用 |

<details>
<summary><b>查看 SHA-256 完整性校验值</b></summary>

```text
d7856960f3049e66dda267d38c1656a3bb2d8d08be2b8bb3399da31eac61c121  BiliBili_9.25.0_LSPatch1.2_BiliRoaming1.8.4.apk
6ff32d58115c9fc14fc86836d6c70da23c1021049a01687a079c6a3e7eb882df  BiliBiliHD_2.5.1_LSPatch1.2_BiliRoaming1.8.4.apk
0d5bbc948ed6b9adf54befd0e4921ea27e7ea960a773a23ff8fd4c655d85e56a  BiliRoaming_1.8.4_module.apk
```

</details>

### 2. 签名与升级规则

> [!TIP]
> **同签名可直接无损覆盖升级**：本系列安装包统一使用 `key0`（`CN=xiawanli`，证书 SHA-256 `c081890c…433be1d`）签名。如果你的设备当前安装的是该证书签名的旧 LSPatch 包（如本系列 1.7.x / 1.8.x / 初版 8.41 包），直接执行覆盖安装即可完整保留 B 站登录态、缓存与漫游配置：
> ```sh
> adb install -r "<下载的安装包路径>"
> ```

> [!IMPORTANT]
> **从官方原版客户端首次换包需先卸载**：哔哩哔哩官方原版使用官方证书签名，与 LSPatch 重签包证书不同，**不能直接覆盖**。若 `adb install -r` 返回 `INSTALL_FAILED_UPDATE_INCOMPATIBLE`，请勿强行卸载（会丢失本地登录态与未备份数据），请先核实当前安装包来源并备份配置（漫游设置内「导出」配置）。

> [!WARNING]
> **系统不支持直接降级**：Android 不允许将 `versionCode` 从高版本覆盖回低版本（例如升级到 `9250300` 后无法直接退回 `8.41.0` 的 `8410300`）。降级需卸载重装并会清除数据，请在升级前确认。

---

## 快速上手

1. **打开漫游设置（任选其一）**：
   - **界面入口（推荐）**：打开 B 站 → 底部「我的」→ 下滑点击菜单中的 **「哔哩漫游设置」**。
   - **ADB 显式拉起**：
     ```sh
     # 手机粉版
     adb shell am start -n tv.danmaku.bili/tv.danmaku.bili.MainActivityV2 --ez biliroaming_start_setting true
     # 平板 HD
     adb shell am start -n tv.danmaku.bilibilihd/tv.danmaku.bili.MainActivityV2 --ez biliroaming_start_setting true
     ```
2. **检查新版本**：进入漫游设置首页，点击顶部卡片中的版本胶囊 `v1.8.4` 即可手动检查；若发现新版本，再次点击版本胶囊即可跳转至本仓库最新 Release 下载页。
3. **首次冷启动说明**：升级后第一次启动会一次性重建 `hookinfo.pb` 与 `aux_hook_cache.txt` 符号缓存（约 1.9–3.6 秒），之后自动持久化；从第二次冷启起 DEX 解压次数为 **0**，符号读取仅需 **3–14 毫秒**。

---

## 常见问题

<details>
<summary><b>为什么开启了番剧解锁，港澳台 / 限区番剧仍提示无法观看？</b></summary>

原版哔哩漫游不内置公共解析服务器。限区番剧触发后模块会尝试向你配置的解析节点请求境外流地址；若未配置，日志会出现 `发现区域限制视频，尝试解锁……` 并保留原生提示。

- 请前往「番剧与区域解锁」分类填写 **自建或可信的解析服务器**（`hk_server` / `tw_server` 等）。
- **账号安全提醒**：解锁请求会把你的账号 `accessKey` 发送给解析服务器。请只使用自己掌控或可信赖的节点；不要随意使用来路不明的免费公共节点，以防账号凭证泄露。

</details>

<details>
<summary><b>为什么打包参数固定用 LSPatch v1.2 和 -l 2（不用 -l 3）？</b></summary>

- **LSPatch v1.2 (build 487)** 内置 Vector 核心（API 102），`liblspatch.so` 已支持 **16 KB ELF 段对齐**，并通过本仓库脚本做 16KB zipalign，可兼容 Android 15 / 16 / 17（Android 15 手机与两台 Android 17 联想平板实测通过）。
- **`sigBypassLevel = 2`（`-l 2`）**：在 Android 17 上稳定绕过签名验证；不使用 `-l 3` 是因为 svc 层原生 hook 在 Android 17 上有启动 ANR / 原生崩溃风险（已在其它项目的 Android 17 实机中验证）。

</details>

<details>
<summary><b>目前已知的功能边界有哪些？</b></summary>

- **平台差异化开关自动灰置**：粉版 9.25.0 已移除旧主题色类与旧空间类（`自定义主题色` / `净化用户空间` 自动灰置）；HD 2.5.1 不含粉版新版 `kntr` 音频焦点服务（`暂停/播完释放音频焦点` 自动灰置），避免留下无效空开关。
- **旧版配置残留项**：从旧版 8.41 升级时，「自定义底栏」与「自定义我的页面」可能会列出历史残留 ID（标注为 `旧版项目` / `未知`），在对应弹窗里将其开关拨为开启并保存即可清掉。

</details>

<details>
<summary><b>如何反馈 Bug 或获取支持？</b></summary>

欢迎前往本仓库的 **[Issues](https://github.com/xuni288/BiliRoaming/issues)** 提交问题。反馈时请附上：设备型号与 Android 版本、宿主版本（粉版 9.25.0 或 HD 2.5.1）、模块版本号、问题现象以及 `adb logcat` 中过滤 `BiliRoaming` 的相关日志。

</details>

---

<div align="center">
  <sub>本仓库<strong>仅发布编译好的安装包</strong>，不公开源代码。哔哩哔哩客户端版权归其权利方所有。</sub><br>
  <sub>原版哔哩漫游致敬作者 yujincheng08 及社区贡献者 · 基于 BiliRoaming 1.7.0 移植增强 · 仅供学习交流使用</sub>
</div>
