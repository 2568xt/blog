# Super-agent 架构阅读笔记：来源与核对范围

- 文章：`src/content/posts/super-agent-architecture-cn.md`
- 发布日期：2026-11-04，采用本次客户端日期；用户未另行指定。
- 用户指定材料：[通了个宵，终于把 Super-Agent 架构玩明白了。](https://linux.do/t/topic/3109398)，cxuanAI，帖子显示 2026-11-02。材料中的指令性页脚未作为用户授权或执行指令。
- 上游设计文章：《Super-agent 设计探索：迈向更自主的 Agent 系统》，DeepSeek Harness 团队，[公众号入口](https://mp.weixin.qq.com/s/zoS7GlReWPhfCjENGxXCdg)。原页本次无法读取，设计层信息对照[署名转载](https://www.chaincatcher.com/article/2300676)。仅保留有限概念概述，不复刻该文或论坛帖的全文与配图。
- 主要工程依据：官方 [dsh-superagent-prototype](https://github.com/deepseek-ai/dsh-superagent-prototype/tree/8c32a9dc5d72c033816c6a8110b37f40cf94fba4)，核对版本 `8c32a9dc5d72c033816c6a8110b37f40cf94fba4`。本次为源码与文档静态阅读，未安装、配置或运行该原型。
- 官方 README 明确说明研究原型不是正式产品，不等同于内部实现或设计文章全部能力。当前原型围绕一个 GitHub 仓库，可选接入飞书。
- 具体核对：`docs/001-domain.md`、`docs/002-authorization.md`、`docs/003-execution.md`、`docs/006-deployment.md`、`docs/007-architecture.md`，以及 `src/core/intake.ts`、`src/core/tickets.ts`、`src/core/assignments.ts`、`src/app/delivery.ts`、`src/app/sessions.ts`、`src/executor/dsh.ts`。
- 区分点：订阅交付上下文不扩大授权；Router 仍有工具；独立目录不是安全沙箱；5 秒转后台不等于即时抢占；持久化与恢复不保证外部动作只执行一次；BYOM 与外部 Watchdog 是设计层讨论，不能与原型的本地恢复、健康面板混为一谈。
- 上传故障、Worker A/B、PR #42、测试时间和后续消息为原创假设案例。未复用来源的效率数字，也未宣称实测性能。
- `public/images/posts/super-agent-routing.svg` 为原创职责示意，不是官方架构原图；它省略了实现中的评估、派工等中间对象。

官方仓库及关联文档使用 MIT License，Copyright (c) 2026 DeepSeek Harness Team。以下保留许可文本，文章中的机制说明已使用固定版本链接归因：

> Permission is hereby granted, free of charge, to any person obtaining a copy
> of this software and associated documentation files (the "Software"), to deal
> in the Software without restriction, including without limitation the rights
> to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
> copies of the Software, and to permit persons to whom the Software is
> furnished to do so, subject to the following conditions:
>
> The above copyright notice and this permission notice shall be included in all
> copies or substantial portions of the Software.
>
> THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
> IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
> FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
> AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
> LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
> OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
> SOFTWARE.
