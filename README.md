# 晚上好，这里是 ymtao0908-lgtm

在 **DeepSeek Harness（DSH）插件生态**这块地里干活：把踩过的坑写成能复用的工具，
顺手给上游报 issue、提 PR。中文优先，零依赖优先，能本地算的绝不传到远端。

## 手上维护的三个公开仓

| 项目 | 一句话 | 状态 |
|---|---|---|
| [**dsnovel**](https://github.com/ymtao0908-lgtm/dsnovel) | 中文小说「去 AI 味」工具链：本地打分，只把 AI 味最重的几段发给模型改写，其余原文逐字不动 | 零依赖 · 177 测试 · [**在线试试**](https://ymtao0908-lgtm.github.io/dsnovel/) |
| [**dsh-codearts-board**](https://github.com/ymtao0908-lgtm/dsh-codearts-board) | 华为云 CodeArts 积分看板 + 多账号选号 + 用量账本 + 输入预算闸门 | v0.3.6 · 带 CI 与 secret 扫描 |
| [**dsh-net-boost**](https://github.com/ymtao0908-lgtm/dsh-net-boost) | GitHub 镜像测速与自动切换，修的是「`github:` 插件装不上」而不是「慢」 | 零依赖 · 可回滚 |

## 提到上游的改动

已合并：

- [regrevia/dsh-unlag#27](https://github.com/regrevia/dsh-unlag/pull/27) —— 只把本页自身启动清单的 404 判为「缺插件」，修跨窗口误报
- [argszero/dsh-profile-composition-cache#2](https://github.com/argszero/dsh-profile-composition-cache/pull/2) —— 用归档本身而不是文件名识别 `.asar` 条目

在评审中：

- [regrevia/dsh-unlag#31](https://github.com/regrevia/dsh-unlag/pull/31) —— 启动预检只校验模块表能回答的地址，插件自有路由（`/dsh-whale/widget.js`、`/__beauticode/*.js`）不再被读成缺失（对应 [#30](https://github.com/regrevia/dsh-unlag/issues/30)）
- [orangeofcarl0-sys/dsh-large-proj-perf#3](https://github.com/orangeofcarl0-sys/dsh-large-proj-perf/pull/3) —— ws-timing 的二进制大帧整条不进环 + `(data, cb)` 形态丢回调；memory-budget 的 `refs` 缺失保护（对应 [#2](https://github.com/orangeofcarl0-sys/dsh-large-proj-perf/issues/2)）

## 做事的习惯

- **零依赖能跑的绝不引依赖**；带 token 的调用一律先给「不花 token 也能看」那一步（dsnovel 的 `check`、net-boost 的只读卡都是这个思路）。
- 提 PR 前先跑全量测试，**把改动前后的失败项逐条对齐**，只声称数字能撑住的部分；PR 里写清「我验了什么、没验什么」。
- 报 issue 时带定位到行的根因，最好附带能直接跑的补丁——但补丁对不对，交上游判，不硬推。
- 不硬编码本机路径、不落盘凭据、日志里 AK 只留前 4 位。面板文案里出现的每个数字都有出处。

## 怎么找我

问题直接开 issue，慢回但会回。想让我看某个 DSH 插件的行为，附上版本号与复现步骤——
只写「不工作」的那种我一般推不出根因。
