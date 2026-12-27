<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/xuni288/BiliRoaming/355c5ca26d5988d7d283182beb677eee4bb7dc91/assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/xuni288/BiliRoaming/355c5ca26d5988d7d283182beb677eee4bb7dc91/assets/banner-light.svg">
  <img alt="哔哩漫游 BiliRoaming · BiliClean 樱澈毛玻璃 UI" src="https://raw.githubusercontent.com/xuni288/BiliRoaming/355c5ca26d5988d7d283182beb677eee4bb7dc91/assets/banner-light.svg" width="100%">
</picture>

**专为新版哔哩哔哩打造的 BiliRoaming 移植增强版 · 免 Root LSPatch 内嵌安装**

[![Release](https://img.shields.io/badge/Release-v1.8.2-D6336C?style=for-the-badge&labelColor=1F2328&logo=github&logoColor=white)](https://github.com/xuni288/BiliRoaming/releases/latest)
[![Hosts](https://img.shields.io/badge/适配宿主-9.25.0_%2F_HD_2.5.1-3B4252?style=for-the-badge&logo=bilibili&logoColor=white)](https://github.com/xuni288/BiliRoaming/releases/latest)
[![Runtime](https://img.shields.io/badge/LSPatch-v1.2-0E7490?style=for-the-badge&labelColor=1F2328)](https://github.com/xuni288/BiliRoaming/releases/latest)
[![Verified](https://img.shields.io/badge/Android_17-实机验证通过-1F883D?style=for-the-badge&logo=android&logoColor=white)](#安装与覆盖升级)

<br>

[![下载手机粉版](https://img.shields.io/badge/下载手机粉版_9.25.0-整包_APK-D6336C?style=for-the-badge&logo=android&logoColor=white)](https://github.com/xuni288/BiliRoaming/releases/download/v1.8.2/BiliBili_9.25.0_LSPatch1.2_BiliRoaming1.8.2.apk)
[![下载平板 HD](https://img.shields.io/badge/下载平板_HD_2.5.1-整包_APK-1F2328?style=for-the-badge&logo=android&logoColor=white)](https://github.com/xuni288/BiliRoaming/releases/download/v1.8.2/BiliBiliHD_2.5.1_LSPatch1.2_BiliRoaming1.8.2.apk)
[![独立模块](https://img.shields.io/badge/独立模块-APK_备用-525866?style=for-the-badge&logo=android&logoColor=white)](https://github.com/xuni288/BiliRoaming/releases/download/v1.8.2/BiliRoaming_1.8.2_module.apk)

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
| **BiliClean 樱澈毛玻璃 UI** | 纯 Android Framework Views 原生绘制，零第三方库；Android 12+ 跨窗口实时毛玻璃，自动跟随宿主日 / 夜间模式；平板双栏布局，手机底部毛玻璃 Sheet。 |
| **新版客户端深度适配** | 基于官方原版 1.7.0 精确移植并修复失效锚点：补齐多路番剧取流与 `execute*` 阻塞接口、恢复账号 `accessKey` 反查与毫秒级缓存命中、接入新推荐解析过滤与新画质 / 倍速 / 禁试看锚点。 |
| **纯净、无隐藏门控** | 彻底移除「隐藏功能」总开关，原隐藏分类直接可见可开关；清理已失效的死开关与过时入口；移除作者捐赠、QQ / TG 频道等冗余区块。 |
| **内嵌版本更新检测** | 首页点击版本胶囊 `v1.8.0` 即可检查本仓库最新 Release（纯手动触发，绝不影响列表渲染）；标题栏 GitHub 图标直达本仓库。 |

> **1.8.2 更新说明**：修复了 1.8.0 在粉版 9.25.0 的启动越界问题（1.8.1），并在本版进一步修复粉版「我的」页缺少「哔哩漫游设置」入口、、尊重「自定义我的页面」精简隐藏配置（取消自动回滚、修复自定义弹窗勾选下标错位）的问题，均已实机验证。

---

## 安装与覆盖升级

### 1. 下载对应安装包

| 安装包文件 | 适用客户端（arm64） | 体积 | 类型 |
|---|---|---:|---|
| [`BiliBili_9.25.0_LSPatch1.2_BiliRoaming1.8.2.apk`](https://github.com/xuni288/BiliRoaming/releases/download/v1.8.2/BiliBili_9.25.0_LSPatch1.2_BiliRoaming1.8.2.apk) | 手机粉版 `9.25.0`（`tv.danmaku.bili`） | 373.8 MB | 内嵌模块整包 |
| [`BiliBiliHD_2.5.1_LSPatch1.2_BiliRoaming1.8.2.apk`](https://github.com/xuni288/BiliRoaming/releases/download/v1.8.2/BiliBiliHD_2.5.1_LSPatch1.2_BiliRoaming1.8.2.apk) | 平板 `HD 2.5.1`（`tv.danmaku.bilibilihd`） | 298.2 MB | 内嵌模块整包 |
| [`BiliRoaming_1.8.2_module.apk`](https://github.com/xuni288/BiliRoaming/releases/download/v1.8.2/BiliRoaming_1.8.2_module.apk) | 任意官方原版客户端（需已有 LSPosed / Vector 框架） | 630 KB | 独立模块备用 |

<details>
<summary><b>查看 SHA-256 完整性校验值</b></summary>

```text
b0a121bee2f4045d65c7a72bf9fd6d32ace5debd1132635e07d3025bf9156a6f  BiliBili_9.25.0_LSPatch1.2_BiliRoaming1.8.2.apk
b529d5b10899cdb2c26d081da8837f98a3d005e1846d28179c3f4d0eee7aa196  BiliBiliHD_2.5.1_LSPatch1.2_BiliRoaming1.8.2.apk
cd1747eaec3383776fc5551475fde090e87dc27080bc3d956aa5def408eff568  BiliRoaming_1.8.2_module.apk
```

</details>

### 2. 签名与升级规则

> [!TIP]
> **同签名可直接无损覆盖升级**：本系列安装包统一使用 `key0`（`CN=xiawanli`，证书 SHA-256 `c081890c…433be1d`）签名。如果你的设备当前安装的是该证书签名的旧 LSPatch 包（如本系列 1.7.x / 初版 8.41 包），直接执行覆盖安装即可完整保留 B 站登录态、缓存与漫游配置：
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
2. **检查新版本**：进入漫游设置首页，点击顶部卡片中的版本胶囊 `v1.8.0` 即可手动检查；若发现新版本，再次点击版本胶囊即可跳转至本仓库最新 Release 下载页。
3. **首次冷启动说明**：升级后第一次启动会重扫一次宿主混淆符号（约 1–2 秒），之后自动写入缓存，后续冷启动反查缓存读取仅约 **3–5 毫秒**。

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

- **LSPatch v1.2 (build 487)** 内置 Vector 核心（API 102），`liblspatch.so` 已支持 **16 KB ELF 段对齐**，并通过本仓库脚本做 16KB zipalign，可兼容 Android 15 / 16 / 17（Android 17 联想平板实测通过）。
- **`sigBypassLevel = 2`（`-l 2`）**：在 Android 17 上稳定绕过签名验证；不使用 `-l 3` 是因为 svc 层原生 hook 在 Android 17 上有启动 ANR / 原生崩溃风险（已在其它项目的 Android 17 实机中验证）。

</details>

<details>
<summary><b>目前已知的功能边界有哪些？</b></summary>

- **HD 长按评论复制弹窗**：HD 2.5.1 长按评论仍弹出宿主原生底部菜单（菜单内自带「复制」可用），模块的自定义自由复制弹窗暂未接管新版 HD 评论容器。
- **相关视频去推广**：首页推荐去广告已生效；视频详情页「移除下方相关推广」对新版 protobuf 广告字段仍在适配。
- **部分平台差异化开关**：在特定宿主不存在对应目标实现的开关（如 HD 的空间 UID 前缀开关、粉版的头像跳转开关）已按宿主自动从菜单中移除，避免留下无效空开关。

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
