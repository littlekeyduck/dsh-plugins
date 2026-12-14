# dsh-plugins — Littlekeyduck 的统一插件源

这里是 **所有** littlekeyduck 的 DSH 插件的唯一插件市场索引（format 1）。一个 `index.json` 就是一个「源」，`plugins[]` 里有几条，插件市场的「发现」里就列出几个插件。

原来每个插件仓库各自带一份 `index.json`（`dsh-conversation-admin`、`dsh-portable-workspace`），那些已经退役；以后**新插件、新版本都只改这个文件**。

## 添加这个源

DSH 插件市场 → `索引源` → 添加：

```
https://raw.githubusercontent.com/littlekeyduck/dsh-plugins/main/index.json
```

`raw.githubusercontent.com` 在国内网络下经常读不到——DSH 主进程用的是 Node 的 `fetch`，走 IPv4 时会被重置（`ECONNRESET`），浏览器/`curl` 能打开不代表插件市场能读。读不到就换反代：

```
https://gh-proxy.com/https://raw.githubusercontent.com/littlekeyduck/dsh-plugins/main/index.json
https://ghproxy.net/https://raw.githubusercontent.com/littlekeyduck/dsh-plugins/main/index.json
```

jsDelivr（`@main` 会缓存几分钟到几小时，要立刻拿到新版本就把 `@main` 换成具体 commit）：

```
https://gcore.jsdelivr.net/gh/littlekeyduck/dsh-plugins@main/index.json
https://gcore.jsdelivr.net/gh/littlekeyduck/dsh-plugins@<commit>/index.json
```

## 收录的插件

| 插件 | `name` | 版本 | 仓库 |
| --- | --- | --- | --- |
| 对话管理 | `@local/dsh-conversation-admin` | 1.1.3 / 1.1.2 / 1.1.1 / 1.1.0 | [dsh-conversation-admin](https://github.com/littlekeyduck/dsh-conversation-admin) |
| 移动工作区 | `dsh-portable-workspace` | 0.1.19 | [dsh-portable-workspace](https://github.com/littlekeyduck/dsh-portable-workspace) |

装的时候市场拼的是 `git+<source.url>#<commit>`（仓库里是子目录时再加 `#path:<dir>`），`name` 只用于展示与索引，但必须和包 `package.json` 的 `name` 一致。手工装：

```
plugin_manager install_bundle  target=github:littlekeyduck/dsh-conversation-admin#88077dc3637acadaf0060b145251c1b58f0e8562
plugin_manager install_bundle  target=github:littlekeyduck/dsh-portable-workspace#062403baef7036936f87f20f0abc9eb4091017f4
```

## 加一个新插件（四步）

1. 插件仓库照常发版：`package.json` 里 `dsh.bundle` / `dsh.client` 声明齐全，`icon.svg`、`README.md` 就位。
2. 取这次发布提交的完整 sha（40 位小写 hex）：
   ```
   git rev-parse HEAD
   ```
3. 往 `index.json` 的 `plugins[]` 里追加一个对象：

   ```json
   {
     "name": "@local/dsh-my-plugin",
     "title":        { "zh": "我的插件", "en": "My Plugin" },
     "description":  { "zh": "一句话说明。", "en": "One line." },
     "author": "littlekeyduck",
     "homepage":   "https://github.com/littlekeyduck/dsh-my-plugin#readme",
     "repository": { "url": "https://github.com/littlekeyduck/dsh-my-plugin" },
     "icon": "https://raw.githubusercontent.com/littlekeyduck/dsh-my-plugin/main/icon.svg",
     "metadata": { "keywords": ["dsh", "…"] },
     "versions": [
       {
         "version": "0.1.0",
         "publishTimestamp": 1796958500,
         "source": {
           "type": "git",
           "url": "https://github.com/littlekeyduck/dsh-my-plugin",
           "commit": "<40 位小写 sha>"
         },
         "engines": { "dsh": ">=0.2.1-rc.2" }
       }
     ]
   }
   ```

4. 校验、提交、推：

   ```bash
   node -e "import('@deepseek-ai/dsh-plugin-market-index').then(m=>console.log(m.parseMarketIndex(JSON.parse(require('fs').readFileSync('index.json','utf8')),'https://raw.githubusercontent.com/littlekeyduck/dsh-plugins/main/index.json').plugins.map(p=>p.name).join(' | ')))"
   git commit -am "feat: 收录 dsh-my-plugin 0.1.0" && git push
   ```

## 给已有插件发新版本

**不要**新增插件条目，往它自己的 `versions[]` 里**追加**一条（旧条目留着，装老版本的人还能装）：

```json
{ "version": "1.1.3", "publishTimestamp": 1796960000,
  "source": { "type": "git", "url": "https://github.com/littlekeyduck/dsh-conversation-admin",
              "commit": "<新 sha>" },
  "engines": { "dsh": ">=0.2.1-rc.2" } }
```

校验器会按 SemVer 降序重排 `versions`，所以顺序不用管；同一个 `version` 出现两次会被打回。

## 字段规则与常见的坑

- `format` 必须是 `1`；`title` / `description` 是 `{ zh, en }` 这类本地化对象。
- `name`：合法 npm 包名（可以有 scope），且与包自身 `name` 一致；不超过 214 字符。
- `icon`：相对路径是相对**索引 URL** 解析的，所以多仓插件一律写绝对 `https://`，否则会都指到这个仓库的图标。
- `source.type`：`git` 或 `npm`。用 `git` 时 `commit` 必填，40 位小写十六进制——写分支名会被打回，也不可复现；`url` 必须是 https 的仓库地址（不能是 tarball 链接、不能带 `?`/`#`）。
- `version` 必须是精确 SemVer（不带 `v`、不带范围）；`publishTimestamp` 是 Unix 秒整数。
- `engines.dsh` 是 SemVer range，不要写 `workspace:`。
- 校验规则以 `@deepseek-ai/dsh-plugin-market-index` 为准，推之前先 `parseMarketIndex` 跑一遍。

## 迁移说明

- `dsh-conversation-admin` 与 `dsh-portable-workspace` 仓库里的 `index.json` 已删除，请不要再用那两个 URL 作为插件源。
- 已经加过旧源的市场条目可以直接删掉，换成上面的统一索引地址。

## 许可

各插件各自沿用自己仓库的许可（都是 MIT）。
