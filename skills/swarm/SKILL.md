---
name: swarm
description: 当用户输入 /swarm、要求多个子代理并行干活，或继续之前的并行任务时使用。
---

# Swarm

每次调用都用 Read 重新读取本技能目录（Base directory）里的 dispatch.md，按里面的规则分工。直接在技能目录路径末尾接上 /dispatch.md，不要去用户项目里找，也不要递归调用 Skill。

读不到就告诉用户缺了哪个文件。沿用用户指定的模型和权限，只处理当前任务。
