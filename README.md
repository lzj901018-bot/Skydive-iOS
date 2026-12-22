# Skydive Duo 中文测试版 · 0.30.0（78）

供本人设备测试的 iOS 非官方构建。此仓库提供源码补丁和构建流程，生成未签名的 ARM64 真机 IPA。实际效果需要在折叠设备上验证。

## 版本 78 的真机检查

- 展开内屏，观察 Skydive 主页能否铺满可用区域。依次横放、竖放、折叠、重新展开。窗口足够宽时首页分成左右两栏，空间较小或字体较大时使用单栏，内容过长时可滚动。系统状态栏保留安全区域。
- 在有明确返回箭头的二级页面说「点左上角返回，只返回一级」。较短的竖向画面允许单击左上角一小块区域，长按和拖动沿用旧边界。
- 在文件传输助手里手动写一段无敏感信息的草稿，把光标移到末尾，明确要求只擦掉输入框里的未发文字。模型收到的指引是单击可见的屏幕退格键，每次核对新画面。此功能依赖模型识别，没有新增发送消息、删除聊天或清空历史记录的指令。

## 安装与基础功能

1. 保留原安装包、原有签名团队及应用标识。重签时保留并签名 `SkydiveActivity.appex`，它负责灵动岛的会话状态。请勿把证书、配对文件或 VPN 配置上传到仓库。
2. 已能控制外屏时，沿用现有的本机路由 `10.7.0.1/32`。本构建不包含内置 VPN 扩展，不需要再开一个 VPN。只有尚未配置本机控制通道时才需要按配对向导操作。
3. 展开内屏，在「设置 → 测试手机控制」查看画面、文字方向和裁切情况，换到外屏再测。预览只在内存中保存，点「清除预览」即可移除。这个测试不启动 ChatGPT 会话。
4. 在无敏感内容的计算器界面输入几位随机数字，再让 AI 读出数字。横屏和竖屏各测一次。若预览正常但读数错误，请记录当时的方向和屏幕状态。发现黑屏或点击错位时停止会话。
5. 在备忘录新建空白页，或打开微信文件传输助手。会话中先手动轻点输入框，再让 AI 只输入几个汉字，不发送。默认不常驻硬件键盘。只有 AI 不能输入时，才打开「兼容模式（模拟硬件键盘）」并重开会话。此时按键期间软键盘可能暂时收起。

正式会话会向 OpenAI 传输屏幕和麦克风内容。请避开密码、支付和私人对话，测试后停止会话。不要公开包含个人信息的截图或日志。

## 实现和构建

- 使用 CoreDevice 的显示器信息匹配当前亮起的内置屏幕，截图和触摸使用同一块屏的标识。根据画面尺寸和朝向处理旋转，切屏时暂停过渡中的输入。
- 仅在实际需要键盘输入时注册虚拟键盘，松开按键且空闲约 700 毫秒后释放。保留原有指令校验和确认机制。
- 中文覆盖配对、主界面、设置、灵动岛、常用错误和其他控制。底层诊断和部分系统提示可能仍为英文。

在 [Actions](https://github.com/lzj901018-bot/Skydive-iOS/actions/workflows/skydive-inner.yml) 选择 Run workflow。主构建选择 Xcode 27 和 iOS 27.1 或更高的真机 SDK，使用 Swift 6 语言模式。包内版本号和 SDK 需通过检查。具体依赖版本、补丁顺序、编译器兼容调整和测试命令见 [构建脚本](.github/workflows/skydive-inner.yml)。构建无需导入任何签名凭据。构建成功后，用已登录的浏览器打开这次运行的 Artifacts，直接点以 `.ipa` 结尾的文件，手机上无需解压。另一个带机型后缀的归档可供电脑使用，里面包含相同的 IPA。排队超时的运行没有安装包。

从 [固定的上游源码](https://github.com/dhavlthakkar1991-ux/skydive-ios/tree/1f26b54e2a99138ddcc600ef74f231076ba1f708) 开始，在仓库下的 `upstream/` 内依次执行以下步骤可还原应用改动。编译时脚本会将输入补丁应用到固定版本的 DeviceHub 和 idevice 源码上。

```sh
git apply --whitespace=nowarn ../Duo/landscape.patch
git apply --whitespace=nowarn ../Duo/app.patch
cp ../Duo/native.patch Patches/duo-input.patch
git apply --whitespace=nowarn ../Updates/rotation.patch
git apply --whitespace=nowarn ../Updates/controls-zh.patch
git apply --whitespace=nowarn ../Updates/duo78.diff
git apply --whitespace=nowarn ../Checks/duo78.diff
bash Scripts/test-duo-clicks.sh
```

最后一个补丁只更新测试脚本。主构建单独运行 Rust、Swift、横竖屏与重连测试。可在 macOS 上另行执行 `bash Scripts/test-glide.sh` 验证监督模式。

[备用构建](.github/workflows/duo-compat.yml)使用相应 Mac 上可用的 Xcode 26.x 编译、固定版本的 [iOS 27.2 SDK 文本接口](https://github.com/xybp888/iOS-SDKs/tree/e006ed40fc54e646622695c057bf430cc4babd57/iPhoneOS27.2.sdk) 链接主程序和灵动岛扩展。只使用文本格式的链接描述和 SDK 元数据，无需从镜像引入可执行文件。此路径保留原编译工具信息，校验 Mach-O 的 SDK 版本。设备上的实际显示效果仍需单独确认。

## 来源与许可

本项目基于 Raynan Wuyep 及 cell-use 贡献者的 Skydive 和上述 WireGuard 分支。横屏适配部分改编自 [anandx 的贡献](https://github.com/JuanQuenga/skydive-ios/pull/10)。显示器字段参考 [swipt](https://github.com/swipt-automation/swipt) 的 CoreDevice 实现。组合构建沿用上游 [AGPL-3.0 条款](https://github.com/dhavlthakkar1991-ux/skydive-ios/blob/1f26b54e2a99138ddcc600ef74f231076ba1f708/Licenses/EMProxy-AGPL.txt)，原有组件各自的许可和署名保留在包内。
