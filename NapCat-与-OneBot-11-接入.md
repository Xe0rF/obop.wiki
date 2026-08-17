# NapCat 与 OneBot 11 接入

> 适用版本：首次发布前的当前工作区  
> 最后核对：2026-08-18

## NapCat 配置

创建 OneBot 11 Universal Reverse WebSocket：

- URL：`wss://你的域名/onebot/v11`
- Access Token：对应 `[[onebot.bots]].access_token`
- 连接角色：`Universal`

握手必须包含单一的：

- `X-Self-ID`
- `X-Client-Role: Universal`
- `Authorization: Bearer <token>`

self ID 必须出现在 TOML 中，token 必须完全一致。重复 header、未知 bot、错误角色或错误 token 会被拒绝。

## obop 使用的 action

obop 只发起 `get_group_member_info`，并检查响应中的：

- `status = "ok"`
- `retcode = 0`
- `data.group_id`
- `data.user_id`
- 对应请求的 `echo`

obop 不调用发送消息或其他会改变 QQ 状态的 action。

## 私聊验证码

用户必须发送完整格式：

```text
OBOP K7M3-PQ8D-V2XJ-R6AW
```

字母不区分大小写，连字符可省略；消息不能夹带其他文本。只有私聊消息有效。验证码错误次数只计入同一 QQ、同一 bot 的待验证会话；达到阈值后会话锁定。

## 多 bot 行为

每个 `self_id` 只能配置一次。创建验证码时，obop 从当前已连接且已配置的 bot 中选择一个，并把验证绑定到该 bot。其他 bot 收到相同文本不会消费该会话。
