# SDKShift for Duo

[English](README.md) | **简体中文**

在 iPhone Duo 上修改应用的 SDK 版本标记，探索显示兼容性 —— **无需重启即可实现**。

SDKShift 会修改 iOS 为每个应用记录的 SDK 版本（LaunchServices 中）。默认目标跟随设备当前的 iOS 版本（27.1 → 27.1.0，27.2.1 → 27.2.1），也可以给每个应用自定义任意版本。它不会重新编译应用，也不会升级 iOS，亦不保证出现原生 Duo 布局。

## 1.0.6 更新内容

- **写入后注销生效按钮。** 写入成功后当前页直接出现「注销 SpringBoard（无需重启）生效」按钮，不必切 tab 找。
- **待应用逐条删除。** 批量写入前每条待应用更改可单独移除，计数同步更新。
- **简体中文补齐。** 补上缺失的四十条 zh-Hans 文案。

## 1.0.5 更新内容

- **修复 iOS 27.3.1 上真正导致失败的路径规范化问题。** iOS 的 `stringByStandardizingPath` 会去掉 `/private` 前缀，1.0.4 的路由判断因此把 Containers/Media 路径当成不可达，直接报 `hotd0g cannot reach this path` 并跳过 hotd0g。现在先标准化、再补回 `/private`（与 ForceDuo 2.1 的 `canonical()` 相同顺序）。
- 保留 1.0.4 的全部改动：hotd0g 优先且授权后验证、目录授权常驻、本地 Documents carrier 回退、608 字节 Bundle 布局 + 自动布局发现、取最新 store、清遗留锁，以及 **关于 → 诊断与日志** 导出入口。

## 支持的版本

- **iOS 15.0 – 27.3.1**
- 写入 SDK 标记依赖沙盒逃逸（`worse_query`，或无需 App Group 的 `hotd0g`）。签名只决定应用能否安装和启动。

## 主要功能

- **无需重启。** 写入后，SDKShift 会让 `lsd`（LaunchServices 守护进程）重新加载，然后注销 SpringBoard，不需要重启整台手机。
- **逐应用 SDK 标记。** 每个应用可设置不同的 SDK 版本，写入前有新旧版本审阅。
- **默认安全。** 支持预检（不写入）、自动备份、写入校验，并保留原值用于还原。
- **九种语言。** 英文、简体中文、繁体中文、日语、韩语、西语、法语、德语、越南语（在 **应用 → 应用语言** 中切换）。
- **全程本地。** 不联网查询；字母头像在本地生成。

## 安装（预编译 IPA）

从 [Releases](https://github.com/beinglida/SDKShift-for-Duo/releases) 下载**未签名**的 IPA，自己签名后安装：

1. 从最新 release 下载 `SDKShift-unsigned.ipa`。
2. 用你自己的证书重签（企业证书，或通过 Sideloadly 等工具用个人/开发者账号）。**签名时启用 App Groups 能力**，带上任意一个属于你团队的 `group.*`。应用启动时会读取签名里的 App Group，因此不需要改源码。
3. 安装签名后的 IPA（企业分发用 MDM 或 `itms-services://`；个人签名由签名工具完成）。
4. 在 iPhone 上信任证书：**设置 → 通用 → VPN 与设备管理**。
5. 打开应用，选一个应用，设置 SDK 并写入，然后点 **关于 → Respring**。无需完整重启。

如果应用提示找不到 App Group，说明签名里缺少 App Groups 能力——重签时启用即可。描述文件也必须包含 App Groups 能力，只签证书是不够的。

## 从源码构建

需要 macOS + Xcode 27.2（iOS 27 SDK），最低部署版本 iOS 27.0。

**用 Xcode 跑到真机：** 打开 `SDKShift.xcodeproj`，在 Signing & Capabilities 选你的 Team，添加 App Groups 能力并填一个你自己的 `group.*`，连接并信任 iPhone，开启开发者模式，然后构建运行。

**生成未签名 IPA**（供后续重签分发）：

```sh
./build-unsigned-ipa.sh      # 产物：build/SDKShift-unsigned.ipa
```

App Group **不写死**。应用启动时从自己的签名读取 `com.apple.security.application-groups`，取第一个 `group.*`，因此任何签名方都能用自己的组，无需改源码或重新编译。

## 使用方法

1. **应用** 页：扫描应用列表（默认显示全部应用）。
2. 在应用卡片点 **自定义 SDK**，输入版本（如 `27.3.1`），点 **加入变更**。在底部面板展开 **待处理**，查看所有 旧版本 → 新版本。
3. 点 **1. 预检，不写入**，查看报告（写权限和文件锁结果）。
4. 点 **2. 写入变更** 并确认。应用会让 `lsd` 重新加载；然后点 **关于 → Respring**。改动生效，无需重启。
5. 检查目标应用的内外屏、横竖屏表现。
6. 需要还原时，在应用卡片点 **还原**，再应用并 respring 一次即可。

重新扫描会清空待处理队列，避免误用旧选择。应用更新或数据库重建可能移除覆写。SDKShift 使用独立数据容器，不会导入其他工具的原值。

## 免重启刷新（原理）

完整重启仍是最可靠的方式，但 SDKShift 提供了一条从 [ForceDuoApp](https://github.com/34306/ForceDuoApp) 移植的免重启路径：

1. **重新加载 `lsd`** —— 校验写入成功后，引擎调用 `reloadLaunchServices`：用 `UF_IMMUTABLE` 锁住 store，发送 `AppleLanguagePreferencesChangedNotification`，并等待 `com.apple.LaunchServices.database` 通知（最多 8 秒）。如果 `lsd` 没有重新加载，改动仍在磁盘上，会提示你重启。
2. **Respring（注销）** —— **关于 → Respring** 按钮会呈现 WebKit“NeoSpring”页面（一组渲染服务器无法合成的模糊 3D 图层），用来重启 SpringBoard。SpringBoard 重启，但设备不重启。

如果重新加载未成功，仍然支持并建议完整重启。

## 已测试应用

来自一次较早的测试（iPhone Duo / iOS 27.2，覆写目标 **27.2.0**），仅供参考：

| 应用 | Bundle ID | 观察状态 |
| --- | --- | --- |
| Amazon | `com.amazon.Amazon` | SDK 27.2 · Forced |
| Apple Store | `com.apple.store.Jolly` | SDK 27.2 · Forced |
| Canvas | `com.instructure.icanvas` | SDK 27.2 · Forced |
| Chrome | `com.google.chrome.ios` | SDK 27.2 · Forced |
| eBay | `com.ebay.iphone` | SDK 27.2 · Forced |
| Honor of Kings（国际版） | `com.levelinfinite.sgameGlobal` | SDK 27.2 · Forced |
| Mystro | `MystroDriver.MystroDriverMobile` | SDK 27.2 · Forced |
| Poe | `com.quora.app.Experts` | SDK 27.2 · Forced |
| Uber Driver | `com.ubercab.UberPartner` | SDK 27.2 · Forced |
| X | `com.atebits.Tweetie2` | SDK 27.2 · Forced |
| 夸克 | `com.quark.browser` | SDK 27.2 · Forced |
| 抖音 | `com.ss.iphone.ugc.Aweme` | SDK 27.2 · Forced |
| 王者荣耀（中国版） | `com.tencent.smoba` | SDK 27.2 · Forced |

应用或 iOS 更新后，请重新检查并按需重新应用。

## 排查

- **“找到缓存但无法打开其 store”** —— 缓存存在，但沙盒请求被拒。打开 **关于 → 诊断与日志** 导出日志，可看到哪条授权路径被拒及原因。在 iOS 27.3.1 上这是 1.0.4 修复的授权层问题。
- **“inode 扫描超时”** —— 没及时扫到缓存；可重试。
- **“找不到 LaunchServices 缓存”** —— 没有匹配的缓存；该 iOS 版本可能不受支持。
- **找不到 App Group** —— 重签时启用 App Groups 能力（描述文件也要包含）。
- **关于 → hotd0g 诊断** 会用与扫描相同的授权路径探测，报告各个重要目录能否到达（以及能列出多少条目）。

签名方式不会影响这些报错：它们发生在应用启动之后，所以如果不同签名方在同一 iOS 构建上遇到同样的报错，原因是系统/漏洞支持，而非签名。

## 从其他工具的覆写恢复

如果其他工具改过某个应用的 SDK 标记，SDKShift 无法仅凭当前值推断真正的原值。请先在**修改前的备份**中核实该应用的 Bundle ID 和 SDK 版本，然后在它的卡片上点 **从备份恢复**：

1. 确认 Bundle ID 和当前 SDK。
2. 输入你在备份中核对过的版本并确认。
3. 查看待处理的恢复项，先 **预检，不写入**，再应用并 respring。
4. 只有写入成功后，才会清除该应用旧的恢复标记。

这不会导入整个数据库，也不证明应用真实的构建 SDK。请勿猜测目标版本。

## 验证与限制

- 较早的构建在 iPhone Duo / iOS 27.2 上读取到 604 字节 Bundle 记录，解析出 400 个应用。
- 回归检查可在 macOS 上运行，无需设备：

```sh
swiftc -parse-as-library Sources/ShiftWorkspace.swift Tests/WorkspaceChecks.swift -o /tmp/sdkshift-workspace-checks
/tmp/sdkshift-workspace-checks
python3 Tests/check_localizations.py
```

- 默认目标在本机由 `ProcessInfo.operatingSystemVersion`（含修订号）得出，不联网查询，也不取 Xcode 的编译 SDK。
- 启动时不会自动写入 SDK。卸载前请保存恢复数据。

## 项目结构

| 文件 | 用途 |
| --- | --- |
| `Sources/ShiftInterface.swift` | SwiftUI 界面（应用、记录、关于） |
| `Sources/ShiftWorkspace.swift` | 变更请求、恢复点、持久化 |
| `Sources/CacheGateway.swift` | 引擎适配与运行时本地化 |
| `Sources/FDEngine.m/.h` | 数据库访问、解析、校验写入、`lsd` 重新加载 |
| `Sources/worse_query.m/.h` | 沙盒逃逸路线（备用，旧版本） |
| `Sources/hotd0g.m/.h` | `hotd0g` 沙盒逃逸路线（GPL-3.0，保留原声明） |
| `Sources/NeoSpring.m` + `Sources/respring.html` | WebKit“NeoSpring”注销（GPL-3.0，保留原声明） |
| `Sources/*.lproj` | 九种界面语言 |

## 来源与许可

- [ForceDuoApp](https://github.com/34306/ForceDuoApp)：缓存引擎、`lsd` 重新加载和 WebKit“NeoSpring”注销（GPL-3.0）。WebKit 技术由 neonmodder123、skadz108、rooootdev 提供，经 GestaltX/Ketamine。
- [worse_query](https://github.com/forcequitOS/worse_query)：GPL-3.0-or-later，保留原声明。
- [hotd0g](https://github.com/lostfnm/hotd0g)：GPL-3.0，保留原声明。
- [社区 SDK 实验](https://www.reddit.com/r/sideloaded/comments/1xvhqh4/release_experimental_duo_sdk_remove_the_black/)：灵感来源。

本项目为衍生原型，以未签名 IPA 形式分发供个人重签。若再分发，请遵守上述 GPL-3.0 条款。

