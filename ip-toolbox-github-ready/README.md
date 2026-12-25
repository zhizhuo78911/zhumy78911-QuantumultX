# IP 检测工具箱 Pro — Quantumult X 版

原插件：[RikkaSaiko1/clash_config · Loon/ip-toolbox.lpx](https://github.com/RikkaSaiko1/clash_config/blob/main/Loon/ip-toolbox.lpx)（MIT，Copyright (c) 2026 RikkaSaiko1）。

本仓库把 Loon 插件转成了 **Quantumult X 的 `event-interaction` 脚本**，并保留了 Loon 原版文件。Loon 的 `.lpx` 不能直接导入 QX；QX 请用 `QuantumultX/Scripts/` 里的文件。

## 文件说明

| 路径 | 用途 |
| --- | --- |
| `QuantumultX/Scripts/ip-purity.qx.js` | 纯净度检测（7 站） |
| `QuantumultX/Scripts/ip-purity-unlock.qx.js` | 解锁能力检测 |
| `QuantumultX/Scripts/ip-purity-route.qx.js` | 入口落地查询 |
| `QuantumultX/task_local.txt` | 要贴进 QX 配置的三行，含可选参数说明 |
| `QuantumultX/UI-Action.template.json` | 可选的 UI-Action 合集模板 |
| `Loon/ip-toolbox.lpx` 等 | Loon 原版插件与脚本（上游原样保留） |

**没有转的功能：分流检测 Pro。** 它依赖 Loon 的 `$config`、Loon 规则引擎和本机 MCP，QX 没有对应接口。

## 一、上传到 GitHub

1. 打开 GitHub，右上角 `+` → `New repository`，例如起名 `ip-toolbox`，选 `Public`，创建。
2. 在新建仓库页点 `uploading an existing file`，把本文件夹里的 `QuantumultX/`、`Loon/`、`README.md`、`LICENSE` 拖进去（保持目录结构），提交到 `main` 分支。
3. 上传后，QX 脚本的 raw 地址格式是：

   `https://raw.githubusercontent.com/你的GitHub用户名/你的仓库名/main/QuantumultX/Scripts/ip-purity.qx.js`

   如果默认分支不是 `main`，把地址里的 `main` 改掉。国内访问不了 `raw.githubusercontent.com` 时，可换成
   `https://fastly.jsdelivr.net/gh/你的GitHub用户名/你的仓库名@main/QuantumultX/Scripts/ip-purity.qx.js`（jsDelivr 有缓存延迟）。

## 二、在 Quantumult X 里加到哪里

**位置：当前配置文件的 `[task_local]` 段，不是 `[rewrite_local]`、`[filter_local]` 或 `[server_local]`。**

1. 打开 Quantumult X，右下角风车图标进入 **设置 → 配置文件（Profiles）**，点当前在用的墨鱼配置 → **编辑**。
2. 往下找到 `[task_local]` 这一段（没有的话就在文件末尾自己写一行 `[task_local]`）。
3. 在这段下面粘贴（把 `YOUR_GITHUB_USER`、`YOUR_REPO` 换成你的）：

```
event-interaction https://raw.githubusercontent.com/YOUR_GITHUB_USER/YOUR_REPO/main/QuantumultX/Scripts/ip-purity.qx.js, tag=IP纯净度检测, enabled=true
event-interaction https://raw.githubusercontent.com/YOUR_GITHUB_USER/YOUR_REPO/main/QuantumultX/Scripts/ip-purity-unlock.qx.js, tag=IP解锁能力检测, enabled=true
event-interaction https://raw.githubusercontent.com/YOUR_GITHUB_USER/YOUR_REPO/main/QuantumultX/Scripts/ip-purity-route.qx.js, tag=入口落地查询, enabled=true
```

4. 保存，退出到配置页重新载入当前配置（或切一次配置文件再切回来）让配置生效。
5. 确认 Quantumult X Tunnel 正在运行，回到节点列表，**长按某个节点**，在弹出的菜单里选 `IP纯净度检测` / `IP解锁能力检测` / `入口落地查询`。脚本会用你长按的那个节点/策略名发请求并显示 HTML 结果弹窗。

> 你本地那个 `墨鱼规则.txt` 只写了一个墨鱼配置网址，里面没有可编辑的规则；要改的是 Quantumult X 里当前导入的那份配置。

### 可选参数

直接写在脚本地址后面、`tag=` 之前的 `#` 后面，多个用 `&` 连接。例如：

```
event-interaction https://raw.githubusercontent.com/YOUR_GITHUB_USER/YOUR_REPO/main/QuantumultX/Scripts/ip-purity.qx.js#timeoutSec=15&maskIP=1&notify=1, tag=IP纯净度检测, enabled=true
```

- `timeoutSec=15`：每个站点的超时秒数，默认 10；
- `targetIP=1.2.3.4`：不测当前出口，只测指定 IPv4；
- `maskIP=1`：显示时给 IP 打码（截图防泄露）；
- `notify=1`：HTML 弹窗之外再发一条系统通知；
- `debugLog=1`：把调试信息写进 QX 日志。

### 另一种触发方式：UI-Action 合集

把 `QuantumultX/UI-Action.template.json` 里的 `YOUR_GITHUB_USER`、`YOUR_REPO` 替换掉并上传到仓库后，可在 **设置 → 工具 & 分析 → 构造 HTTP 请求** 里导入它的 raw 地址。导入后同样会在长按节点菜单里出现这几个 Action。两种方式选一种即可，不要重复添加。

## 三、Loon 插件放到你的 GitHub

- `Loon/` 下是上游原版：`ip-toolbox.lpx` 内部引用的是原作者的 CDN 地址，所以只把 `Loon/ip-toolbox.lpx` 上传到你的仓库，再用你的 raw 地址导入 Loon，也能正常加载（不依赖你的仓库里是否带 Script 文件）。
- 注意 `.lpx`、Loon 原版脚本的版权归原作者（MIT，已附 `LICENSE`），保留署名即可。
- `Loon/ip-toolbox.lpx` 里的引用是固定版本（jsDelivr 上带 commit hash）。如果你的仓库也要放一份脚本，但懒人插件仍指向原作者 CDN，二者可以并存。
- 想让 Loon 插件也完全改成从**你自己的仓库**加载（不再依赖原作者仓库）：本包已带 `Loon/ip-toolbox.selfhosted.template.lpx` 模板，把里面所有 `__GITHUB_USER__`、`__GITHUB_REPO__` 替换成你的 GitHub 用户名 / 仓库名，然后把文件名改回 `ip-toolbox.lpx`（覆盖原文件）即可；它会把 4 个 `script(...)` 和 `#!icon` 都指向 `Loon/Script/...` 和 `Loon/ip-purity-icon.png`。不会改可以把用户名和仓库名发我。

## 四、兼容性与已知限制

- 需要较新的 Quantumult X：`event-interaction` 在 v1.0.26 build 601+ 支持长按节点/自定义策略传入节点或策略名；HTML 结果弹窗（`$done({htmlMessage})`）在 build 606+ 支持。建议直接更新到当前最新版。
- `event-interaction` 只在 Quantumult X Tunnel 运行时能触发。
- Loon 的「分流检测 Pro」依赖 Loon 规则引擎、`$config` API 与本机 MCP，QX 无法移植，本包未包含。
- QX 的 `$task.fetch` 每次指定 `opts.policy` 会新建连接，不适合高频调用；本检测脚本只是手动点一次，影响不大。
- 个别站点可能返回 429 / 地区限制 / 改版；弹窗会按站点显示失败原因，其他站点仍继续出结果。
- 转换脚本已用模拟 QX 运行时对 7 个来源中的真实接口做过联调（含 IPFinal 的纯 JS AES-256-GCM 解密）；但真机 Quantumult X 内的显示效果/网络环境需你实际测试。
