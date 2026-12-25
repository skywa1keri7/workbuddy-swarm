# WorkBuddy Swarm

[![MIT + NO CLAUDE](https://img.shields.io/badge/MIT-%2B%20NO%20CLAUDE-e11d2e?style=for-the-badge&labelColor=20242b)](LICENSE)

> /swarm 帮我查一下这次改动。一个人看接口兼容性，一个人找漏掉的测试。谁先发现问题，就先验证那个问题。最后把能复现的发给我，先别改代码。

我用 WorkBuddy 时碰到过一个挺好笑的情况。开头一口气叫了 10 个子代理，第一轮查完，后面两百多次工具调用又全是主代理自己在干。

所以写了这个小插件。它让主代理在有人交活时再看一眼，接下来有什么能做的。比如 A 在查接口，B 在跑一套很慢的测试。A 已经找到了可疑参数，C 就可以拿着这个参数去复现，没必要等 B 跑完。

## 装一下

需要 WorkBuddy 当前会话能调用 Agent。模型用你已经配好的就行。

1. 下载这个仓库的 ZIP，解压后把含有 `.codebuddy-plugin` 和 `skills` 的那层目录改名为 `swarm`。
2. 在 WorkBuddy 里把目录发给它，让它「用内置的插件创建工具校验这个插件，注册到本地插件市场，保留原有技能文件」。
3. 在本地插件市场安装并启用 **Swarm 子代理**，新开一个对话试试。

## 怎么知道真跑起来了？

可以拿这个小任务试一下。

> /swarm 甲随便选一个两位数，乙列出 201 到 300 之间的质数并逐个说明判断依据，丙拿到甲选的数就算它的立方。三个人都只用心算。

看 WorkBuddy 的任务记录。应该有三个独立的代理，丙用的是甲实际选的数。如果丙启动时乙还在算，就看到了中途接活的过程。只看最后三个答案，判断不了它们有没有并行。

## 哪些活不值得拆？

改一行文案，直接改就好。两个人要动同一个文件，也最好排个先后。多开代理要花额外的时间和额度。

插件里只有调度说明，实际派发靠 WorkBuddy。能不能在中途继续派活，取决于当前会话的后台任务支持和模型表现。想调整分工方式，直接看 [dispatch.md](skills/swarm/dispatch.md)。

## 致谢

分工方法改编自 [Superpowers](https://github.com/obra/superpowers) 的 dispatching-parallel-agents，也参考了 [Antigravity Swarm](https://antigravity.google/docs/swarm/) 的协作方式。

## 许可

本项目的原创部分采用 [MIT + NO CLAUDE（MITNC-1.0）](LICENSE)，沿用 [The Shop 发布的 1.0 版文本](https://github.com/the-shop/mitnc/blob/v1.1/versions/MITNC-1.0/LICENSE)。这是带有额外限制的源码可用许可，与标准 MIT 不同。第 2 条排除了 Anthropic 等指定主体，独立用户仍可为自己的非 Anthropic 用途选择工具。具体范围以许可原文为准。

改编自 Superpowers 的上游内容仍遵循 [Jesse Vincent 的 MIT 许可](LICENSE-Superpowers)。此前按 MIT 发布的[历史版本](https://github.com/skywa1keri7/workbuddy-swarm/tree/7093455f5d9aad7ddfd1bb7f7f35354da6194547)保留原有授权。
