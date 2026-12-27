# 哔哩漫游 1.8.0 移植发行版（BiliClean 樱澈毛玻璃系）

本仓库**仅发布编译好的安装包（Releases）**，用于适配新版哔哩哔哩客户端（免 Root LSPatch 内嵌方案）。不提供源代码。

## 下载

前往右侧 **[Releases](https://github.com/xuni288/BiliRoaming/releases/latest)** 下载最新安装包：

| 安装包文件 | 适用客户端 | 说明 |
|---|---|---|
| `BiliBili_9.25.0_LSPatch1.2_BiliRoaming1.8.0.apk` | 手机粉版哔哩哔哩 `9.25.0`（`tv.danmaku.bili`，arm64） | 内嵌哔哩漫游 1.8.0 模块的整包 |
| `BiliBiliHD_2.5.1_LSPatch1.2_BiliRoaming1.8.0.apk` | 平板哔哩哔哩 HD `2.5.1`（`tv.danmaku.bilibilihd`，arm64） | 内嵌哔哩漫游 1.8.0 模块的整包，已在 Android 17 平板实装验证 |
| `BiliRoaming_1.8.0_module.apk` | 独立模块 | 供已使用 LSPosed / Vector 等框架的用户直接挂载到官方原版客户端 |

每个 Release 正文均附有对应安装包的 SHA-256 校验值，下载后请自行核对。

## 安装与无损覆盖升级

- **签名与打包参数**：使用 JingMatrix **LSPatch v1.2 (build 487)** 打包，签名绕过等级 `-l 2`（`sigBypassLevel=2`），适配 Android 15 / 16 / 17（含 16KB 页对齐），外层统一使用 `key0`（`CN=xiawanli`）证书签名。
- **同签名覆盖升级**：若你设备上当前安装的是同 `key0` 证书签名的 LSPatch 包（如本系列旧版 1.7.x / 1.8.0），可直接覆盖安装并保留账号登录态与漫游配置：
  ```sh
  adb install -r "<安装包路径>"
  ```
- **从官方原版首次换包**：官方原版使用哔哩哔哩官方证书签名，与 LSPatch 重签包证书不同，**不能直接覆盖**，需先卸载官方包（会清除本地缓存，请提前备份）。若提示 `INSTALL_FAILED_UPDATE_INCOMPATIBLE`，请勿继续强行卸载，先确认原包证书来源。
- **Android 版本限制**：`versionCode` 已随官方宿主升级（粉版 `9250300`、HD `2051100`），系统不允许直接降级安装回低版本旧包。

## 打开「哔哩漫游设置」

1. B 站「我的」页面底部菜单点击 **「哔哩漫游设置」**（已实测注入）。
2. 或通过 ADB 显式拉起：
   ```sh
   adb shell am start -n tv.danmaku.bili/tv.danmaku.bili.MainActivityV2 --ez biliroaming_start_setting true
   ```
   平板 HD 将包名替换为 `tv.danmaku.bilibilihd`。

## 使用须知与已知限制

- **检查更新与仓库链接**：1.8.0 已内置指向本仓库的版本检查与 GitHub 入口（在漫游设置首页点击版本号胶囊 `v1.8.0` 手动检查更新）。新版本发布时请确保 Release 标题与模块版本号一致（如 `v1.8.1`）。
- **限区番剧解析服务器**：解锁港澳台/东南亚等区域限制番剧需自填解析服务器。模块会将账号 `accessKey` 发送至你配置的解析节点，请只填写**自建或可信服务器**；未配置时仅识别限区而不替换播放地址。
- **其它已知边界**：HD 端长按评论的自定义复制弹窗暂未接管（可使用宿主原生复制）；部分宿主「视频下方相关推广」对 protobuf 新广告字段的过滤仍在适配中。
- **版权与致谢**：哔哩哔哩客户端版权归其权利方所有；原版哔哩漫游模块致敬原作者 `yujincheng08` 与社区贡献者。本仓库安装包仅供学习交流，请勿用于商业用途。
