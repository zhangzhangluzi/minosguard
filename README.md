# MinosGuard 1.1.0
适用于 Apple Silicon、macOS 14 及以上的第三方菜单栏工具。请先安装 Minos。
[下载 macOS 标准安装包（.pkg）](https://github.com/zhangzhangluzi/minosguard/releases/download/v1.1.0/MinosGuard-1.1.0-macOS-arm64.pkg) · [SHA-256 校验值](https://github.com/zhangzhangluzi/minosguard/releases/download/v1.1.0/SHA256SUMS.txt)
1. 在当前账户的桌面上安装。升级 1.0 或 1.0.1 时请保持旧版 MinosGuard 运行。
2. 双击下载的 .pkg，在 macOS 安装向导中点「继续」和「安装」，按提示完成管理员授权。无需终端。应用安装在当前用户的「应用程序」文件夹。
3. 安装完成后，点菜单栏 M 查看「开机自启动（登录后）」和「退出 MinosGuard」。同版本会保留现有安装及运行状态。
首次安装会注册登录启动项。旧版升级保留原配置与备份。此安装包未使用 Developer ID Installer 签名，未经 Apple 公证，macOS 可能阻止打开。请核实下载来源和校验值，不要关闭系统安全保护。
## 运行方式
控制器读取本机 Minos 缓存，按美东日期及收款地址的已验证进度判断达标。达到 15 条时尝试停止运行中的 Minos。平台同步延迟可能导致多接任务。默认允许跨日自动启动 Minos，运行任务会消耗已登录的 Codex 额度。
开机自启动只控制用户登录后是否启动 MinosGuard，与跨日启动 Minos 独立。退出控制器会让 Minos 保持当前状态，暂停限额保护和跨日启动。要恢复保护，请打开 ~/Applications/MinosGuard.app。
