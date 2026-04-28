# wechat-draft +config（微信公众号认证配置）

## 配置文件位置

本 Skill 集成 [wechat-studio](file:///C:/software/wechat-studio/SKILL.md) 的配置系统。

凭证存储在 `~/.wechat-draft/config.json` 或 `~/.config/wechat-studio/config.yaml`。

## 快速配置

### 方式一：创建配置文件

创建 `~/.wechat-draft/config.json`：

```json
{
  "wechat": {
    "appid": "YOUR_APPID",
    "appsecret": "YOUR_APPSECRET"
  }
}
```

### 方式二：使用 wechat-studio 配置

wechat-studio 支持 YAML 配置文件：

创建 `~/.config/wechat-studio/config.yaml`：

```yaml
wechat:
  appid: YOUR_APPID
  secret: YOUR_SECRET
```

## 命令

```bash
# 查看当前配置（不显示密钥）
wechat-draft +config --show

# 编辑配置
wechat-draft +config --edit
```

## 认证流程

### 获取 access_token

微信公众号 API 使用 `access_token` 作为调用凭证。

**接口地址：**
```
GET https://api.weixin.qq.com/cgi-bin/token?grant_type=client_credential&appid=APPID&secret=APPSECRET
```

**响应：**
```json
{
  "access_token": "ACCESS_TOKEN",
  "expires_in": 7200
}
```

### token 管理规则

- `access_token` 有效期为 **7200 秒（2小时）**
- 凭证过期前需要刷新
- wechat-studio 会自动管理 token 刷新

## 安全规则

- **禁止输出 AppSecret** 到终端明文
- 配置信息存储在本地配置文件
- 如需更新 AppSecret，重新配置即可

## 错误处理

| 错误码 | 说明 | 解决方案 |
|--------|------|---------|
| 40001 | AppSecret 错误 | 检查 AppID 和 AppSecret 是否正确 |
| 40125 | AppSecret 错误 | 去微信公众平台确认 AppSecret |
| 40013 | AppID 错误 | 检查 AppID 格式是否正确 |
| 40164 | IP 不在白名单 | 将服务器 IP 添加到白名单 |

## 如何获取凭证

1. 登录 [微信公众平台](https://mp.weixin.qq.com/)
2. 进入 **设置与开发** → **基本配置**
3. 获取 **AppID** 和 **AppSecret**
4. 如果 AppSecret 遗失，需要重置

## IP 白名单

如果遇到 `40164` 错误，需要将服务器 IP 添加到白名单。

当前服务器 IP：`121.43.27.110`

将此 IP 添加到微信公众号后台的 IP 白名单中。