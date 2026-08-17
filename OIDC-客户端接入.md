# OIDC 客户端接入

> 适用版本：首次发布前的当前工作区  
> 最后核对：2026-08-18

## Discovery

```text
https://auth.example.com/.well-known/openid-configuration
```

当前只支持 `response_type=code`、Authorization Code Flow 和 PKCE S256。authorize 请求必须包含有效的 `client_id`、精确匹配的 `redirect_uri`、`scope=openid`、`nonce`、`code_challenge` 与 `code_challenge_method=S256`。

## public client

```toml
[[clients]]
client_id = "mobile-app"
name = "Mobile App"
public_client = true
redirect_uris = ["https://client.example.com/callback"]
scopes = ["openid"]
```

public client 不配置 secret，不能声明 `offline_access`，也不会收到 refresh token。PKCE 仍然是必需的。

## confidential client

```toml
[[clients]]
client_id = "server-app"
name = "Server App"
public_client = false
client_secret = "至少-32-字符的独立随机值"
redirect_uris = ["https://server.example.com/callback"]
scopes = ["openid", "offline_access"]
```

confidential client 可以通过 `client_secret_basic` 或 `client_secret_post` 认证。申请 `offline_access` 后可获得轮换 refresh token；重用旧 refresh token 会撤销整个 family。

## Claims 与端点

- ID token 使用 EdDSA，`aud` 为 client ID。
- access token 的 `aud` 为 `userinfo`，并包含签发 client 标识。
- `/userinfo` 只返回 `sub`。
- `/introspect` 只允许 confidential client 检查属于自己的 access token。
- `/revoke` 对未知 token 幂等返回成功；client 不能撤销其他 client 的 access token。

当前不支持 `profile`、`email`、`address` 或 `phone` scope。
