# kk · Apple 三端技术选型

0.5　／　评审提案　／　尚未实现或跑分

[公开源码仓库](https://github.com/Civitasv/kk) 与用户的私有同步仓库相互独立。本稿保留早期取舍。后台和通信方案已由 [0.6 系统架构](../architecture/overview.md) 取代。当前范围是 macOS、iPhone 和 iPad，延续 0.1.1–0.4 交互规格。

## 01　推荐组合

**用 Swift 共享业务逻辑，在每个平台把交互做对。** Xcode 项目包含 macOS App 和 iOS/iPadOS 通用 App 两个应用目标。另设一个用户可停用的 Mac 后台组件。共享代码用本地 Swift Package 组织，首版保持一个工程和少量依赖。

| 层 | 选择 | 边界 |
| --- | --- | --- |
| 语言与状态 | Swift 6 语言模式、结构化并发、Observation | UI 状态由主线程隔离。任务事件、数据库和网络在各自隔离范围内处理。界面销毁不取消已经交接的工作 |
| 界面 | SwiftUI 为主，局部接入 AppKit / UIKit | 共享视觉规则、消息块与状态。Mac 和移动端各自实现窗口、导航、焦点、输入和滚动行为 |
| 文字与图像 | 系统文本引擎、原生富文本、Image I/O | 长文按块渲染、图片按显示尺寸降采样。小鸟用矢量资源和短促状态动画，静止时不跑定时器 |
| 本地资料 | SQLite + GRDB，附件单独存文件 | 本机数据库供读写，按需分页。可导出 Markdown + 结构化索引。机密信息放 Keychain，不进导出或仓库 |
| 执行 | macOS 用户级后台组件，必要时使用 SMAppService，Mac 窗口通过 XPC 交互 | 一个主机持有任务执行权，后台组件可独立于窗口运行。iPhone 与 iPad 不运行 Agent |
| 传输 | Network.framework + Bonjour + TLS，HTTPS 请求用 URLSession | 局域网发现、外出时通过用户自有网络连接。设备身份与授权另行校验。SSH 为 Mac 上的一种远端执行方式 |
| 同步 | GitHub REST Git 数据接口，批量提交可移植文件 | 手动同步起步。可用主机直连时不依赖 GitHub。仓库导入不触发任务 |
| 质量 | Swift Testing、XCTest / XCUITest、Instruments、OSSignposter | 单元测试覆盖决策和恢复，真机测长对话、输入延迟、掉帧、内存、能耗和任务交接 |

建议先以 macOS 15、iOS 18、iPadOS 18 为最低系统候选，最新正式版 SDK 构建。最低版本是工程范围提案，待核对目标用户设备和依赖后定稿。新系统专有 API 按可用性启用，基础体验不依赖新系统独占能力。

## 02　决定原生手感的三个地方

**输入。** Mac 先用 NSTextView，移动端用 UITextView，外面只包一层 SwiftUI 接口。系统负责选词、撤销、光标、听写和粘贴。中文输入法仍处于组合输入时，回车只负责选词。模型吐字、同步到达与任务进度变化不能改写输入区、选区或焦点。

**长对话。** 消息有稳定标识。只拉取视口附近内容，旧回复缓存已完成段落，活跃回复只更新末尾变化的段落。试用约 33 毫秒的合批窗口，第一段和结束立即提交。不要每个 token 重建整个消息列表或写一次数据库。上翻、选字或在 iPad 分屏调整尺寸时，以可见消息和偏移量恢复阅读位置。

先用 SwiftUI 列表原型验证。若长文滚动、跨消息选择或动态高度导致锚点跳动，替换消息视口为 NSCollectionView / UICollectionView。保留相同的消息模型和布局测试，避免把整套界面重写两遍。原型时先验证跨段复制是否符合预期。

**窗口与设备。** Mac 使用独立设置窗、标准命令菜单、快捷键、拖放和弹层。iPhone 单栏，键盘避让、侧滑返回与半高面板优先。iPad 根据实际可用宽度切换阅读栏，兼顾外接键盘、指针、旋转与分屏。三端同一话题的草稿、光标和阅读位置按设备隔离。每日首次打开仍是空白页和小鸟。

[Apple 的 AppKit 集成](https://developer.apple.com/documentation/swiftui/appkit-integration) 和 [UIKit 集成](https://developer.apple.com/documentation/swiftui/uikit-integration) 给出了这两种混合方式。

## 03　任务与连接

手机或 Mac 窗口提交请求 → 受信任的 Mac 后台组件校验权限并持久化 → 回报已受理 → 选择已授权执行方式 → 回传进度或具体批准请求 → 保存结果。用户始终只见 kk。

- 每次请求带唯一标识，主机对重复提交返回原任务。主机保存任务状态与事件序号。手机前台重连时仅补缺失事件。外部操作执行后若主机崩溃且没有回执，回到「核对状态」，不能只凭标识保证外部写入绝不重复。
- 主机确认接手后，允许继续聊天。补充要求要绑定具体任务和版本。批准绑定具体设备、资源、动作与输入版本。版本过期、已被另一端处理、配对撤销时拒绝旧批准。普通消息和 Git 导入不能批准操作。
- 首个执行适配器先支持可控的只读工作和明确确认后的单文件导出。后续接入已有 Agent 或远端执行端前，验证其是否能限制文件范围、阻止未批准的副作用、取消与报告状态。不能限制时不开放自动执行。人格和前端按钮都不能替代执行端权限检查。
- 关闭 Mac 窗口、退出后台组件、设备休眠是三个独立事件。用户主动开启后台执行；停用时提示受影响任务。Mac 睡眠和断网期间不能承诺可用。iPhone、iPad 离线只查本地内容、编辑和存草稿，恢复连接后不自动发出草稿。
- Bonjour 仅用于发现，用户触发配对时才请求局域网访问。绑定双方身份、核对数字、保存各自权限。采用成熟的认证与加密组件，六位数字不作长期凭据。跨网可使用用户已有的 Tailscale 等网络地址。无自建中转，不承诺离线通知必达。
- SSH 首版仅在 Mac 适配系统 SSH 客户端，按主机核验身份，使用受控参数和固定远端协议。登录成功不等于能在远端执行 kk 任务。Mac 关机后若希望手机直达服务器，服务器须另有独立的 kk 服务和配对能力，后续再评估。

参考 [SMAppService](https://developer.apple.com/documentation/servicemanagement/smappservice)、[iOS 后台执行](https://developer.apple.com/documentation/xcode/configuring-background-execution-modes)、[Network](https://developer.apple.com/documentation/network) 和 [本地网络隐私](https://developer.apple.com/documentation/technotes/tn3179-understanding-local-network-privacy)。

## 04　存储与同步

选择 [GRDB](https://github.com/groue/GRDB.swift) 的主要原因是需要明确管理迁移、分页、事务、同步版本和冲突记录。SwiftData 作为团队希望减少依赖时的备选，先用同样的长会话和恢复样例比较，不预设性能结论。中文搜索要单独验证短词、混合英文、表情和连续汉字，避免把默认分词等同于中文可用。

Mac 后台组件独占任务账本写入，界面通过明确接口读写。窗口仍保有本地草稿和可用的历史快照。移动端独立缓存获准话题。附件按需下载，优先使用缩略图。机密字段用 [Keychain](https://developer.apple.com/documentation/security/keychain-services) 管理。受限设备不持有可读取完整仓库的授权。

GitHub 只同步用户选定的可移植资料。按话题、记忆条目和人格版本拆分，避免上传正在写入的 SQLite 数据库。通过 [Git trees](https://docs.github.com/en/rest/git/trees) 聚合一次同步的改动，更新 [引用](https://docs.github.com/en/rest/git/refs) 时禁用强制覆盖。并发变化先重新计算，再展示冲突。先确认仓库私有性、同步范围和读取者，明确旧提交和未加密文稿的可见性。产品源码仓库不能作为个人资料默认目的地。

## 05　先量什么

以下为候选目标，尚无实测值。固定最老支持机型与一台高刷新率设备，使用 Release 构建、脱敏合成数据与本地模拟流，区分网络和 UI 开销。

| 试验 | 初步通过条件 |
| --- | --- |
| 每天第一次打开 | 首屏不等网络、仓库或 Agent；冷启动至可输入 P95 ≤ 1 秒，记录至少 30 次 |
| 一万条消息、长回复、图片与代码块 | 打开最近一页 P95 ≤ 300 毫秒。持续滚动 60 秒，帧预算按实际刷新率观察，记录卡顿率和最慢帧 |
| 持续生成时用中文输入 | 按键到显示 P95 ≤ 50 毫秒。候选回车不误发。选区和光标不跳，无整页重复解析 |
| 反复打开长会话与大图 | 10 轮后检查内存、泄漏、图片解码和缓存回收。空闲时没有周期性重绘 |
| 手机锁屏、断网、Mac 窗口关闭 | 主机在线且已受理时继续执行，重连后接回同一任务，保留草稿，未确认的写入不发生 |
| 两端同时批准与 Git 冲突 | 只采纳一个有效决定，冲突版本均可回看，导入不会执行任务 |

用 [SwiftUI Instruments](https://developer.apple.com/videos/play/wwdc2025/306/) 记录视图更新、主线程阻塞和滚动卡顿。先拿数据再决定是否替换视图技术。

## 06　发布和开发顺序

Mac 先评估 Developer ID 签名、公证后独立分发，便于验证本地 CLI、SSH 和受限文件操作。若走 Mac App Store，Apple 要求启用 App Sandbox，需为各个执行方式逐一验证权限范围。[App Sandbox](https://developer.apple.com/documentation/security/app-sandbox) 与 [公证要求](https://developer.apple.com/documentation/security/notarizing-macos-software-before-distribution)。iPhone 与 iPad 共用一个通用应用，先走真机和 TestFlight 验证。分发方式尚未确定。

1. 设计评审后先做原生对话样机，用模拟数据同步验证三端输入与阅读。
2. 打通一次最小真实交接。手机发出请求，Mac 接手，手机锁屏，Mac 完成，iPad 取回，另一端不能重复批准。
3. 验证本地导出、恢复、GitHub 冲突与 SSH 限权，再决定首发能力。

本稿记录 0.5 阶段的选型讨论。
