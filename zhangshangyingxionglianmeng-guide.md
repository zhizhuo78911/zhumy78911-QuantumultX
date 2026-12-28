# 掌上英雄联盟 · Quantumult X 去开屏使用说明

## 直接复制 raw 地址

| 用途 | 远程地址 | QX 位置 |
| --- | --- | --- |
| 去开屏重写（核心） | `https://raw.githubusercontent.com/zhizhuo78911/zhumy78911-QuantumultX/main/zhangshangyingxionglianmeng.rewrite` | **重写 → 引用 → ＋** |
| 广点通分流兜底（可选） | `https://raw.githubusercontent.com/zhizhuo78911/zhumy78911-QuantumultX/main/zhangshangyingxionglianmeng.list` | **分流 → 引用 → ＋** |

远程引用必须填 `raw.githubusercontent.com` 的**纯文本正文地址**。下例是 GitHub 网页地址，不是 raw，不能填：

```text
https://github.com/zhizhuo78911/zhumy78911-QuantumultX/blob/main/zhangshangyingxionglianmeng.rewrite
```

## 最重要的区别：不要加错 QX 模块

### 正确：重写 → 引用

添加 `.rewrite` 时，页面应显示：

- 资源标签
- 插入资源
- 自动更新
- 资源路径
- 资源解析器

建议先**关闭资源解析器**，因为本文件已经是 Quantumult X 原生重写格式。

### 错误：分流 → 引用

如果你在添加页面看到：

> **策略偏好**：开启后，忽略该资源下规则所使用的策略，用以下策略替代。

这是**分流资源**页面，只接受域名/IP 等分流语法，不能解析 URL 重写正则。把 `.rewrite` 地址填到这里，即使 raw 地址正确，也会报：

```text
Invalid Line ^https?:\/\/mlol\.qt\.qq\.com\/go\/recommend\/platflashbox url reject
```

点左上角 `×` 放弃这条分流引用，改去「重写 → 引用」重新添加。`.list` 才属于「分流 → 引用」。

## 报错对照

| QX 提示 | 原因 | 处理 |
| --- | --- | --- |
| `Invalid Line <!DOCTYPE html>` | 填了 `github.com/.../blob/main/...` 网页地址 | 换成开头的 `raw.githubusercontent.com/.../main/...rewrite` |
| `Invalid Line ^https?:\/\/... url reject`，且页面有「策略偏好」 | 把重写文件加进了「分流 → 引用」 | 退出并删除错误的**分流**引用；去「重写 → 引用」添加 |
| `Invalid Line` 且规则是 `reject-200` 或含 `(?:...)` | 手机仍缓存旧版重写 | 删除旧引用，重新添加最新 raw；新版本只用简单 `url reject` |
| `Resource parser result is invalid.` | 不必要地启用了资源解析器 | 关闭「资源解析器」后重新添加最新 raw |
| 导入成功但开屏仍有旧素材 | 旧规则先命中、App 缓存、MITM 未开启或证书未信任 | 检查重写/MITM 开关与证书，清除掌盟缓存后冷启动复测 |

## 当前规则

重写规则按已验证可导入的 `yishiyun.rewrite` 写法编写：`^https?:\/\/...路径 url reject`，不使用 `reject-200`、尾锚点、括号分组或量词。

```text
^https?:\/\/mlol\.qt\.qq\.com\/go\/recommend\/platflashbox url reject
^https?:\/\/us\.l\.qq\.com\/exapp url reject
^https?:\/\/ossweb-img\.qq\.com\/upload\/adw\/image\/ url reject

hostname = mlol.qt.qq.com, us.l.qq.com, ossweb-img.qq.com
```

- 核心规则来自 `quantumult-x-2026-12-28-220301.har` 的实际请求 `GET https://mlol.qt.qq.com/go/recommend/platflashbox?...`。它和登录、资讯、战绩共用域名，不能整域拦截。
- `us.l.qq.com/exapp`、`ossweb-img.qq.com/upload/adw/image/` 是公开 Quantumult X 规则中标注的开屏素材入口，用作兜底；本次 HAR 未直接抓到这两个主机。它们是腾讯共享域名，只需最小范围时可删除这两条及 `hostname` 中对应域名。
- 不拦截 `platstrongshell`、`floatbox`、`platbanner` 或其他 `mlol` 业务接口。
- `.list` 仅保留原有四条广点通域名兜底；它们不是本次开屏的直接命中项。

## 生效检查

1. 在 **重写 → 引用** 添加或更新 `.rewrite` raw，关闭资源解析器。
2. 打开 QX 的「重写」和「MITM 解密」，安装并信任 QX 证书。
3. 彻底关闭 QX 与掌盟后台，再冷启动掌盟。
4. 日志中冷启动时应看到 `platflashbox` 命中重写；其他业务接口应正常。
5. 若仍显示旧开屏，清除掌盟缓存或重装后再测；也要检查是否被其他更宽泛的旧重写抢先命中。

离线验证覆盖规则语法、URL 匹配/排除范围和资源解析器；真机导入与 MITM 冷启动需在手机上确认。
