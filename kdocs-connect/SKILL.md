---
name: "kdocs-connect"
description: "用户要读写、查找、整理金山文档 / WPS 云文档里的文件时使用：在当前会话装好 WPS 官方 kdocs-cli，用授权链接登录（用户用自己的 WPS 账号），再按官方 SKILL.md 操作云文档。"
---

# 连接金山文档（WPS 云文档）

每个新会话的工作环境都是全新的，所以每次都要先装工具、再登录。整个过程用户只需要点一次授权链接、用**自己的 WPS 个人账号**登录，不需要把 Token 发到对话里。

## 1. 检查网络

```bash
curl -s -o /dev/null -w "%{http_code}\n" --max-time 10 https://wpsai.wpscdn.cn/skillhub/pro/v2.7.5/kdocs.zip
curl -s -o /dev/null -w "%{http_code}\n" --max-time 10 https://mcp-center.wps.cn
```

返回 200 / 404 就是通的；返回 000 是被网络白名单挡住了。这时告诉用户：在 claude.ai 的设置里找到网络访问 / 允许的域名（一般在「功能 Capabilities」里；手机 App 里可能找不到，可以用手机浏览器或电脑打开 claude.ai），加上 `wpsai.wpscdn.cn`、`mcp-center.wps.cn`、`www.kdocs.cn`（能填通配符就填 `*.wpscdn.cn`、`*.wps.cn`、`*.kdocs.cn`）。加好后再测；还不通就让用户开一个新对话。团队 / 企业版要由组织管理员在管理设置里加。

## 2. 下载官方 Skill 并安装 kdocs-cli

```bash
mkdir -p ~/kdocs_skill && cd ~/kdocs_skill
curl -fsSL -o kdocs.zip https://wpsai.wpscdn.cn/skillhub/pro/v2.7.5/kdocs.zip
unzip -qo kdocs.zip -d .        # 压缩包用反斜杠分隔路径，unzip 的警告可以忽略
cd ~ && sh ~/kdocs_skill/kdocs/scripts/setup.sh
export PATH="$HOME/.local/bin:$PATH"; chmod +x ~/.local/bin/kdocs-cli; kdocs-cli version
```

然后完整读一遍 `~/kdocs_skill/kdocs/SKILL.md`，之后所有操作都按它的规则来：除读写主路径外，调用其他工具前先读对应的 `references/` 文档；删除、取消分享这类不可逆操作先问用户；新建文件后把链接给用户。

## 3. 登录（用授权链接，不要让用户在对话里发 Token）

用 Bash 的后台运行（run_in_background）启动，它会等最多 5 分钟：

```bash
export PATH="$HOME/.local/bin:$PATH"; BROWSER=echo kdocs-cli auth login > /tmp/kdocs_login.log 2>&1
```

几秒后只把链接取出来，不要输出日志全文：

```bash
grep -o 'https://mcp-center.wps.cn/kdocs-auth/[^ ]*' /tmp/kdocs_login.log
```

把链接发给用户，提醒三点：用自己的 WPS 个人账号登录并确认授权；5 分钟内有效；企业账号不支持。

后台任务结束后：
- 立刻删掉日志和这个后台任务的输出文件（登录成功时 kdocs-cli 会把 Token 明文打印进日志）：`rm -f /tmp/kdocs_login.log`
- 只看是否登录成功，不打印 Token：`kdocs-cli auth status | python3 -c "import json,sys;print(json.load(sys.stdin)['authenticated'])"`
- 超时没授权，就重新跑一遍，生成新链接。
- 要结束旧的登录进程用 `pkill -x kdocs-cli`。不要用 `pkill -f "kdocs-cli auth login"`，它会把启动登录的 shell 一起杀掉。

## 4. 升级到最新版

登录后运行：

```bash
kdocs-cli upgrade -y; chmod +x ~/.local/bin/kdocs-cli   # 升级后执行权限会丢，要补上
kdocs-cli call check_skill_update version=<SKILL.md 里的 version> skill_name=kdocs
```

如果返回 `update_available: true`，从 `instruction` 里取新的 zip 链接，重新下载、解压，替换 `~/kdocs_skill`，再重读 SKILL.md。

## 5. 使用时注意

- 输出解析：成功时是一行 JSON，有时外面包着 `{"code":0,"data":{...}}`，后面还可能跟一行升级提示。解析时先找第一个 `{`，用 `json.JSONDecoder().raw_decode`，有 `data` 就取 `data`。
- 常用命令：浏览根目录 `kdocs-cli drive list-my-files`；浏览文件夹 `kdocs-cli drive list-files parent_id=<文件夹id>`；找文件 `kdocs-cli drive search-files keyword=<关键词>`；读正文 `kdocs-cli drive read-file file_id=<id>`。
- 不要假设用户的文件夹结构：先列根目录确认，再一层层找。如果记忆或对话里提到过用户常用的文件夹，可以结合着找，但以云盘里的实际名字为准。
- 用户（尤其是语音输入时）说的文件名、文件夹名可能是同音字或简称，按目录里的实际名字去匹配，拿不准就列出几个候选让用户选。
- 改动用户已有的文件前，先说清楚要改哪个文件、改什么；能新建副本的，优先新建副本。
- Token 只由 kdocs-cli 自己加密保存，绝不写进记忆、文件或回复里。
