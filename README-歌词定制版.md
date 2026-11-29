# 透明悬浮歌词（1.1-lyrics.1）

基于 SamZebrado / TransparentFloatingBrowser 的 main 源码（上传的 ZIP 对应提交 70576105ae0605813b31263346fdc67eca6a9d18）。保留原 LICENSE、原 README 和主要实现。

## 修改
- 编辑模式仍显示控制按钮，点击「显示」后移除整个按钮窗口，不留下不可见的触摸区域。
- 通知栏新增「恢复编辑模式」「停止悬浮窗」。Android 13+ 会请求通知权限；即便拒绝，也可回到主界面点击「恢复编辑模式」。
- 保留原项目的透明网页与 Android 12+ 触摸穿透透明度限制。
- 独立 applicationId（com.samzebrado.transparentfloatingbrowser.lyrics），可与原版共存。请先停止原版悬浮服务，避免两者重叠。
- 默认歌词 URL：http://192.168.0.3:9863/lyric，可修改。此 URL 是局域网地址，建议用私有仓库编译。

## GitHub Actions 云端编译
1. 登录 GitHub，新建一个 Private 仓库，不初始化 README / .gitignore / license。
2. 解压此 ZIP，把内部所有项目文件及文件夹上传到仓库根目录（app、gradle、.github 等均位于根目录）。确认 `.github/workflows/build-apk.yml` 也已上传。如果网页上传遗漏 `.github`，用 Add file → Create new file 创建这个完整路径，把本地 YAML 文件的内容复制进去。
3. 在 Actions 页面查看 Build lyrics APK；首次 push 到 main/master 会触发，也可在 Actions 中手动 Run workflow。
4. 成功后，在该次运行详情的 Artifacts 中下载 FloatingLyrics-1.1-debug，解压得到 app-debug.apk（Gradle 自动调试签名）。
5. 手机安全扫描后安装；如果出现恶意软件警告不要强行绕过。授权悬浮窗及通知权限。此调试包适用于测试，不是正式商店发行包。不同云端运行可能生成不同调试签名，后续安装新构建可能需卸载旧的定制版（原版不受影响）。

## 验收
- 启动后调整歌词位置和大小，点「显示」，橙色按钮应完全消失，歌词仍滚动。
- 测试歌词区域能否操作游戏；系统可能限制悬浮窗或触摸穿透。
- 下拉通知栏恢复编辑，再点「显示」；也测试主界面的恢复按钮。
- 停止悬浮窗，确认歌词与控制按钮均消失。

## 状态
已修改源码，检查 XML 和工作流 YAML 的解析。当前环境没有 Android SDK/Gradle 依赖，且无法解析 Google 下载域名，尚未实际完成编译或手机测试。包内不包含预编译 APK，需运行上述工作流。
