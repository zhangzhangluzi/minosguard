# MinosGuard 1.1.0
适用于 Apple Silicon、macOS 14 及以上的第三方菜单栏工具。请先安装 Minos。
[下载安装包](https://github.com/zhangzhangluzi/minosguard/releases/download/v1.1.0/MinosGuard-1.1.0-macOS-arm64.zip) · [SHA-256 校验值](https://github.com/zhangzhangluzi/minosguard/releases/download/v1.1.0/SHA256SUMS.txt)
1. 使用原安装用户登录。升级 1.0 或 1.0.1 时保持旧版 MinosGuard 运行。
2. 解压下载的 ZIP，保持两个文件在同一文件夹，双击 Install.command。首次安装会注册用户登录启动项，升级会保留原配置和旧版备份。
3. 看到 PASS 后点菜单栏 M，检查「开机自启动（登录后）」和「退出 MinosGuard」。已安装 1.1.0 时不会覆盖。
本包使用本地临时签名，未经 Apple 公证。若 macOS 拦截，请先核对来源和校验值，无需关闭系统安全保护。
## 运行方式
控制器读取本机 Minos 缓存，按美东日期及收款地址的已验证进度判断达标。达到 15 条时尝试停止运行中的 Minos。平台同步延迟可能导致多接任务。默认允许跨日自动启动 Minos，运行任务会消耗已登录的 Codex 额度。
开机自启动只控制用户登录后是否启动 MinosGuard，与跨日启动 Minos 独立。退出控制器会让 Minos 保持当前状态，暂停限额保护和跨日启动。要恢复保护，请打开 ~/Applications/MinosGuard.app。
