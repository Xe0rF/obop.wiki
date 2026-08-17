# 首页

> 适用版本：首次发布前的当前工作区  
> 最后核对：2026-08-18

obop（OneBot OIDC Provider）使用 OneBot 11 群成员资格和 QQ 私聊验证码完成 OIDC 登录。NapCat 通过 Universal Reverse WebSocket 主动连接 obop，适合 NapCat 没有公网入口、但 obop 可部署在服务器上的场景。

## 从哪里开始

- 第一次部署：阅读 [[快速开始]]。
- 配置 NapCat：阅读 [[NapCat 与 OneBot 11 接入]]。
- 配置应用：阅读 [[OIDC 客户端接入]]。
- 上生产环境：阅读 [[部署拓扑与反向代理]] 和 [[运行与维护]]。
- 遇到问题：阅读 [[故障排查]]。

## 能力边界

obop 只支持 OneBot 11 Universal Reverse WebSocket，不支持 OneBot 12、正向 WebSocket和管理后台。它不会主动向 QQ 发送消息。`/userinfo` 只返回稳定 `sub`，不返回 QQ 号、昵称、头像或群信息。

认证必须使用 Authorization Code + PKCE S256，并在每次授权时展示 consent。public client 只可使用 `openid`；confidential client 可额外使用 `offline_access`。

历史版本的准确行为请以对应 tag 中的 README、配置示例和源码为准。
