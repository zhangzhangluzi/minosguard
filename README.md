# MinosGuard 1.2.0
适用于 Apple Silicon、macOS 14 及以上的第三方菜单栏控制器。请先安装 Minos。
[下载 .pkg 安装包](https://github.com/zhangzhangluzi/minosguard/releases/download/v1.2.0/MinosGuard-1.2.0-macOS-arm64.pkg) · [SHA-256 校验值](https://github.com/zhangzhangluzi/minosguard/releases/download/v1.2.0/SHA256SUMS.txt)
## 安装与授权
在原使用账户双击 .pkg，按系统安装向导完成管理员授权。支持新装和从 1.0、1.0.1、1.1.0 升级。升级保留进度和旧版备份，旧控制器会退出。新装和旧版升级均需重新选择权限，所有选项默认关闭。
安装后请查看 MinosGuard 授权窗口。如果没有弹出，请从个人应用程序文件夹打开 MinosGuard，点击菜单栏 M → 管理权限。选好后点「保存选择」。点「全部拒绝」可撤回全部功能，Minos 保持现状。点「取消」保留原选择。
| 授权项目 | 用途 |
|---|---|
| 读取 Minos 进度 | 每两秒读取本机配置、收款公址、进程与任务状态。控制记录保存在本机，日志只显示部分地址。 |
| 允许停止 Minos | 依赖读取权限。达标、异常或手动锁定时请求退出 Minos，超时会发送终止信号，可能中断任务。 |
| 跨日启动 Minos 并检查 Codex 登录 | 依赖前两项。美东新一天可打开或重启 Minos，并执行 codex login status。Minos 接单会消耗 Codex 额度并向平台上传结果。 |
| 开机自启动（登录后） | 在当前用户 LaunchAgents 中注册控制器，下次登录桌面后运行。 |
**要启用 15 条自动暂停，请至少勾选前两项。** 计数按美东日期和收款地址计算，平台同步延迟可能导致多接任务。要同时跨日恢复和登录启动，请勾选四项。控制器退出或未授权停止时，不会执行限额保护。
以上选择由 MinosGuard 自身管理，管理员安装授权和 macOS 系统隐私权限分别处理。无需提供私钥、助记词或 API Key。安装包未使用 Developer ID Installer 签名，未经 Apple 公证，macOS 可能阻止打开。请核实来源及校验值，无需关闭系统安全保护。
