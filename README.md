# ChatGPT 工作流技能

用于把反复说明的改稿要求变成可复用的 ChatGPT 工作流程。

目前收录 [按反馈修订现稿](skills/revise-from-feedback/SKILL.md)。它用于已有底稿的局部修改，也能把会议反馈整理成逐页改动。定稿时识别多份材料共同采纳的改法，经确认后输出可保存到私有项目的规则。v0.3.0 要求候选里的每项要求分别获得两份独立材料的支持。

## 在 ChatGPT 使用

1. 从 [Releases](https://github.com/ShawJiang/chatgpt-workflow-skills/releases) 下载 `revise-from-feedback.zip`。
2. 在支持 Skills 的 ChatGPT 网页账号中进入 **插件 → 技能 → 添加 → 从电脑上传**，选择该 ZIP。也可以打开技能编辑器，将 [SKILL.md](skills/revise-from-feedback/SKILL.md) 的名称、描述和正文分别粘贴到对应字段。
3. 网页端切到 **Work**，新开聊天，附上现稿和本次反馈。第一次可在输入框用 `@` 选择 `revise from feedback`，再说「第 3 页按反馈改，给我可直接替换的文本」。技能卡片菜单也提供「聊天」入口。

项目资料适合存放当前确认稿、业务口径和范文。技能记录操作方法。开发测试使用虚构材料，实际项目资料由使用者管理。

参见 [工作规则](docs/workflow.md)、[基础修订测试](eval/cases.md)、[跨聊天规则学习测试](eval/learning-cases.md)、[候选规则证据回归](eval/evidence-regression.md)、[v0.1.0 验收记录](eval/results-v0.1.0.md) 和 [v0.2.0 验收记录](eval/results-v0.2.0.md)。
