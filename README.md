# OpenDisplay USB 120fps 实验

基于 [peetzweg/opendisplay v1.30.3](https://github.com/peetzweg/opendisplay/tree/v1.30.3)，固定上游提交 `90f7446e01a5ce051fc6f8c2eca16dc1cea3557b`。目标设备为 M1 Pro Mac（macOS 14.2）和 M2 iPad Pro（iPadOS 27）。

Mac 与 iPad 两端已使用现有 Xcode 15.4 命令行工具成功编译，Mac 最低系统版本和签名、IPA 结构已验证；尚未完成设备安装与 USB 实测。120fps 是请求上限，实际捕获、编码、接收和呈现帧率需要分别验证。

## 构建

[构建工作流](https://github.com/gaoj58835-source/opendisplay-120hz-test/actions/workflows/build-120hz.yml)可手动触发，在 GitHub 云端生成两端程序。本次云端运行因 macOS arm64 机器容量不足、未能分配到运行器而失败，已改用本机原有工具完成备用包；没有新增 Xcode 或升级系统。工作流检出固定上游提交、校验并应用本仓库的补丁，然后测试、编译和打包。

构建成功后，Artifacts 中的 `OpenDisplay-120-experiment` 包含：

- `OpenDisplay-120-macOS.zip`：最低 macOS 14.0 的 `OpenDisplay Dev.app`，保留上游独立 Debug 身份，关闭自动检查更新。
- `OpenDisplay-120-iPad-unsigned.ipa`：`OpenDisplay 120 Test`，独立应用标识，需要在本机用 Sideloadly 等工具签名安装。
- 实际应用的补丁、上游提交和 SHA-256 校验值。

产物保留 3 天。工作流不会使用 Apple 账号或发布到 App Store。Mac 程序使用临时签名，没有开发者公证；iPad 包尚未签名。

## 修改与验证

补丁提高视频流请求上限，使虚拟显示器创建与调整模式时保留请求刷新率，iPad 接收端声明至多 120fps，并在视频视图显示期间请求 ProMotion。对端声明的帧率、解码预算和 H.264 编码级别限制仍会生效，旧版接收器仍限制为 60fps。

本地已通过 52 项策略/画布 XCTest 回归测试、14 项帧率协商与限帧检查，以及 Swift 语法和构建脚本检查。两端已本地编译并打包；实机 USB 呈现测试仍待完成。补丁另包含两处旧 Swift 编译器的 Network 回调兼容修正，使用上游已有的锁状态模式保证只恢复一次 continuation。

测试时先选择 Fast 或 Balanced，打开接收端性能面板，确认 USB 连接、编解码格式和实际接收 FPS。在持续滚动或移动窗口时测量；静止桌面不会持续产生新画面。配置日志显示 `@120fps` 仅说明选择了目标帧率，不能单独证明屏幕实际呈现 120fps。

## 回退

退出实验版，使用原有正式版。实验版不会覆盖正式版的应用标识。本仓库、构建记录和产物均为本次尝试的独立资源。

上游项目使用 GPL-3.0；许可证见 [LICENSE](LICENSE)，实验补丁见 [120hz-v1.30.3.patch](120hz-v1.30.3.patch)。
