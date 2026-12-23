---
title: Antigravity 反复提示 Model unavailable？可能是单次写入太大了
description: 记录排查 Antigravity 假性“模型不可用”报错的过程，以及如何用全局规则永久规避
date: 2026-12-23 14:10:00
lastmod: 2026-12-23 14:10:00
image: cover.jpg
categories:
  - Tools
tags:
  - antigravity
  - ai
---

最近我在用 Google Antigravity 改一篇论文的 LaTeX 源码——主要工作是根据审稿意见逐节修改正文，并大幅扩充附录。前面几个章节一切都很丝滑，直到进行到写附录那一步，当前会话突然卡死，界面开始反复弹出提示：

> Model unavailable, retrying in Xs...

然而，我的周配额和 5h 配额明明都还非常充裕；而且，我新开了一个会话进行了 connection check，几乎是秒回。

这就很怪了。如果去网上搜 Antigravity 的 `Model unavailable` 报错，大多数回答都会把锅甩给后端算力拥堵、高峰期限流或者本地 `.gemini` 缓存损坏，然后建议你切换模型、重开会话甚至把 `~/.gemini` 备份清空。但这些说法显然解释不了眼前的情况——如果真是服务端挂了或者本地配置坏了，为什么新会话秒连，只有这一个会话在同一轮对话里无限循环？

既然想不通，那就直接看日志吧。

## 1 问题定位

与其对着 UI 上笼统的报错盲猜，不如直接翻一下 Antigravity 在本地留下的运行记录。在 macOS 上，排查会话问题的关键日志文件有两个：

- **会话记录**：位于 `~/.gemini/antigravity/brain/<conversation-id>/.system_generated/logs/transcript.jsonl`，完整记录了每一轮的模型调用、token 消耗、工具调用和底层报错。
- **语言服务器日志**：位于 `~/Library/Logs/Antigravity/language_server.log`，记录了客户端与上游接口之间的实际网络请求与重试细节。

日志内容排除了配额不足、模型不可用等原因。Antigravity 的前端 UI 只是把底层的流式读取异常统一包装成了 `Model unavailable`。在 `transcript.jsonl` 和 `language_server.log` 里，真正的报错全部是：

```text
API error (attempt 1..7): stream reading error: unexpected EOF (error_code: 2)
```

把 `language_server.log` 中 `http_helpers.go` 和 `machine_generate.go` 的时间戳对齐来看，整个过程呈现出一种这样的规律：

```text
I1222 15:34:33.292634  http_helpers.go:844] URL: https://daily-cloudcode-pa.googleapis.com/v1internal:streamGenerateContent?alt=sse ...
I1222 15:35:36.626010  machine_generate.go:599] Run: attempt 1 failed (stream reading error: unexpected EOF), retrying in 4s
I1222 15:35:50.541841  http_helpers.go:844] URL: https://daily-cloudcode-pa.googleapis.com/v1internal:streamGenerateContent?alt=sse ...
I1222 15:36:36.806106  machine_generate.go:599] Run: attempt 2 failed (stream reading error: unexpected EOF), retrying in 6.85s
...
I1222 15:44:16.205091  http_helpers.go:844] URL: https://daily-cloudcode-pa.googleapis.com/v1internal:streamGenerateContent?alt=sse ...
I1222 15:45:10.017331  machine_generate.go:599] Run: attempt 7 failed (stream reading error: unexpected EOF), retrying in 2m41s
```

连续 7 次重试，每一次会话其实都**正常连上了** Gemini 4 Neon，成功加载了上下文，完整跑完了思考过程，都发出了 `update_focus` 工具调用，然后都在 SSE 流建立后的 **46 到 63 秒**之间突然断流：

- Attempt 1：`15:34:33` → `15:35:36`，**63 秒**后断流
- Attempt 2：`15:35:50` → `15:36:36`，**46 秒**后断流
- Attempt 3：`15:36:51` → `15:37:45`，**54 秒**后断流
- Attempt 4：`15:38:11` → `15:39:09`，**58 秒**后断流
- Attempt 5：`15:39:53` → `15:40:40`，**46 秒**后断流
- Attempt 6：`15:41:51` → `15:42:42`，**51 秒**后断流
- Attempt 7：`15:44:16` → `15:45:10`，**54 秒**后断流

也就是说，模型确实是连接成功了，但是连接每次都在快要输出正文结果的那个阶段断掉了。

## 2 排除干扰

在问题触发的时候，上下文长度大概是 189k，所以我的第一反应是上下文太大了。于是我打断了重试循环，在卡住的会话里执行了 Antigravity 自带的 `/compact` 命令，试图压缩历史上下文再继续。

`/compact` 本身执行得很顺利，上下文从 ~189k 直接降到了 ~76k。但是从刚才断掉的位置继续执行任务时，结果还是复现了同样的报错。

不过，这次 `/compact` 之后的日志倒是帮我排除了上下文过长这个可能原因。上下文压缩到 ~76k 之后，前面连续好几轮**短回复**（读文件、核对交叉引用、连跑 4–5 个 Python 脚本做数据校验）全都秒过，没有任何异常；可一旦模型再次尝试一次性写完扩充后的附录，就会立刻报 `stream reading error: unexpected EOF`。所以，真正触发断流的大概不是长上下文，而是这一轮模型执行的工具调用。

## 3 真正的原因：单次超大工具调用

我又去对比了同一个会话里之前成功和现在失败的记录：此前在同一个会话的某一步里，模型在 67 秒内一共输出了 11,585 个 tokens，但全程零报错，因为那一次它把内容拆分成了 **4 个较小的 `write_file` 调用**，每次调用都很快结束并刷新了数据流；而在卡死的这一轮里，模型试图在**单个 `write_file` 工具调用**中一次性生成整份极其庞大的 LaTeX 附录。

在流式接口下，单个超大工具调用的参数 JSON 在完全生成之前会持续缓冲，导致 SSE 连接在长达 40–60 秒的时间里迟迟无法完成当前事件输出。一旦这个静默窗口撞上了上游流式网关，或者本地代理 / VPN（例如 Clash / Mihomo / Surge，事实上 `language_server.log` 里同一时段也出现了 `play.googleapis.com/log` 的 `EOF`）的空闲超时阈值，TCP 连接就会被直接掐断，抛出 `unexpected EOF`。

更坑的是，Antigravity 的自动重试机制只会原封不动地重跑同一轮请求，导致模型每次重试都在重复尝试一次性写完整个大文件，于是每次都在 ~50 秒处失败。

## 4 临时与长期解决方案

### 4.1 临时方案：停止重试，改用分块写入

遇到这种死循环时，继续傻等是没有意义的，直接取消当前任务即可。随后在会话里明确告诉 Antigravity 不要一次性写入整个大文件，而是拆成小块完成——比如每次只写 80–120 行，利用 `write_file` 的 `Append: true` 逐段追加，或者拆成多个子文件（在 LaTeX 里直接用 `\input{...}` 引入）。

改用分块写入之后，每个工具调用只需要几秒钟就能完成，卡了七八次的步骤立刻顺利通过。

### 4.2 长期方案：Antigravity 的全局规则

虽然手动提醒一下就能绕过，但以后写长代码、长文档或者双语文件时，总不能每次都等它卡死再去补救。好在 Antigravity 原生支持**全局常驻规则**，可以直接把这条经验永久教给它。

Antigravity 会自动扫描主目录下的全局规则文件：

- 独立全局规则（无需 YAML frontmatter，始终生效）：`~/.gemini/GEMINI.md`、`~/.gemini/AGENTS.md`、`~/.gemini/config/GEMINI.md`、`~/.gemini/config/AGENTS.md`
- 模块化全局规则（需要通过 frontmatter 指定 `always_on`、`glob`、`model_decision` 等触发器）：`~/.gemini/config/rules/*.md`

如果只希望针对单个项目生效，也可以放在项目根目录的 `GEMINI.md` 或 `AGENTS.md`；另外，在对话中直接使用内置的 `/learn` 斜杠命令，也可以让 Antigravity 把踩坑经验沉淀为持久化配置。

我选择直接写入 `~/.gemini/GEMINI.md`，这样本机上的 Antigravity App、IDE 插件以及 CLI（`agy`）在每一个新会话里都会自动加载它。规则尽量写得简短具体，以免浪费规则的上下文预算：

```markdown
# Global Rules

## Large File Writes (Avoid SSE Stream Timeouts)
- Never emit a single giant `write_file` or `edit_file` tool call (e.g., >120–150 lines or large dense LaTeX, bilingual, or code files in one call). Long single tool calls buffer silently until completion and can trigger `stream reading error: unexpected EOF` ("Model unavailable" retry loops) after ~40–60s.
- When creating or rewriting a large file, split the work into smaller sequential chunks (~80–120 lines per call using `write_file` with `Append: true`, multiple modular files, or staged `edit_file` calls) so each tool call finishes quickly and keeps the stream active.
```

当然，如果你本地开了代理工具，也可以顺便检查一下代理配置里长连接 / SSE 的空闲超时时间；不过从源头上通过 `~/.gemini/GEMINI.md` 约束单次工具调用的体积，比调代理参数省心得多，而且换了网络环境也一样有效。
