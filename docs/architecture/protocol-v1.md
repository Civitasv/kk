# kk.v1 · 客户端与 kkd 通信协议

草案 0.6　｜　面向 Swift 和 Rust 的互操作评审

本文只约定客户端与主机接口。Agent 进程接口、SSH 会话和 GitHub 文件格式是独立边界。下文「必须」表示设计约束，大小、频率、时限、枚举扩展属于首轮验证基线。示例用短标识，实际应生成全局唯一的不透明标识。

## 01　连接

| 通道 | 约定 |
| --- | --- |
| 业务 | wss://〈host〉:〈port〉/v1/rpc，WebSocket 子协议 kk.v1，TLS 1.3，已登记设备双向认证 |
| 文件 | 同一受信任主机的 HTTPS /v1/blobs，使用同一设备身份，每个请求独立鉴权 |
| 配对 | 隔离的 HTTPS /v1/pair，限时开放。未登记身份只能使用受限的配对流程，不能读业务数据 |
| 发现 | Bonjour 在可配对时发布可达位置，局域网外可手输用户已有网络地址。发现结果没有授权意义 |

本机回环也要认证。业务入口需客户端证书；配对入口通过单独的监听端口隔离初次登记，不能把缺少客户端证书的会话降级到业务接口。无产品方中转。凭据不进入 URL、日志、仓库或同步事件。禁止不受信的网页来源发起业务连接。禁止通过 TLS 早期数据发送有副作用的请求。

**身份引导。** 第一台 Mac 经本机所有者的可信安装流程建立管理员身份。Linux 经服务器本机管理入口创建邀请。配对按「邀请 → 核对双方 → 明确授权 → 原子消费邀请 → 获得设备身份 → 重连业务通道」进行。建议一次性邀请 120 秒失效，限次尝试，只有所有者显式开启时才可用。二维码或受信渠道携带主机身份依据与一次性邀请；手输地址仅用于定位，必须另有可信身份核对。六位屏显数字不能当口令或唯一信任依据。私钥由各设备本地生成保管。生产前须定稿成熟的凭据登记、双方验证、轮换及恢复方式，未验证时禁用远程配对。不得关闭 TLS 校验换取连通性。

| 配对端点 | 输入 | 结果与边界 |
| --- | --- | --- |
| 管理端 RPC pair.open | op_id、有效期 | invite_id、失效时间、一次展示的邀请材料。只发给发起管理端 |
| 配对端 POST /v1/pair/requests | 邀请证明、设备显示名、设备公钥登记材料 | pair_id、待核对状态。绑定原设备和待确认会话，不能靠 pair_id 冒领 |
| 配对端 POST /v1/pair/requests/{id}/confirm | 设备核对结果及原会话证明 | 拒绝则立即关闭，接受则等待管理端 |
| 管理端 RPC pair.decide | op_id、pair_id、expected_rev、决定、话题范围与权限 | 两端有效同意后才登记。管理端可随时拒绝 |
| 配对端 GET /v1/pair/requests/{id} | 原设备持有证明 | pending、approved、denied、expired。仅批准后发给该设备所需的公开证书材料，不返回历史 |

以上是状态与接口边界，不自定义密码学协议。设备与主机身份验证参考 [TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446.html) 和 [TLS 服务身份校验](https://www.rfc-editor.org/rfc/rfc9525.html)。Apple 侧候选为 [URLSessionWebSocketTask](https://developer.apple.com/documentation/foundation/urlsessionwebsockettask)、Keychain 与本地网络权限。Rust 侧候选为 [axum](https://docs.rs/axum/latest/axum/extract/ws/index.html) 和 [rustls](https://docs.rs/rustls/latest/rustls/)。

## 02　消息封装

采用 [WebSocket](https://www.rfc-editor.org/rfc/rfc6455.html) 承载 [JSON-RPC 2.0](https://www.jsonrpc.org/specification) 的受限子集。一个 UTF-8 文本消息只含一个 JSON 对象，按完整消息而非底层帧解析。v1 不使用批量调用，数组请求按无效请求处理。客户端仅发送带 id 的请求。客户端通知永远不能触发业务变更且不返回应答。主机主动推送用无 id 的通知。响应仅有 result 或 error 之一，允许乱序返回。禁止重复键和非有限数字。

| 字段 | 语义 |
| --- | --- |
| id | 字符串，仅在一条连接内匹配本次请求与回复。重连后换新 id |
| op_id | 每次明确写入意图生成一个新标识；网络重试沿用同一个。用户再次独立发起操作才换新值 |
| device_id / space_id | 由主机通过认证和握手决定。请求不能自报身份或目标空间绕过授权 |
| topic_id / message_id / task_id | 对话、消息、任务的长期标识。一条输入对应一个根任务，内部子任务不出现在主界面 |
| rev / expected_rev | 对象修订号与条件写入前提。全局游标不能代替对象版本 |
| plan_rev / approval_id / effect_id | 本次内容方案版本、一次性决定、外部动作记录，分别演进 |
| cursor | 主机签发的不透明字符串，绑定空间、设备和访问范围版本。只做相等判断，不按大小排序 |

所有时间使用 UTC RFC 3339 字符串，过期由主机时钟判断。版本、序号、大小使用非负整数，限制在 JSON 安全整数范围。可选字段缺省即不变，清空必须由方法显式定义。未知响应附加字段可忽略；不识别的权限、关键状态或有副作用的请求字段必须拒绝。未知方法返回 -32601。业务控制消息建议上限 256 KiB，超限关闭码 1009。单条聊天正文建议上限 64 KiB，超长输入可转附件。大对象不得在控制通道内塞入 Base64。

### 连接顺序

1. 校验主机身份与设备登记，协商 kk.v1。主版本不一致时拒绝升级，不静默切换明文。第一条请求必须为 session.hello。
2. 主机返回 space_id、device_id、session_id、minor、features、scope_rev 和 limits。主版本固定，minor 协商共同支持的小版本。仅使用双方同意的可选特性。连接到其他空间要切换本地缓存命名空间，不能复用旧游标、操作或草稿目标。
3. 已有游标时调用 feed.open。初次使用或游标过期先 snapshot.begin，按页读完后再从快照游标打开事件流。前台恢复同样处理。收据查询可独立进行。
4. 在线空闲时提议使用 30 秒 WebSocket Ping，连续两次无响应重连。网络错误退避 1、2、4 秒直至 30 秒并加随机抖动。移动端退后台不维持强制保活。遇到撤权、身份变化、协议不兼容，停止自动重连。

## 03　核心方法

下表列出必需字段，方括号为可选。写方法一律包含 op_id，已有对象的条件更新另带 expected_rev。每条连接代表已认证的一台设备，主机对每次请求都重新判权。device 管理仅本机管理员。允许批准不等于已批准。

| 方法 | params | result |
| --- | --- | --- |
| session.hello | client、minor、features | 协商结果与身份 |
| snapshot.begin | [page_size] | snapshot_id、cursor、scope_rev、expires_at |
| snapshot.page | snapshot_id、[next] | items、next，末页为 null |
| feed.open | cursor | stream_id、cursor。主机先发应答，再从该位置推送 |
| feed.ack | stream_id、cursor | 已确认位置。仅传输确认，不代表用户已读 |
| topic.create | op_id、[title] | topic_id、rev。空白首屏不调此方法 |
| message.submit | op_id、topic_id、text、[blob_ids]、[memory_mode]、[target_host_id] | op_id、message_id、task_id、state、rev、can_continue |
| history.page | topic_id、[before]、[limit] | messages、before。默认 50，上限 100，按持久顺序分页 |
| operation.get | op_id | status、[receipt]。仅查询同一设备提交的操作 |
| task.get | task_id | 任务最新快照、效果记录与可执行动作 |
| task.list | [topic_id]、[filter]、[next] | items、next。filter 为 active 或 recent |
| task.amend | op_id、task_id、expected_rev、text | task_id、rev、plan_rev、state。不可修改时返回冲突 |
| task.cancel | op_id、task_id、expected_rev | task_id、state、rev。未收到停止证据时只返回 cancel_requested |
| approval.get | approval_id | 允许展示的目标、版本、内容预览、期限与状态 |
| approval.decide | op_id、approval_id、expected_rev、plan_rev、decision | approval_id、decision、rev、task_id、state。decision 仅 allow_once 或 deny |
| message.get | message_id | 当前已保存的正文、rev、stream_rev、stream_offset、是否最终版本、可访问的来源引用 |

空白页首次发送先创建本机临时话题，首条消息可用 topic_id=null 让主机在同一事务内建话题，响应额外返回 topic_id。消息正文与附件不能同时为空。任务状态与可否继续聊天由主机决定，不由客户端计时推断。审批版本号属于批准对象，不能拿任务的 rev 代替。等待批准时也能发普通聊天；修改拟写入内容必须使用 task.amend。

### 辅助方法

| 领域 | 读 | 写与约束 |
| --- | --- | --- |
| 人格 | persona.get，persona.preview | persona.update。试聊只用草案和示例句，无工具、历史和长期记忆 |
| 记忆 | memory.list，memory.get，message.context | memory.create、update、disable、forget。保存原文、范围、来源、状态和版本，设备与话题双重过滤 |
| 设备 | device.list，device.get | device.grant、device.revoke。授权变更使旧流和授权快照失效，不借缓存继续提供数据 |
| 主机 | host.list，host.capabilities | host.test、host.add、host.update、host.remove。只引用本机凭据名，不回传秘密值 |
| GitHub | sync.status，sync.preview | sync.apply 绑定 preview_id 与仓库基线。基线变化必须重新检查；sync.disconnect 不删除副本 |

辅助接口在 v1 通过 features 分批开放；表内同组缩写继承前缀。任何会访问外部模型、发起连接或产生用户可见效果的方法按写请求对待，包含 op_id。不支持的能力在握手中缺省关闭。

## 04　持久事件与流式文本

**可靠层。** 每个空间内部对变更排序。对外只发有权看见的对象，事件可能被多次送达。每批 feed.batch 含 stream_id、from、to、events。每个事件含 event_id、type、对象标识及 rev，以及必要投影。from 必须等于本机提交过的游标。即便中间的变化被权限过滤，主机也可以发空批推进位置。设备不根据整数跳号推测别的话题。

- 客户端在一次本地事务中按 event_id 去重、按对象 rev 更新投影，并持久化 to，之后 feed.ack。相同批次 to 已保存时只补确认。其他前序不符、收到未知关键事件或无法应用增量时，停止当前流，先补拉对象或重新快照，不能跳过并确认。旧连接的通知不得更新新连接。
- 核心事件包括 topic.created、message.created、message.final、task.updated、approval.requested、approval.resolved、effect.recorded、result.ready、object.removed。事件仅携带设备获准内容。只读客户端可以知道任务正在等待，但拿不到越权路径或可操作令牌。
- 首次快照固定一个一致性边界。分页内容是获准话题索引、活动任务、近期消息、可见设置以及审批摘要。未载入历史按需分页。最后一页落地后原子切换本地投影并从对应游标接流；页间的变更由后续流补齐。快照过期则重新获取，不清草稿。
- 权限变更立即停止旧流，客户端接 scope_changed 或重连发现 scope_rev 不同，先隔离旧投影再重新拉取。撤销设备关闭会话，后续请求拒绝。无法保证远端离线副本立即被抹去。首版建议事件保留 7 天，客户端不能依赖固定时长。游标失效返回 cursor_expired，先重建快照。

**即时层。** message.delta 只发给有权且已通过 feed.open 订阅的连接，字段为 message_id、stream_rev、offset、text。offset 按本轮文本的 UTF-8 字节计算，分片须完整包含 Unicode 标量，不在 Swift 中按字符数量推算。按 30–50 毫秒合并显示。缺段、版本变化或重连时调用 message.get，依据 stream_rev 与 stream_offset 重建。最终以持久的 message.final 及正文引用为准。临时片段不进入游标，不要求逐条回放。

**背压。** 每批最多 50 事件且不超消息上限。慢接收端达到 8 个未确认批次时暂停继续发送，优先丢弃临时进度和文本片段。超时关闭并依赖游标重连。队列有界，任何客户端不能拖住执行器或数据库写入。

## 05　写入、权限和错误

- 首次明确提交前客户端本地保存 op_id、意图和提交状态。主机唯一键为 (space_id, device_id, op_id)，同方法和相同业务参数重试返回原始受理回执。忽略 JSON 对象键顺序，不忽略正文空白、文件版本或目标。相同键换载荷返回 op_mismatch。不同 id 可对应同一 op_id。
- 主机在返回旧回执前先核对当前权限。收据与业务变化同事务提交。回执描述受理时状态，最新状态从 task.get 或事件流获取。关键副作用保留去重记录直至空间被明确退役。普通收据过期后保留已使用标识的最小记录，返回 receipt_expired，不把旧意图当作新操作。
- 丢失回执先查 operation.get，状态为 accepted、not_found 或 receipt_expired。明确未找到时只允许用户手动用原 op_id 重试。查询与迟到提交可能竞态，不能换新键自动重发。主机不可达、收据过期或数据恢复后无法证明原操作结局时显示「待核对」。
- 决定只绑定一次具体目标、操作、内容版本和有效期。当前凭据、设备权限、可见范围、批准对象版本、计划版本任一失效均拒绝。旧批准自动失效，不能复用。一台允许、另一台拒绝时仅首个有效事务生效。采用决定与文件写入成功分开报告。
- 默认不对非幂等工具自动重试。进程失联时查外部证据。只有确认未发生或后端具备可验证幂等性才能恢复同一动作。重做用户明确要求的另一份文件是新的任务。

| code | data.kind | 客户端行为 |
| --- | --- | --- |
| -32700 / -32600 / -32601 / -32602 / -32603 | 标准 JSON-RPC 错误 | 记录请求标识，修正请求或核对状态 |
| -32001 | unauthenticated / device_revoked | 停止重试，重新配对 |
| -32003 | forbidden | 收回动作，刷新授权 |
| -32004 | not_found | 不暴露范围外对象的存在 |
| -32009 | revision_conflict / already_decided / plan_changed | 取最新对象，再由用户决定 |
| -32010 | op_mismatch / receipt_expired | 停止重发，核对原意图 |
| -32011 | cursor_expired / scope_changed | 重新建立授权快照 |
| -32012 | host_unavailable / capability_missing | 保留草稿，提供检查连接入口 |
| -32013 | approval_expired | 不再允许，明确发起新预览 |
| -32029 | busy | 遵循 retry_after_ms，仅自动重试安全读取 |
| -32040 | effect_unknown | 进入核对流程，禁止自动重做 |

error.message 简短，客户端按 data.kind 本地化。仅返回当前设备可见的关联标识、当前版本或重试建议，禁止内部堆栈、凭据和未获准路径。

## 06　文件通道

HTTPS POST /v1/blobs 在已认证设备及获准话题中创建暂存资源，带 Idempotency-Key、目标 topic_id、声明大小及媒体类型；二进制请求体，返回 blob_id、size、校验信息、过期时间。首条带附件消息先明确创建话题。GET /v1/blobs/{blob_id} 在重新校验话题和结果访问权后传输，支持 Range。客户端只传 blob_id，不能请求读取任意主机路径。未绑定暂存资源仅创建者可访问，到期回收。文件大小限额由 hello 协商。首版断点下载、上传失败整件重试。显示预览与授权时固定资源版本。设备撤销后不得用旧链接建立新传输。

## 07　收发样例

以下每行一个独立 JSON 文本消息。id 加 method 为客户端请求，id 加 result 或 error 为响应，无 id 的 method 为主机通知。示例省略其他设备的普通消息和中间批次。b36 表示用户上传的照片集合资料，b9 是生成的 PDF。时间、标识和权限都是虚构示例。第八组是独立的异常分支。

### 1　手机握手

已完成配对。已有本机游标 c40 和获准的 t7 话题。

```jsonl
{"jsonrpc":"2.0","id":"p1","method":"session.hello","params":{"client":"ios","minor":0,"features":["delta","approval"]}}
{"jsonrpc":"2.0","id":"p1","result":{"space_id":"home","device_id":"phone","session_id":"s1","minor":0,"features":["delta","approval"],"scope_rev":3,"limits":{"max_message_bytes":262144,"max_blob_bytes":33554432}}}
{"jsonrpc":"2.0","id":"p2","method":"feed.open","params":{"cursor":"c40"}}
{"jsonrpc":"2.0","id":"p2","result":{"stream_id":"f1","cursor":"c40"}}
```

### 2　回执丢失

主机已写入，但下方第二条帧没有到达手机。P1 是这次明确发送的操作标识。

```jsonl
{"jsonrpc":"2.0","id":"p3","method":"message.submit","params":{"op_id":"P1","topic_id":"t7","text":"帮我挑 3 张，排成一页样张。确认后存到书房 Mac 桌面。","blob_ids":["b36"],"target_host_id":"mac"}}
{"jsonrpc":"2.0","id":"p3","result":{"op_id":"P1","message_id":"m1","task_id":"t9","state":"accepted","rev":1,"can_continue":true}}
```

### 3　iPad 预览

iPad 已独立握手，拥有审批权，自己的游标是 a15。内容修订与审批修订彼此独立。

```jsonl
{"jsonrpc":"2.0","method":"feed.batch","params":{"stream_id":"f2","from":"a15","to":"a16","events":[{"event_id":"e5","type":"approval.requested","approval_id":"a9","rev":1,"task_id":"t9"}]}}
{"jsonrpc":"2.0","id":"i1","method":"approval.get","params":{"approval_id":"a9"}}
{"jsonrpc":"2.0","id":"i1","result":{"approval_id":"a9","task_id":"t9","state":"pending","rev":1,"plan_rev":2,"action":"file.create","host_id":"mac","target":"桌面/银杏样张.pdf","preview_blob_id":"b9","expires_at":"2027-01-01T10:15:00Z"}}
```

### 4　批准一次

授权采纳只表示动作可以继续。仍需等待真正的写入结果。

```jsonl
{"jsonrpc":"2.0","id":"i2","method":"approval.decide","params":{"op_id":"I8","approval_id":"a9","expected_rev":1,"plan_rev":2,"decision":"allow_once"}}
{"jsonrpc":"2.0","id":"i2","result":{"approval_id":"a9","rev":2,"decision":"allow_once","task_id":"t9","state":"running"}}
```

### 5　Mac 也点了取消

另一端手中仍是旧版本。换掉请求 id 和操作标识不能推翻已经生效的决定。

```jsonl
{"jsonrpc":"2.0","id":"m8","method":"approval.decide","params":{"op_id":"M2","approval_id":"a9","expected_rev":1,"plan_rev":2,"decision":"deny"}}
{"jsonrpc":"2.0","id":"m8","error":{"code":-32009,"message":"already_decided","data":{"kind":"already_decided"}}}
```

### 6　手机重新连接

新会话已完成 hello。先查旧的 P1，再读 t9 最新状态，不重复提交。

```jsonl
{"jsonrpc":"2.0","id":"p4","method":"operation.get","params":{"op_id":"P1"}}
{"jsonrpc":"2.0","id":"p4","result":{"status":"accepted","receipt":{"op_id":"P1","message_id":"m1","task_id":"t9","state":"accepted","rev":1,"can_continue":true}}}
{"jsonrpc":"2.0","id":"p5","method":"task.get","params":{"task_id":"t9"}}
{"jsonrpc":"2.0","id":"p5","result":{"task_id":"t9","rev":5,"state":"succeeded","effects":[{"effect_id":"w1","state":"applied","blob_id":"b9"}],"actions":[]}}
```

### 7　补齐历史

示例取补拉末批。旧批次先更新到 c47，客户端已经见过 t9 的第 5 版，按版本跳过重复投影。事务落地后确认游标。

```jsonl
{"jsonrpc":"2.0","method":"feed.batch","params":{"stream_id":"f3","from":"c47","to":"c48","events":[{"event_id":"e9","type":"task.updated","task_id":"t9","rev":5,"state":"succeeded"},{"event_id":"e10","type":"result.ready","task_id":"t9","result_id":"r1","rev":1,"blob_id":"b9","name":"银杏样张.pdf"}]}}
{"jsonrpc":"2.0","id":"p7","method":"feed.ack","params":{"stream_id":"f3","cursor":"c48"}}
{"jsonrpc":"2.0","id":"p7","result":{"cursor":"c48"}}
```

### 8　游标失效的分支

如果游标已失效，原子替换授权投影。示例为另一个空空间，分页仅一页，草稿与执行收据不随投影删除。

```jsonl
{"jsonrpc":"2.0","id":"x1","method":"feed.open","params":{"cursor":"old"}}
{"jsonrpc":"2.0","id":"x1","error":{"code":-32011,"message":"cursor_expired","data":{"kind":"cursor_expired"}}}
{"jsonrpc":"2.0","id":"x2","method":"snapshot.begin","params":{}}
{"jsonrpc":"2.0","id":"x2","result":{"snapshot_id":"sn1","cursor":"v4","scope_rev":1,"expires_at":"2027-01-01T10:20:00Z"}}
{"jsonrpc":"2.0","id":"x3","method":"snapshot.page","params":{"snapshot_id":"sn1"}}
{"jsonrpc":"2.0","id":"x3","result":{"items":[],"next":null}}
{"jsonrpc":"2.0","id":"x4","method":"feed.open","params":{"cursor":"v4"}}
{"jsonrpc":"2.0","id":"x4","result":{"stream_id":"f4","cursor":"v4"}}
```

## 08　协议冻结前

- 建立机器可读的帧、对象与事件模式。上述示例是语义样本，不代替完整 schema。两端互相读写同一组固定样本，校验空值、未知枚举、表情、中文偏移、超长消息、错误码和时间格式。
- 模拟重放、乱序回执、重复批准、撤权后读取附件、快照分页间权限变化、投影写入中崩溃及回执过期。验证一个 op_id 始终只对应一个已受理意图。
- 在真正开放网络监听前完成引导方案评审、配对攻击面检查、证书轮换与失窃设备撤销测试。不能仅靠局域网、地址或屏幕短码建立信任。
- 测量每秒高频增量、并发附件、低速设备和前后台切换下的内存及电量。根据结果确定时间窗口、页大小和保留期限。
