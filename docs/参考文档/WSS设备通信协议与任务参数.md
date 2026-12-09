# WSS 设备通信协议与任务参数

**v1 · 三端联调规范**　适用于 Kotlin Android 执行端、Go 设备网关和 Java 业务服务。本文定义目标行为，尚未通过三端联调。所有编号、域名、时间及数据均为虚构样例。

## 1. 协议概述

依据《多商户社群运营平台功能实现文档-v1.0》第 9 章、产品需求及[功能清单](多商户社群运营平台功能清单.md)第 20～22 节。本文补齐的字段、错误码、路径和时限作为 v1 联调约定。旧协议仅供[第 16 章迁移对照](#16-旧-tls-协议迁移对照)，不提供 TCP 兼容入口。

- **任务**是 Java 管理的一次业务安排。**动作**是面向一个账号和目标的最小执行单元。**尝试**是 Java 授权的一次执行机会。重传不会增加尝试次数。
- **事件**描述已经观察到的事实，可以独立于动作产生。**结果**必须关联具体动作和尝试。**确认**只证明指定数据已提交。
- 联调先按第 5 章跑通完整报文，再按第 8、9 章替换业务内容。第 13 章规定网关如何把相同对象交给 Java。

## 2. 通信架构

| 边界 | 技术与职责 | 持久化责任 |
|---|---|---|
| Android ↔ Go | OkHttp WebSocket + Kotlinx Serialization 对接 coder/websocket + wsjson，WSS 双向 JSON | Android 保存动作队列、执行标记、未确认上报 Outbox |
| Go ↔ Java | 受鉴权的内部 HTTPS，Go 管理连接、限流、转交和投递反馈 | Go 内存队列可丢弃，不能提前确认业务数据 |
| Java ↔ MySQL | Spring Boot 校验租户、绑定、调度、租约、许可及状态转换 | Java 提交事件、结果、名额变动及后续步骤 |
| Android ↔ 媒体服务 | 独立 HTTPS 传输文件 | 平台保存授权对象及版本，设备校验缓存 |

控制流为 Java 领取接口 → Go → Android。本地落库后 Android 经 Go 申请许可，Java 决定是否放行。回传流为 Android → Go → Java 提交 → Go 确认 → Android 清理 Outbox。网页关闭不影响调度。

## 3. 连接与鉴权

1. 商户管理员生成限时一次性配对码，服务端只存摘要。员工在真机确认企业、账号及商户后，通过 HTTPS `POST /api/v1/devices/pair` 提交字符串字段 `pairCode、corpId、accountId、installationId`。Java 原子消费配对码，拒绝过期、复用和冲突绑定，返回 `deviceId、bindingVersion、deviceToken、expiresAt`。凭证按设备签发，使用 Android Keystore 支持的加密存储保护。
2. 设备连接 `wss://api.example.com/ws/device`，升级请求携带 `Authorization: Bearer <deviceToken>`。校验证书链和主机名，使用 TLS 1.2/1.3。禁止在 URL、消息正文或日志放入凭证。Go 在升级前经 Java 验证，失败返回 HTTP 401 或 403。
3. 升级后 10 秒内只允许首条 HELLO。Go 用验证所得身份比对设备、企业、账号及绑定版本，由 Java 原子分配 epoch。收到 READY 才能上报。每次建连都须完成 SYNC_COMPLETE，即使没有积压。
4. 解绑、换绑、商户停用或凭证失效时撤销领取和许可资格，关闭连接。换绑递增绑定版本，隔离原绑定积压，交原商户核对。凭证到期须重新获取有效凭证，首版通过重新配对恢复，禁止拿失效凭证循环重试。

信任受控 Go 网关，首版取消逐消息 HMAC。TLS 保护各段链路，Java 按服务身份、设备绑定和会话校验每次操作。消息内声明的商户、账号或设备均不能单独授权。

## 4. 统一消息结构

一条 WebSocket 文本消息承载一个 UTF-8 JSON 对象。字段用 lowerCamelCase，枚举区分大小写。拒绝重复键、非法类型、缺失必填项及显式 null。新增可选字段允许忽略，未知版本、消息类型或动作不得执行。破坏性变更提升 v。无自定义长度头，限制按完整消息 UTF-8 字节数计算。

| 字段 | 类型 | 约束 |
|---|---|---|
| v、type | 整数、字符串 | 必填，v 固定 1，type 见第 5 章 |
| messageId | 字符串 | 每条必填，由发送方生成，生产建议 UUID，重传保持原值 |
| deviceId、bindingVersion | 字符串、正整数 | 每条必填，来自配对结果 |
| epoch | 正整数 | HELLO 及 READY 前 ERROR 省略，其余必填。当前传输连接代次 |
| refMessageId | 字符串 | READY、RECEIVED、PERMIT、ACK 必填，ERROR 能识别原消息时必填 |
| taskId | 字符串 | ACTION 必填，业务任务编号，允许一对多动作 |
| actionId、attempt | 字符串、正整数 | ACTION、RECEIVED、START、PERMIT、RESULT 必填，尝试从 1 开始 |
| requestId | 字符串 | 仅内部 HTTPS，标识一次逻辑请求，网络重试不变 |
| issuedAt、expiresAt | 带时区时间字符串 | ACTION 必填，生效区间左闭右开 |
| occurredAt | 带时区时间字符串 | RESULT、EVENT 必填，记录原事实时间，补报不刷新 |

所有业务 ID（含旧 int64 Remote ID）统一传非空字符串。整数限定在 0～9007199254740991，正整数排除 0，三端分别用 Kotlin Long、Go int64、Java long 精确解析。时间用 RFC 3339，精度到毫秒或秒，Java 按 UTC 保存。设备以 READY.serverTime 校准有效期，时钟不可信时停止执行并重连。下文未标“可选”的字段均必填，示例中的其他字段以示例 JSON 类型为准。

## 5. 消息类型

以下是同一次会话的完整报文。数组只用于展示发送顺序，上线时逐对象发送。A 表示 Android，G 表示 Go。

| type | 方向 | 时机与响应 |
|---|---|---|
| HELLO | A → G | 上报版本、企业、账号及已验证能力，等待 READY |
| READY | G → A | 引用 HELLO，下发会话、服务端时间和心跳秒数 |
| HEARTBEAT | A → G | 首次立即发送，此后定时上报，空闲时省略 currentActionId，无业务 ACK |
| SYNC_COMPLETE | A → G | 历史上报已确认，Java 登记后回 ACK，允许领取 |
| ACTION | G → A | 每条一个动作，收到后返回 RECEIVED 或 ERROR |
| RECEIVED | A → G | 引用 ACTION，本地已提交，Go 转交 Java 后才处理 START |
| START | A → G | 请求本次尝试的执行许可，等待 PERMIT |
| PERMIT | G → A | 引用 START，allowed=true 带 permitId、validUntil，false 仅带 code 描述原因 |
| RESULT | A → G | 尝试结果，提交后回 ACK |
| EVENT | A → G | 独立业务事实，提交后回 ACK |
| ACK | G → A | 引用已提交消息，不再回复 ACK |
| ERROR | 双向 | 引用异常消息，携带 code、retryable 和脱敏 message，不回 ACK |

```json
[
  {"v":1,"type":"HELLO","messageId":"m-1","deviceId":"d-02","bindingVersion":3,"appVersion":"1.0.0","corpId":"c-1","accountId":"u-2","capabilities":["SEND_MESSAGE","SEND_TEXT","CAPTURE_TEXT"]},
  {"v":1,"type":"READY","messageId":"m-2","deviceId":"d-02","bindingVersion":3,"epoch":8,"refMessageId":"m-1","serverTime":"2026-12-09T02:05:00Z","heartbeatSeconds":20},
  {"v":1,"type":"HEARTBEAT","messageId":"m-3","deviceId":"d-02","bindingVersion":3,"epoch":8,"loggedIn":true,"locked":false,"busy":false,"paused":false},
  {"v":1,"type":"SYNC_COMPLETE","messageId":"m-4","deviceId":"d-02","bindingVersion":3,"epoch":8},
  {"v":1,"type":"ACK","messageId":"m-5","deviceId":"d-02","bindingVersion":3,"epoch":8,"refMessageId":"m-4"},
  {"v":1,"type":"ACTION","messageId":"m-6","deviceId":"d-02","bindingVersion":3,"epoch":8,"actionId":"a-19","attempt":1,"taskId":"t-7","issuedAt":"2026-12-09T02:05:01Z","expiresAt":"2026-12-09T02:05:55Z","accountId":"u-2","command":"SEND_MESSAGE","params":{"targetId":"g-1","targetType":"GROUP","content":{"kind":"TEXT","text":"联调样例"}}},
  {"v":1,"type":"RECEIVED","messageId":"m-7","deviceId":"d-02","bindingVersion":3,"epoch":8,"refMessageId":"m-6","actionId":"a-19","attempt":1},
  {"v":1,"type":"START","messageId":"m-8","deviceId":"d-02","bindingVersion":3,"epoch":8,"actionId":"a-19","attempt":1},
  {"v":1,"type":"PERMIT","messageId":"m-9","deviceId":"d-02","bindingVersion":3,"epoch":8,"refMessageId":"m-8","actionId":"a-19","attempt":1,"allowed":true,"permitId":"p-1","validUntil":"2026-12-09T02:05:15Z"},
  {"v":1,"type":"RESULT","messageId":"m-10","deviceId":"d-02","bindingVersion":3,"epoch":8,"actionId":"a-19","attempt":1,"permitId":"p-1","executionEpoch":8,"status":"SUCCEEDED","occurredAt":"2026-12-09T02:05:04Z","data":{"sentId":"s-1"}},
  {"v":1,"type":"ACK","messageId":"m-11","deviceId":"d-02","bindingVersion":3,"epoch":8,"refMessageId":"m-10"},
  {"v":1,"type":"EVENT","messageId":"m-12","deviceId":"d-02","bindingVersion":3,"epoch":8,"eventType":"SOURCE_MESSAGE","occurredAt":"2026-12-09T02:05:05Z","data":{"sourceId":"src-1","groupId":"g-2","senderId":"u-9","sourceMessageId":"s-2","content":{"kind":"TEXT","text":"授权测试"}}},
  {"v":1,"type":"ACK","messageId":"m-13","deviceId":"d-02","bindingVersion":3,"epoch":8,"refMessageId":"m-12"}
]
```

以下两个独立分支分别表示 Java 拒绝许可、设备未能保存动作。均不得开始执行。

```json
{"v":1,"type":"PERMIT","messageId":"m-14","deviceId":"d-02","bindingVersion":3,"epoch":8,"refMessageId":"m-8","actionId":"a-19","attempt":1,"allowed":false,"code":"PAUSED"}
```

```json
{"v":1,"type":"ERROR","messageId":"m-15","deviceId":"d-02","bindingVersion":3,"epoch":8,"refMessageId":"m-6","code":"STORAGE_FAILED","retryable":true,"message":"本地存储不可用"}
```

## 6. 心跳与连接管理

| 参数 | 首轮默认值 | 处理 |
|---|---:|---|
| 建连超时 | 15 秒 | 失败进入退避 |
| 业务心跳 | 20 秒 | READY 下发，连续缺失 3 次标离线，停止领取并通知 Java |
| 重连 | 1～30 秒 | 基数 1、2、4、8、16、30 秒，乘 0.8～1.2 随机系数再限制在区间内，稳定 3 个周期后重置 |
| 代理读取超时 | 90 秒 | Go 每 30 秒下行 Ping，持续读取 Pong，避免仅上行时被代理断开 |
| 消息上限 | 512 KiB | 两端限制 524288 字节，Go 显式设置 SetReadLimit，目录分页，媒体走 HTTPS |

HEARTBEAT 四个布尔值分别表示登录、锁屏、忙碌、暂停。执行动作时带 currentActionId，暂停时带 pauseReason 字符串。账号变化立即停止业务并重新核验绑定。Ping/Pong 只检测链路。在线、账号登录和可执行状态分别记录，锁屏、暂停、目标不明或能力缺失均不得执行相关业务。

Java 每次建立新会话递增 epoch，以当前值校验领取和许可。Go 关闭旧连接，旧连接迟到的离线通知须按 epoch 条件更新，不能覆盖新会话。断线后废弃未使用许可，已启动的动作走结果核对。

## 7. 任务生命周期

| Java 状态 | 进入条件 | 后续约束 |
|---|---|---|
| WAITING | 动作已落库 | 到期且设备就绪才发放领取租约，每设备一次一个 |
| DISPATCHED | Go 写出 ACTION | 写出只记投递，租约到期未确认可重投原尝试 |
| RECEIVED | 设备保存成功 | 复核绑定、账号、目标、时限、暂停状态及前序条件后申请 START |
| EXECUTING | Java 事务记录许可 | 表示可能已开始，许可丢失先查记录，禁止盲目再发 |
| SUCCEEDED / FAILED / SKIPPED | 有明确成功、失败或跳过证据 | 成功不再发送，明确无副作用的可恢复失败才允许新尝试 |
| PAUSED | 临时条件不满足 | 恢复时重新核验，过期且未执行转 SKIPPED |
| UNKNOWN | 无法确认操作是否生效 | 保留占位，等待证据或人工核对，禁止自动重做 |

Android 以原子事务保存动作后才回 RECEIVED。按设备串行执行，START 之前完成必要的本机审批。Java 拒绝许可时自行记录暂停、跳过或冲突状态，Android 不执行，未获许可不伪造 RESULT。PERMIT 必须匹配当前连接、START、绑定及尝试，且当前时间早于 validUntil 和 expiresAt 两者。许可仅用于启动一次，设备在调用外部操作前持久化“已开始”。连接在外部操作期间中断不能保证撤销该操作。

RESULT 必带 permitId、executionEpoch（原许可代次）、status 和 data。status 仅用 SUCCEEDED、FAILED、SKIPPED、UNKNOWN。成功时 data 见第 8 章，其他状态带顶层 code，data 可为空对象。已执行后回执迟到仍须收录证据，禁止以过期为由直接重做。Java 按尝试和允许的前置状态更新，乱序的写出或接收通知不得倒退状态。

## 8. 任务参数

ACTION 公共字段见第 4、5 章。accountId 必须匹配当前绑定，command 为下表枚举，params 为对象。表内参数和成功 data 均是可直接代入第 5 章的 JSON 片段。每项要求 HELLO.capabilities 包含同名 command，额外能力见下文。设备能力按机型、系统、企微和执行端版本实测登记，未验证默认关闭。

**所有行共享回执规则**：接收成功回 RECEIVED，许可后以 RESULT 结束，Java 提交后 ACK。表中错误按第 12 章处置。只读操作可在明确失败后由 Java 增加 attempt，写操作必须先确认没有产生副作用。策略或目标不符时停止，结果不明统一 UNKNOWN。

| command | 用途及前置条件 | params | 成功 data | 典型错误 |
|---|---|---|---|---|
| CHECK_DEVICE | 检测本机运行状态，允许暂停时检查 | `{}` | `{"loggedIn":true,"locked":false,"capabilities":["CHECK_DEVICE"]}` | DEVICE_BLOCKED |
| SET_PAUSE | 设置服务端暂停标志，管理动作允许在暂停时执行 | `{"paused":true,"reason":"维护"}` | `{"paused":true}` | POLICY_DENIED |
| DIAGNOSTICS | 仅收集脱敏诊断，须本机逐次批准 | `{"scope":"HEALTH"}` | `{"reportId":"r-1"}` | APPROVAL_DENIED |
| SYNC_CONTACTS | 联系人授权同步 | `{"syncId":"y-0","mode":"FULL"}` | `{"syncId":"y-0","pages":1,"items":1}` | SYNC_INCOMPLETE |
| SYNC_GROUPS | 群目录授权同步 | `{"syncId":"y-1","mode":"FULL"}` | `{"syncId":"y-1","pages":1,"items":1}` | SYNC_INCOMPLETE |
| SYNC_MEMBERS | 指定群成员授权同步 | `{"syncId":"y-2","mode":"FULL","groupId":"g-1"}` | `{"syncId":"y-2","pages":1,"items":1}` | SYNC_INCOMPLETE |
| ACCEPT_FRIEND | 有效且未处理的好友申请，策略允许 | `{"applicationId":"f-1"}` | `{"accepted":true}` | EXPIRED |
| SEND_MESSAGE | 欢迎、跟进、催加或目标群发单，核实唯一会话 | `{"targetType":"GROUP","targetId":"g-1","content":{"kind":"TEXT","text":"联调样例"}}` | `{"sentId":"s-1"}` | TARGET_UNCLEAR |
| INVITE_MEMBER | 群有效、客户未入群，Java 已预占名额 | `{"groupId":"g-1","contactId":"u-7","invitationId":"i-1","reservationId":"b-1"}` | `{"invitationSent":true}` | GROUP_FULL |
| CHECK_MEMBERSHIP | 入群确认或催加前复核 | `{"groupId":"g-1","contactId":"u-7","invitationId":"i-1"}` | `{"joined":true}` | TARGET_UNCLEAR |
| FORWARD_MESSAGE | 原消息可访问且允许转发 | `{"sourceMessageId":"s-2","sourceGroupId":"g-2","targetType":"GROUP","targetId":"g-1"}` | `{"sentId":"s-3"}` | SOURCE_MISSING |
| UPLOAD_MEDIA | 授权本地素材已就绪 | `{"localRef":"l-1","objectId":"o-1","version":1}` | `{"objectId":"o-1","version":1,"verified":true}` | MEDIA_INVALID |
| DOWNLOAD_MEDIA | 素材版本已授权 | `{"objectId":"o-1","version":1}` | `{"objectId":"o-1","version":1,"verified":true}` | MEDIA_INVALID |

### 8.1 字段与条件

| 字段 | 类型及取值 | 附加约束 |
|---|---|---|
| paused、reason | 布尔、非空字符串 | 暂停仅限制业务动作，CHECK_DEVICE 和 SET_PAUSE 仍须正常领取和申请许可。Java 先更新服务端暂停状态，再同步设备。解除服务端暂停不能解除手机本地暂停，成功 data.paused 返回综合状态 |
| scope | 字符串 HEALTH | 仅健康摘要，拒绝或审批超时在 START 前回 ERROR，Java 记录跳过 |
| syncId、mode、cursor | 字符串，mode 为 FULL / DELTA | DELTA 必带上次提交的 cursor，FULL 省略。成员同步须有 groupId。pages、items 为非负整数 |
| applicationId | 字符串 | 标识一次申请，关系已成立跳过，后续规则按关系事件去重 |
| targetType、targetId | CONTACT / GROUP、字符串 | 按账号下稳定编号寻址，禁止按显示名称猜测。sourceGroupId 与 sourceMessageId 共同定位原消息 |
| groupId、contactId | 字符串 | 复核群和客户身份。joined=false 仅表示已核实不在群内，无法判断回 UNKNOWN |
| invitationId、reservationId | 字符串 | 前者关联邀请及核对，后者关联名额。再邀沿用原占位，催加的 SEND_MESSAGE 在 params 中额外带 invitationId、groupId，再邀复用 INVITE_MEMBER 的字段 |
| localRef、objectId、version | 本地引用字符串、对象编号字符串、正整数 | 引用限当前授权对象，禁止任意文件路径。上传由平台预分配对象版本 |

成功 data 的布尔字段必须来自核实结果。sentId 为可追踪的发送证据编号，reportId 为授权诊断摘要编号。无可靠证据时不能编造成功编号。好友申请通过和邀请发出均不等于后续关系已成立。

### 8.2 内容对象

发送要求能力 `SEND_<kind>`，采集要求 `CAPTURE_<kind>`，例如 SEND_VOICE。转发另需 FORWARD_MESSAGE 和对应类型发送能力。每个 content 只描述一项，组合素材由 Java 按快照顺序拆成动作，必需素材缺失时阻止整条内容自动发送。

| kind | 必填字段 | 语义 |
|---|---|---|
| TEXT | text 非空字符串 | 文本正文 |
| IMAGE、VOICE、VIDEO、FILE | objectId 字符串、version 正整数 | 已校验的素材版本，VOICE 必须验证为原生语音 |
| LINK | url、title 字符串 | 已批准域名的 HTTPS 链接及标题 |
| CARD | cardId 字符串、version 正整数 | 已授权卡片快照 |

```json
{"targetType":"CONTACT","targetId":"u-7","content":{"kind":"VOICE","objectId":"o-1","version":1}}
```

## 9. 业务事件上报

EVENT 的 eventType 取下表值，data 按行构造。样例字段均必填。Java 按绑定确定企业和账号，按原始事实去重。来源停用、跨商户、成员不明、设备自身发送回流均不得触发新的发单动作。

| eventType | data 样例 | 处理 |
|---|---|---|
| FRIEND_REQUEST | `{"applicationId":"f-1","contactId":"u-7"}` | 申请进入待处理队列 |
| FRIEND_CHANGED | `{"relationId":"rel-1","contactId":"u-7","state":"ADDED","origin":"LOCAL"}` | state 为 ADDED / REMOVED，origin 为 LOCAL / OTHER_DEVICE / OUTBOUND，按关系变更去重 |
| MEMBER_CHANGED | `{"groupId":"g-1","contactId":"u-7","state":"JOINED","invitationId":"i-1"}` | JOINED / LEFT，无关联邀请时省略 invitationId。入群核销一次，退群单独记录 |
| SOURCE_MESSAGE | `{"sourceId":"src-1","groupId":"g-2","senderId":"u-9","sourceMessageId":"s-2","content":{"kind":"TEXT","text":"授权测试"}}` | 仅限有效的授权来源与成员，按账号、群及原消息编号去重 |
| DIRECTORY_PAGE | `{"syncId":"y-1","kind":"GROUPS","index":0,"last":true,"nextCursor":"cur-1","items":[{"groupId":"g-1","name":"测试群","memberCount":8,"inGroup":true}]}` | 按 syncId、index 暂存，核对完成后发布 |
| DEVICE_STATE | `{"loggedIn":true,"locked":false,"busy":false,"paused":true,"pauseReason":"本地暂停"}` | 状态变化立即上报，字段同心跳，补报历史状态不覆盖新状态 |
| MEDIA_READY | `{"objectId":"o-1","version":1,"direction":"UPLOAD","verified":true}` | UPLOAD / DOWNLOAD，校验成功后通知素材可用，仍需 RESULT 结束对应动作 |

目录 kind 为 CONTACTS、GROUPS、MEMBERS，分别对应同后缀同步命令。index 从 0 连续递增，last 为布尔值，末页必带 nextCursor，空结果发一条空末页。联系人项含 contactId、name 字符串，群项见表，成员项含 groupId、contactId、name 字符串。增量删除项仅带对应身份字段及 `deleted=true`。设备收到所有页 ACK 后才上报成功 RESULT。Java 核对页数、总项数和唯一末页后推进游标，缺页不清空旧目录。失败重开同步使用新 syncId。

## 10. 媒体传输

0. 受指派上传由 Java 预分配对象。独立采集上传先凭设备身份向 HTTPS `POST /api/v1/media/objects` 提交 sourceId、sourceMessageId 和从 0 起的整数 index。平台校验来源授权，按绑定与这三个字段幂等返回 objectId、version。
1. Android 使用设备凭证向平台 HTTPS `POST /api/v1/media/tickets` 申请授权，提交 objectId、version、direction。上传另带 size（非负字节整数）、sha256（64 位小写十六进制）和 mimeType（字符串）。平台核实绑定、对象、方向、额度和动作或来源授权。
2. 返回 ticketId、url、expiresAt、size、sha256、mimeType。仅允许指定 HTTPS 媒体域名和当前对象版本，禁止跨域重定向或把设备凭证发往对象存储。票据到期重新申请，日志隐藏授权 URL。
3. 上传按授权 PUT 文件，再向平台 `POST /api/v1/media/complete` 提交 ticketId，平台校验长度和整文件摘要，返回 objectId、version、verified。重复提交返回原结果。下载使用 GET，写临时文件并校验后原子替换。校验失败清理临时数据，禁止发布素材。
4. 成功发送 MEDIA_READY，受指派的传输另回 RESULT。采集素材先完成授权上传，再发送含对象引用的 SOURCE_MESSAGE。WSS 不传 Base64 文件、凭证或绝对路径。

## 11. 消息可靠性

- **下发去重**。Android 按绑定、actionId、attempt 唯一保存。重复 ACTION 引用本次投递回 RECEIVED，已有结果则补报原结果，已开始的操作不再启动。相同键不同业务内容报 ID_CONFLICT。租约过期只允许重新领取未获许可的尝试。
- **上行确认**。EVENT、RESULT 与本地进度在同一事务写入 Outbox。仅匹配当前绑定及 refMessageId 的 ACK 可清理记录。10 秒未确认按第 6 章退避重发。Java 以商户、设备、messageId 唯一保存，核对原绑定和业务内容，重复返回原提交结论，不重复计数或生成步骤。
- **跨连接补报**。READY 后使用新 epoch 发送原 messageId、occurredAt、executionEpoch 及原业务内容。内容比较排除传输 epoch，按解析后字段和值比较，忽略对象键序，保留数组顺序。Java 校验历史许可和原绑定，允许新会话上报旧尝试证据，不允许旧会话执行。重复 ACK 可换新信封编号，refMessageId 不变。
- **恢复顺序**。先核对本地已开始记录，无可靠证据生成 UNKNOWN。按产生顺序补报积压，最后发送 SYNC_COMPLETE，丢 ACK 则同号重发。Java 按当前 epoch 幂等登记，Go 等确认写出后再领取，设备在收到该 ACK 前不得执行新动作。未启动动作由 Java 核对后重投，不复用旧许可。永久冲突隔离并告警，未核对前冻结相关动作。
- **控制消息**。RECEIVED、START 依赖同一连接顺序转交。START 超时重发同一编号，Java 按尝试查询已有许可，不能生成第二份执行机会。无法确认许可是否使用时进入待核对。网关写队列按设备有界排队，拥塞时停止领取，断开后依靠持久化恢复。

## 12. 错误码

ERROR.retryable 只表示可重试本次通信或只读请求，不能据此重新执行有副作用的业务。PERMIT 拒绝和非成功 RESULT 复用下表 code。

| code | 场景 | retryable 与处置 |
|---|---|---|
| AUTH_FAILED、BINDING_INVALID | 凭证无效、账号换绑 | false，停止连接，重新授权 |
| STALE_EPOCH、OFFLINE | 旧连接、心跳超时 | false，关闭原连接，有效设备重新建连 |
| BAD_MESSAGE、UNSUPPORTED_VERSION、TOO_LARGE | 格式、版本、大小错误 | false，修正协议，过大关闭码 1009 |
| ID_CONFLICT、PERMIT_INVALID | 同号不同内容、许可不匹配 | false，冻结核对 |
| PAUSED、DEVICE_BLOCKED、TARGET_UNCLEAR | 暂停、设备受阻、身份歧义 | false，条件恢复后由 Java 复核 |
| EXPIRED、ALREADY_DONE | 已过期、已完成 | false，未执行项跳过 |
| POLICY_DENIED、APPROVAL_DENIED、UNSUPPORTED_CAPABILITY | 策略、本机审批或能力不符 | false，记录原因，禁止自动绕过 |
| GROUP_FULL、SOURCE_MISSING、MEDIA_INVALID | 群满、原消息或素材不可用 | false，重新选群或补齐资源后再调度 |
| STORAGE_FAILED、SYNC_INCOMPLETE | 本地写入失败、目录缺页 | true，恢复存储或补页后重试 |
| BACKEND_UNAVAILABLE、RATE_LIMITED | 内部超时或限流 | true，沿用原编号退避，许可先查记录 |
| EXECUTION_FAILED、RESULT_UNKNOWN | 明确失败、结果未明 | false，前者按证据决定新尝试，后者待核对 |

无法解析原消息时省略 refMessageId。无法确定设备身份或版本时直接拒绝握手或关闭连接，不构造虚假身份。ERROR 不替代已开始动作的最终 RESULT。


## 13. Go 与 Java 内部接口

仅内网 HTTPS，双向 TLS 校验网关服务身份，Java 限定可调用路径。以下均为 POST，前缀 `/internal/v1`。Content-Type 为 application/json，统一请求体含 requestId、deviceId、bindingVersion、epoch、payload。验证凭证时只传 requestId 和 payload，通过 Authorization 头转交设备 Bearer 凭证。开会话时省略 epoch。其余接口从可信会话填入公共字段，payload.message 为第 5 章完整对象，内外身份必须一致。

| 路径 | payload 字段 | 成功响应 data |
|---|---|---|
| /devices/verify | 空对象 | deviceId、bindingVersion、corpId、accountId、expiresAt、短时一次性 verificationId |
| /sessions/open | verificationId、message=HELLO | epoch、serverTime、heartbeatSeconds |
| /sessions/heartbeat | message=HEARTBEAT | online 布尔值 |
| /sessions/sync-complete | message=SYNC_COMPLETE | ackMessageId 为原消息编号 |
| /sessions/close | reason 字符串 | closed 布尔值，旧代次不影响当前连接 |
| /actions/claim | 空对象 | available 布尔值，为 true 时带 leaseId、leaseUntil 和完整 ACTION 对象 message |
| /actions/dispatched | leaseId、actionId、attempt、messageId | recorded 布尔值，只记录写出 |
| /actions/received | leaseId、message=RECEIVED | recorded 布尔值，已提交才能继续 |
| /actions/permit | message=START、leaseId | allowed，允许时带 permitId、validUntil，拒绝时带 code |
| /actions/permit-status | actionId、attempt、startMessageId | found 布尔值，为 true 时附原许可决定 |
| /events | message=EVENT | ackMessageId |
| /results | message=RESULT | ackMessageId |
| /actions/error | message=ERROR、actionId、attempt | recorded 布尔值，按引用找到原投递 |

Go 保存领取租约与 ACTION 的对应关系，内部 leaseId 为字符串，leaseUntil 为到期时间。Java 在许可事务中锁定尝试并复核当前会话、有效租约、绑定、暂停、账号、目标、占位和时限。许可查询未找到时仅允许以原 requestId 重试原申请，已过期或跨代次不得复用。Java 用持久化消息编号返回 ackMessageId，Go 将其映射到 ACK.refMessageId。

**结果提交请求和响应**（对应第 5 章 m-10）

```json
{
  "requestId": "req-10",
  "deviceId": "d-02",
  "bindingVersion": 3,
  "epoch": 8,
  "payload": {
    "message": {
      "v": 1,
      "type": "RESULT",
      "messageId": "m-10",
      "deviceId": "d-02",
      "bindingVersion": 3,
      "epoch": 8,
      "actionId": "a-19",
      "attempt": 1,
      "permitId": "p-1",
      "executionEpoch": 8,
      "status": "SUCCEEDED",
      "occurredAt": "2026-12-09T02:05:04Z",
      "data": {
        "sentId": "s-1"
      }
    }
  }
}
```

```json
{"requestId":"req-10","data":{"ackMessageId":"m-10"}}
```

HTTP 200 表示接口请求处理完毕，许可仍须检查 allowed。错误响应如 HTTP 409：

```json
{"requestId":"req-11","code":"STALE_EPOCH","retryable":false,"message":"连接已更替"}
```

400 参数、401 服务或设备凭证、403 绑定或策略、409 状态冲突、429 限流、503 暂不可用。Go 同一逻辑调用超时沿用 requestId，Java 按服务、路径和 requestId 核对入参并幂等返回。跨连接补报用新 requestId 和原 messageId。幂等命中也须先核实当前权限。事件入库、结果登记、名额结算和后续动作创建按业务关联在同一事务提交，回滚或超时不发 ACK。外部网络调用放在事务之外。

领取由 Go 在同步完成、心跳可执行或上次动作结束时触发。空闲时每 5 秒检查一次，同设备禁止并发领取。租约初值 30 秒，未获许可且租约失效时重投原尝试并绑定新租约。重投可换 messageId 和 epoch，业务参数及原时限不变。新 START 必须关联当前租约，已开始的动作不得再次申请执行。

## 14. 安全与运维

- 每次访问校验租户、设备、账号、目标、素材及来源归属，停用立即阻断新领取和许可。禁止日志记录配对码、凭证、正文、授权链接及原始联系人资料。诊断仅在本机批准后提供脱敏摘要。
- 按商户及设备限制连接、消息速率、领取量和队列深度，握手另按来源限流。超限返回 RATE_LIMITED，避免无限缓存。代理转发 Upgrade 和 Connection，保持下行 Ping。
- 观测在线数、可执行数、断线原因、积压量与最老等待时间、确认延迟、未知结果、同号冲突和许可拒绝。告警按租户隔离，排查使用 requestId、messageId、actionId、attempt 和 epoch。升级先停止领取，排空写队列，重连按第 11 章恢复。

## 15. 完整通信示例与验收

第 5 章 m-1～m-13 可用作正常会话联调数据。假定素材与身份已核验，Java 先建立 epoch=8，收到 m-4 后开放领取。m-6 写出只记 DISPATCHED，m-7 落库后处理 m-8，m-9 仅允许 a-19 的第一次尝试。m-10 通过第 13 章请求提交，m-11 清理本地结果。m-12 是独立来源事件，m-13 仅确认该事件。

**故障分支**：假设 m-10 已提交但 m-11 丢失，网关重启后设备在新连接完成 HELLO、READY 和首次心跳，再发送：

```json
{"v":1,"type":"RESULT","messageId":"m-10","deviceId":"d-02","bindingVersion":3,"epoch":9,"actionId":"a-19","attempt":1,"permitId":"p-1","executionEpoch":8,"status":"SUCCEEDED","occurredAt":"2026-12-09T02:05:04Z","data":{"sentId":"s-1"}}
```

```json
{"v":1,"type":"ACK","messageId":"m-21","deviceId":"d-02","bindingVersion":3,"epoch":9,"refMessageId":"m-10"}
```

核对只有一条结果、一次业务变更。设备清理原记录，发送新 SYNC_COMPLETE 并等待 ACK。若断网发生在实际发送之后且无成功证据，则改走 UNKNOWN 和 RESULT_UNKNOWN，禁止自动重发。下表为《功能实现文档》验收场景的协议检查点，均待联调。

| 编号 | 测试操作 | 通过条件 |
|---|---|---|
| A01 | 跨商户查询、领取或读取素材，停用成员 | 拒绝且不泄露其他商户信息，旧成员会话失效，审计可追查 |
| A02 | 关闭网页，七步规则首次邀请后入群 | 欢迎、语音、邀请及普通跟进按序，第 5、7 步跳过，第 6 步继续，记录实际时间 |
| A03 | 两名客户争最后一个名额，再停用替补群 | 仅一次有效预占，另一人替补或暂停，明确失败释放，未知保留，再邀不重复预占 |
| A04 | 指定成员与非指定成员发言，重传并模拟回流 | 仅指定成员产生两条目标明细，重复事件及回流均不增加实发数 |
| A05 | 修改未应用方案再应用，定时任务重复提交 | 配置版本按生效边界切换，任务只创建一次且到期由指定设备执行 |
| A06 | 发送后断网、提交后丢 ACK、网关重启、重复 ACTION、旧连接申请许可 | 仅补报，无重复发送，旧代次失效，未知待核对，同号异内容报警 |
| A07 | 同名群和成员、锁屏、换号、单机离线 | 仅受影响动作暂停，其他设备继续，恢复后只处理仍有效且未完成的动作 |

另测 524288 与 524289 字节边界、缺页、许可响应丢失、审批拒绝、过期凭证、摘要不符及同一消息跨绑定补报。核对 Android 本地队列、Go 投递记录、Java 事务和真机实际结果。

## 16. 旧 TLS 协议迁移对照

| 旧 command | 旧 type | v1 映射与限制 |
|---|---:|---|
| ping | 5000 | CHECK_DEVICE，区分业务健康与 WebSocket Ping |
| send_text | 3002 | SEND_MESSAGE，conversationId 映射已核验 targetId，text 放入 content |
| forward_message | 3002 | FORWARD_MESSAGE，原业务 messageId 改为 sourceMessageId，补齐来源群 |
| sync_contacts | 2993 | SYNC_CONTACTS + DIRECTORY_PAGE，群和成员分别用 SYNC_GROUPS、SYNC_MEMBERS |
| group_action | 3009 | 邀请和入群核实分别定义。旧改名、置顶、屏蔽、折叠不纳入首版，旧未实现枚举不能直接启用 |
| upload_media | 4001 | UPLOAD_MEDIA + HTTPS + MEDIA_READY，以授权 localRef 替代 path |
| download_media | 4001 | DOWNLOAD_MEDIA + HTTPS，按对象版本取票，校验后上报 RESULT |
| device_action | 3020 | COLLECT_DIAGNOSTICS 映射 DIAGNOSTICS，保留本机审批，OPEN_APP_SETTINGS 仅本机操作 |
| update_rules | 5002 | 由 Java 管理规则版本和调度，不保留全量覆盖手机自动回复规则的远程命令 |

旧 Envelope.id 转字符串 messageId，refMessageId 保留引用语义。旧 taskId 不再兼任消息和执行编号，由 Java 分配 taskId、actionId、attempt。毫秒时间戳改为带时区时间。移除长度头、writeUTF、逐帧 accessToken、HMAC 包装、sequence 和 nonce，改用第 3、7、11 章的身份、时限及许可约束。

旧 1001 对应业务心跳，1002 按方向拆分为 RECEIVED 和 ACK。Accepted 不能直接视为已持久化，Rejected 按阶段转 ERROR 或失败结果，PendingApproval 保留为本地审批中状态。1122 转关联尝试的 RESULT，无法关联的本机结果不得冒充任务结果。1113、1120 分别按事实映射到目录或关系事件、来源消息事件。1003、1018 由 ERROR、握手拒绝及 READY 覆盖。5001 审计留在受控审计系统，不默认上传原始日志。
