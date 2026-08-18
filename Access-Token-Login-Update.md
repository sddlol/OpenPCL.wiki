# Access Token Login Update

> OpenPCL 的 Access Token 登录功能更新说明。

## 基本信息

| 项目 | 内容 |
| --- | --- |
| Release | [![Release](https://img.shields.io/github/v/release/sddlol/OpenPCL?label=Release)](https://github.com/sddlol/OpenPCL/releases) |
| 分支 | `main` |
| 提交 | `355e8c2` |
| 发布标签 | `access-token-login-v2` |
| 构建配置 | `Release / AnyCPU` |

## 本次更新

本次更新基于上一版 Token Login 功能，主要增加了 Access Token 的过期校验、到期信息显示，以及 Token 账号页面的布局修正。

## 与上一版的区别

- 增加 JWT Access Token 的 `exp` 字段解析。
- 启动 Minecraft 前检查 Access Token 是否已经过期。
- 增加 Token 到期时间显示。
- 增加 Token 剩余时间倒计时，每秒刷新一次。
- 当 Token 没有可解析的过期时间时，使用本地缓存的过期时间。
- 调整 Token 头像显示尺寸，使其与“正版”登录页面的头像大小一致。
- 调整 Token 头像、Minecraft ID 和 Token 信息的垂直位置。
- 保持启动游戏按钮及底部操作区域的位置不变。

## Token 登录功能

Token 登录支持使用 Minecraft Access Token 获取当前 Minecraft 账号信息，包括：

- Minecraft ID
- 玩家 UUID
- Access Token
- Minecraft 皮肤数据
- 账号配置文件信息

登录时会通过 Minecraft Profile API 验证 Token，并获取当前玩家资料。

## Token 账号页面

Token 登录成功后，账号页面显示：

- 玩家头像
- 当前 Minecraft ID
- Token 到期时间
- Token 剩余时间
- 皮肤刷新
- 皮肤保存
- 皮肤编辑
- 账号相关链接
- 退出 Token 登录

## Token 过期处理

Token 登录流程包含以下检查：

1. 读取 Access Token 中的过期时间。
2. 检查 Token 是否已经过期。
3. 未过期时继续请求 Minecraft Profile API。
4. API 返回无效或过期状态时提示重新输入 Token。
5. Token 账号页面实时显示剩余时间。
6. 退出登录后清理本地 Token 和账号缓存，并返回 Token 输入页面。

Token 登录会保存以下账号数据：

- Access Token
- 玩家 UUID
- 玩家名称
- Minecraft Profile 数据
- Token 到期时间

账号退出后，相关 Token 和账号缓存会被清理。

## 构建信息

```text
Configuration: Release
Platform: AnyCPU
Commit: 355e8c2
Release: access-token-login-v2