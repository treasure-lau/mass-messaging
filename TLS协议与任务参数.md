# TLS 协议与任务参数说明

本文恢复自本次会话此前对 Android 客户端与 Python 参考服务端的代码核对记录，用于服务端对接和任务参数查询。恢复时未重新验证当前全部业务代码；后续代码若有变更，应同步更新本文。

“下发”指 TLS 服务器向 Android 发送命令；“上报”指 Android 向 TLS 服务器发送 ACK、任务结果或事件。

## 1. 连接方式

- 原生 TCP + TLS 长连接，不是 HTTPS REST，也不是 WebSocket。
- Android 使用 TLS 1.2/1.3，校验系统证书链、主机名和服务器叶子证书 SHA-256 指纹。
- 配置项：服务器主机名、TCP 端口、证书 SHA-256 指纹、Access Token/HMAC 密钥。
- 连接超时默认 15 秒，读取超时 35 秒；读取超时后客户端发送心跳，连接失败后循环等待 5 秒再尝试。
- 指纹是叶子证书 DER 编码的 SHA-256，64 位十六进制；证书更新后须同步更新指纹。

## 2. 二进制封装

### 2.1 外层帧

```text
4 字节大端 body 长度 N + N 字节 Envelope body
```

接收长度必须在 1 到 4 MiB 之间，长度不包含自身的 4 字节。

### 2.2 Envelope body 字段顺序

所有定长整数使用大端序。

| 顺序 | 字段 | 编码 | 说明 |
| --- | --- | --- | --- |
| 1 | version | int32 | 当前固定为 1 |
| 2 | id | int64 | 此条消息的 ID |
| 3 | accessToken | Java DataOutputStream.writeUTF | 两字节长度前缀 + Modified UTF-8 字符串 |
| 4 | type | int32 | 消息类型 |
| 5 | refMessageId | int64 | ACK 或心跳响应引用的消息 ID，默认 0 |
| 6 | deviceId | int64 | 当前客户端默认 0 |
| 7 | payloadLength | int32 | payload 字节数 |
| 8 | payload | bytes | 命令、回执或事件内容 |

参考 Python 服务端对 token 使用普通 UTF-8，而 Java 使用 Modified UTF-8。使用 ASCII token 时两者兼容，建议对接保持 ASCII 随机 token。

### 2.3 HMAC payload

服务器下发的业务命令、客户端通过 outbox 上报的业务事件使用：

```text
64 字节小写十六进制 HMAC-SHA256 + 1 字节 LF（0x0A）+ 原始 JSON UTF-8 字节
```

HMAC 密钥为 Access Token 的 UTF-8 字节，签名内容是 LF 后面的原始 JSON 字节。必须对实际发送的字节签名，接收后不能先重新序列化 JSON 再验签。

客户端命令验签入口限制整个签名 packet 不超过 512 KiB。代码要求密钥至少 16 个字符；部署时建议使用至少 32 字节随机秘密生成的 ASCII token。

心跳及 ACK 不使用上述 HMAC JSON 格式。客户端任务 ACK payload 是纯 UTF-8 文本。

## 3. type 对照表

| type | 名称/用途 | 说明 |
| ---: | --- | --- |
| 1001 | HEARTBEAT | 双向心跳 |
| 1002 | ACK | 双向确认 |
| 1003 | ERROR | enum 已定义，接收循环无专门处理分支 |
| 1018 | AUTH_RESULT | enum 已定义，接收循环无专门处理分支 |
| 1113 | CONTACT_EVENT | 联系人事件 |
| 1120 | MESSAGE_EVENT | 消息事件 |
| 1122 | TASK_RESULT | Hook 任务结果 |
| 2993 | CONTACT_SYNC | 同步联系人命令 |
| 3002 | SEND_TEXT | 发送文本/转发消息命令 |
| 3009 | GROUP_ACTION | 会话/群操作命令 |
| 3020 | DEVICE_ACTION_REQUEST | 本机设备操作命令 |
| 4001 | MEDIA_UPLOAD_REQUEST | 媒体命令及媒体上传分块 |
| 5000 | ping 命令 | 参考服务端使用，Android enum 未定义 |
| 5001 | AUDIT_EVENT | enum 已定义，不代表所有本地审计都会通过 TLS 上报 |
| 5002 | update_rules 命令 | 参考服务端使用，Android enum 未定义 |

Android 将未知 type 映射为 UNKNOWN。接收循环对非 HEARTBEAT、非 ACK 消息验签后，按 JSON 的 `command` 解析，不是严格按 type 分发。服务端应仍遵循上述映射，不能把这种实现行为当作任意 type 均受支持的协议保证。

## 4. 所有任务通用请求字段

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| taskId | int64 | 是 | 业务任务 ID，用于关联任务结果 |
| command | string | 是 | 命令名，大小写按本文示例 |
| issuedAt | int64 | 是 | 签发时间，Unix 毫秒 |
| expiresAt | int64 | 是 | 过期时间，Unix 毫秒 |
| sequence | int64 | 是 | 用于重放防护的序号 |
| nonce | string | 是 | 用于重放防护的随机字符串 |

参考服务端：`expiresAt=issuedAt+300000`，每个连接的 sequence 从 1 开始递增，nonce 用随机 URL-safe 字符串。客户端另外经过 ReplayGuard 校验。重连时服务端序号重置与客户端防重放状态是否兼容，仍需结合实际 ReplayGuard 实现和设备联调确认。

Envelope `id` 与 JSON `taskId` 是两个层级的关联键。参考服务端将二者设置为同值；客户端接收 ACK 时引用 envelope id，最终任务结果则使用 JSON taskId。

以下各任务示例省略 issuedAt、expiresAt、sequence、nonce；实际发送必须补齐并签名。

## 5. 每个任务的请求与接收参数

### 5.1 ping：检测 Hook 状态

下发 type：5000。

```json
{"taskId":123,"command":"ping"}
```

无额外参数。远程控制开启后允许执行，调用 Hook ping。

回传：先 ACK 分发结果；Hook 就绪时通常上报：

```json
{"taskId":123,"success":true,"code":0,"message":"hook-ready"}
```

### 5.2 send_text：发送文本

下发 type：3002。

```json
{"taskId":123,"command":"send_text","conversationId":456,"text":"你好"}
```

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| conversationId | int64 | 是 | 目标会话 Remote ID |
| text | string | 是 | 要发送的文本 |

回传：ACK + 异步 TASK_RESULT。ACK Accepted 仅表示已提交，不代表消息已发送成功。Hook 拒绝发送时可能返回 code=-1；其他结果取决于企业微信回调。

### 5.3 forward_message：转发消息

下发 type：3002。

```json
{"taskId":123,"command":"forward_message","messageId":789,"conversationId":456}
```

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| messageId | int64 | 是 | 原消息 Remote ID |
| conversationId | int64 | 是 | 目标会话 Remote ID |

回传：ACK + 异步 TASK_RESULT。选取消息失败、转发被拒绝或调用异常会通过结果上报，不能只依赖 ACK 判断成功。

### 5.4 sync_contacts：同步联系人

下发 type：2993。

```json
{"taskId":123,"command":"sync_contacts"}
```

无额外参数。需要开启联系人同步策略。

回传：ACK、联系人事件和 TASK_RESULT。成功结果 message 类似 `contacts=数量`，失败可能是 `contact sync failed`。

Hook 生成的联系人业务数据结构：

```json
{"items":[{"remoteId":12345,"name":"联系人","avatar":"头像地址","corpId":67890}]}
```

该同步获取的是联系人，不是群列表；事件最终外层结构以事件桥接代码为准，不能直接把上述对象当作完整 TLS envelope。

### 5.5 group_action：会话/群管理

下发 type：3009。需要开启群管理策略。

```json
{"taskId":123,"command":"group_action","action":"RENAME","conversationId":456,"members":[],"text":"新名称"}
```

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| action | string | 是 | 操作枚举，见下表 |
| conversationId | int64 | 是 | 目标会话 Remote ID |
| members | int64[] | 否 | 默认空数组；当前已实现的四种操作不使用此字段 |
| text | string | 按操作需要 | 缺省为空；改名时是名称，开关操作时是字符串 true/false |

| action | 含义 | 当前是否执行 |
| --- | --- | --- |
| RENAME | 修改会话名称 | 是，名称不能为空且最多 64 字符 |
| SET_TOP | 设置/取消置顶 | 是，text 必须是小写字符串 `"true"` 或 `"false"` |
| SET_SHIELD | 设置/取消屏蔽 | 是，同上 |
| SET_FOLD | 设置/取消折叠 | 是，同上 |
| CREATE | 建群 | 仅定义枚举，dispatcher 拒绝 |
| ADD_MEMBERS | 添加成员 | 仅定义枚举，dispatcher 拒绝 |
| REMOVE_MEMBERS | 移除成员 | 仅定义枚举，dispatcher 拒绝 |
| ANNOUNCEMENT | 群公告 | 仅定义枚举，dispatcher 拒绝 |
| EXIT | 退出群聊 | 仅定义枚举，dispatcher 拒绝 |

回传：已实现操作为 ACK + 异步 TASK_RESULT。找不到会话时，结果可能为 `success=false, code=-404, message="conversation not found"`。未接通的 action 返回 Rejected ACK。

**此命令不包含获取群列表功能。此前核对的当前项目没有完整群列表查询任务。JADX APK 中出现的 GetConversationList 接口线索不等于本项目已实现该功能。**

### 5.6 upload_media：上传沙箱媒体文件

下发 type：4001。

```json
{"taskId":123,"command":"upload_media","path":"media/export.bin"}
```

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| path | string | 是 | 应用沙箱允许范围内的相对文件路径 |

需要开启媒体传输策略。客户端解析文件后把分块写入 outbox，通过 TLS 逐块上报。默认原始分块为 256 KiB，chunker 可配置范围为 64 KiB–1 MiB。

回传：ACK + 多条 type=4001 媒体分块事件；此分发路径没有专门调用 HookResultReceiver 生成 TASK_RESULT。

分块 JSON（实际 payload 有 HMAC 包装）：

```json
{"taskId":123,"objectId":"abc","index":0,"size":600000,"fileSha256":"整文件SHA256","chunkSha256":"当前分块SHA256","data":"Base64分块"}
```

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| taskId | int64 | 原任务 ID |
| objectId | string | 媒体对象标识 |
| index | int32 | 分块序号，从 0 开始 |
| size | int64 | 整个文件大小，字节 |
| fileSha256 | string | 整文件 SHA-256 |
| chunkSha256 | string | 当前分块 SHA-256 |
| data | string | 当前分块 Base64 |

没有单独的 totalChunks 或最后分块标志字段。服务端需按 objectId、index 重组，通过累计字节数和 size 判断完整性，并验证分块及整文件 SHA-256。

### 5.7 download_media：下载媒体

下发 type：4001。

```json
{"taskId":123,"command":"download_media","url":"https://example.com/object/abc","objectId":"abc","sha256":"预期文件SHA256"}
```

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| url | string | 是 | 下载 URL，须通过下载器安全校验 |
| objectId | string | 是 | 媒体对象标识 |
| sha256 | string | 是 | 预期文件 SHA-256 |

需要开启媒体传输策略。dispatcher 将当前 TLS 配置的 host 作为 allowedMediaHost 传入下载器，因此不要默认任意媒体域名均可访问。

下载走独立 HTTP GET，控制连接承载命令。当前 dispatcher 同步执行下载，成功或异常通过 Accepted/Rejected ACK 表达；未见该路径专门产生 TASK_RESULT，也未见通过 ACK 回传文件路径。

### 5.8 device_action：需要本机审批的设备操作

下发 type：3020。

```json
{"taskId":123,"command":"device_action","action":"COLLECT_DIAGNOSTICS"}
```

| action | 含义 |
| --- | --- |
| OPEN_APP_SETTINGS | 打开应用设置 |
| COLLECT_DIAGNOSTICS | 收集诊断信息 |

action 必填，大小写必须匹配枚举。远程请求进入本机审批队列，回传 PendingApproval ACK；用户在设备上批准后执行。现有审批执行路径更新本地状态和审计，没有专门的最终 TLS 执行结果通知，不能一直等待 TASK_RESULT 判断审批完成。

### 5.9 update_rules：全量替换自动回复规则

下发 type：5002。需要开启自动化策略。

```json
{"taskId":123,"command":"update_rules","rules":[{"id":1,"enabled":true,"conversationId":0,"keyword":"你好","replyText":"您好","cooldownSeconds":60}]}
```

rules 必填，为对象数组，每项：

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| id | int64 | 是 | 规则 ID |
| enabled | boolean | 是 | 是否启用 |
| conversationId | int64 | 是 | 匹配会话 ID，0 表示所有会话 |
| keyword | string | 是 | 关键词，最多 256 字符 |
| replyText | string | 是 | 回复文本，最多 4096 字符 |
| cooldownSeconds | int64 | 否 | 默认 60 秒，至少 10 秒 |

最多 100 条规则；以事务全量替换已有规则。空数组表示清空规则。

回传：Accepted/Rejected ACK；更新规则本身未专门产生 TASK_RESULT。后续触发自动回复还依赖消息内容采集开启；关键词匹配忽略大小写，按规则 ID 顺序命中第一条符合条件的规则后停止。

## 6. 回执及结果格式

### 6.1 命令 ACK：type=1002

```text
Envelope.refMessageId = 原服务器命令 Envelope.id
Envelope.payload = UTF-8 纯文本
```

payload 示例：

```text
Accepted
Rejected(reason=contact sync disabled)
PendingApproval(reason=device action requires confirmation)
```

该格式来自 DispatchResult.toString()，不是 JSON，也没有 HMAC 包装。ACK payload 中没有 taskId，必须按 refMessageId 找回原任务。

- Accepted：分发入口成功。异步 Hook 操作仍须等待 TASK_RESULT。
- Rejected：策略拒绝或 dispatcher 同步执行失败。
- PendingApproval：已请求本机审批，尚未执行。

非法枚举、缺字段、HMAC 验证失败、重放校验失败等分发前异常可能造成连接退出并记录本地 transport 审计，不保证返回 Rejected ACK。

### 6.2 TASK_RESULT：type=1122

payload 为 HMAC 签名的 JSON：

```json
{"taskId":123,"success":true,"code":0,"message":"hook-ready"}
```

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| taskId | int64 | 业务任务 ID |
| success | boolean | Hook 执行成功标志 |
| code | int32 | 执行返回码，含义依具体操作 |
| message | string | 结果说明；代码最多保留 16×1024 个 Kotlin 字符 |

常见 Hook 结果：0 为常见成功码，-404 为会话未找到，-500 为 Hook 执行异常；转发等操作还使用其他负数错误码。不能把所有错误解释为同一种原因。

此通道不是所有任务统一的最终回执，见各任务章节。session 注册、手动操作、自动回复等也可能产生 Hook 结果，服务端应根据 taskId 关联，不应假定每条 TASK_RESULT 都对应刚下发的远程任务。

### 6.3 客户端事件确认及重发

服务端接收客户端 outbox 上报后，应发送：

```text
type = 1002
refMessageId = 收到的客户端 Envelope.id
payload = 空字节（参考服务端行为）
```

客户端据此确认本地记录。连接建立后会重置 inflight 状态并重发未确认记录；服务端应按客户端消息 ID 做幂等处理。

参考服务端仅打印事件后 ACK。生产服务端应先持久化再 ACK，否则故障可能丢失已确认事件。

### 6.4 心跳：type=1001

- refMessageId=0：心跳请求。
- 响应沿用 type=1001，refMessageId 设置为请求消息 id。
- payload 为空，不使用 HMAC JSON。
- 客户端在 35 秒读超时后发起心跳；不要理解为独立定时器严格每 35 秒触发。

## 7. 策略对照

| 任务 | 条件 |
| --- | --- |
| 全部远程任务 | 远程控制总开关开启 |
| ping、send_text、forward_message | 总开关开启后直接允许 |
| sync_contacts | syncContacts=true |
| group_action | allowGroupManagement=true；还须是已实现 action |
| upload_media、download_media | transferMedia=true |
| device_action | 进入本机审批队列 |
| update_rules | allowAutomation=true |

默认联系人同步、媒体传输、群管理、自动化和消息内容采集均关闭。策略拒绝的原因会体现在 Rejected ACK 中。

## 8. 完整请求示例与流程

示例时间仅用于展示格式，发送时必须使用实际当前时间。

```json
{"taskId":123,"command":"send_text","issuedAt":1730000000000,"expiresAt":1730000300000,"sequence":1,"nonce":"random-unique-token","conversationId":456,"text":"你好"}
```

1. 将 JSON 编码为 UTF-8 原始字节。
2. 使用 Access Token 计算 HMAC-SHA256，构造 `hex_mac + LF + json_bytes`。
3. 构造 Envelope：id=123、type=3002、accessToken 为配置密钥、payload 为签名 packet，其他引用字段默认 0。
4. 编码二进制 Envelope，在其前面写入 4 字节大端长度，经 TLS 发送。
5. 收到 type=1002，按 refMessageId=123 关联任务，读取纯文本分发结果。
6. 若任务走异步 Hook，继续接收 type=1122，验签后读取 JSON 的 taskId、success、code、message。
7. 将客户端事件持久化后，按客户端该条 Envelope.id 回 ACK。

## 9. 参考服务端的现有控制台命令

```text
clients
ping
send <conversationRemoteId> <text>
sync
rename <conversationRemoteId> <name>
top <conversationRemoteId> <true|false>
shield <conversationRemoteId> <true|false>
fold <conversationRemoteId> <true|false>
quit
```

控制台对所有已连接 session 下发命令。虽然 send_command 可构造其他任务，但控制台没有为转发、媒体传输、设备审批和规则更新提供完整命令入口。

本文没有将 JADX 中发现的接口名称作为本项目已经实现的功能。获取完整群列表需另行实现查询任务、Hook 读取、群聊筛选及 TLS 返回结构。
