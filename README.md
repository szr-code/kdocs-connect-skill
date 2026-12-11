# kdocs-connect：让 Claude 直接读写你的金山文档 / WPS 云文档

一个 Claude Skill。装上之后，在 Claude 里说「帮我看看金山文档里的 xx 表」「把这份台账整理一下」，Claude 会在自己的工作环境里装好 **WPS 官方的 kdocs-cli**，发给你一个授权链接，你用**自己的 WPS 账号**点一下授权，它就能直接查找、读取、编辑你云盘里的文件。

- 每个人用的都是自己的 WPS 账号，互不相干。
- 不需要把 Token 复制到对话里；Token 只由 kdocs-cli 加密保存在当前会话的临时环境中，会话结束就没了。
- 实际干活的是金山官方的 kdocs Skill 和 kdocs-cli，本 Skill 只负责「装好 + 登录 + 避坑」。

## 使用前提

1. Claude 的付费计划（Pro / Max / Team / Enterprise），并且开启了代码执行 / 文件创建功能。
2. **网络白名单**：在 claude.ai 设置里允许访问以下域名（能用通配符就用通配符）：
   - `wpsai.wpscdn.cn`（或 `*.wpscdn.cn`）
   - `mcp-center.wps.cn`（或 `*.wps.cn`）
   - `www.kdocs.cn`（或 `*.kdocs.cn`）

   团队 / 企业版需要组织管理员在管理设置里添加。手机 App 里可能找不到这个设置，可以用浏览器打开 claude.ai。
3. 一个 WPS **个人**账号（企业账号暂不支持授权）。

## 安装

1. 下载本仓库里的 [`kdocs-connect.zip`](./kdocs-connect.zip)（或者 Code → Download ZIP，再只把 `kdocs-connect` 文件夹单独压缩）。
2. 打开 claude.ai → 设置 → 功能（Capabilities）→ Skills，上传这个 zip。
3. 新开一个对话，说一句「连一下我的金山文档」试试。

> Claude 的设置菜单位置可能会变，以官方帮助文档为准：<https://support.claude.com>

## 第一次使用时会发生什么

1. Claude 检查网络是否能连到 WPS 的服务器。连不上会告诉你去加白名单。
2. 下载金山官方 kdocs Skill，安装 kdocs-cli。
3. 发给你一个 `https://mcp-center.wps.cn/kdocs-auth/...` 的链接，**5 分钟内**用你的 WPS 个人账号登录并确认授权。
4. 授权成功后，就可以让它找文件、读表格、改内容、新建文档了。删除、取消分享这类操作，它会先问你。

每开一个新对话，都要重新授权一次（因为 Claude 的工作环境每次都是全新的）。

## 常见问题

**授权链接过期了？** 跟 Claude 说「重新生成一个授权链接」。

**提示网络不通（返回 000）？** 白名单没加好，或加完后需要新开一个对话。

**安全吗？** 授权走的是 WPS 官方的 OAuth 页面，你的密码不会经过 Claude；Skill 里也要求 Claude 不把 Token 写进对话、文件或记忆。授权的权限范围以 WPS 授权页面显示的为准，不用时可以在 WPS 账号设置里撤销授权。

## 声明

本项目是个人整理的使用说明，与金山办公、Anthropic 均无官方关系。kdocs Skill 和 kdocs-cli 的版权归金山办公所有，本仓库不包含、也不分发它们，只在使用时从官方地址下载。

## License

MIT
