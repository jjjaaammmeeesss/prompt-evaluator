# prompt-evaluator

> 提示词对比评测框架 —— 给多个 prompt 一个结构化的打分维度和优化方向。

一个 Claude Code skill。把"凭感觉判断哪个 prompt 更好"升级成"按清晰度 / 完整性 / 可执行性 / 输出质量 / 泛化能力五维打分 + 对比报告"。

## 核心方法

提示词的优劣往往凭感觉，难以说清楚"好在哪里、差在哪里"。这个 skill 用一套加权评测维度（清晰度 20% / 完整性 20% / 可执行性 20% / 输出质量 25% / 泛化能力 15%），把模糊判断变成可对比的分数和具体优化建议。

工作流分三步：

1. **收集** —— 列出待评测的 prompt 及其使用场景
2. **独立评测** —— 每个 prompt 按五维 1-10 分独立打分
3. **对比分析** —— 生成对比表 + 优势劣势 + 适用场景 + 优化方向

## 何时调用

- 手里有两个/多个 prompt，想知道哪个更好、为什么
- 想评估单个 prompt 的质量、找改进空间
- 优化一段现有 prompt，想要结构化的方向而不是泛泛的建议
- 想看同一个 prompt 在不同场景下的表现差异

不适合：日常闲聊、直接写完整应用代码。

## 安装

```bash
# 全局可用
git clone https://github.com/jjjaaammmeeesss/prompt-evaluator.git ~/.claude/skills/prompt-evaluator

# 或只在某个项目里用
git clone https://github.com/jjjaaammmeeesss/prompt-evaluator.git <project>/.claude/skills/prompt-evaluator
```

之后在 Claude Code 里用自然语言触发，比如「帮我对比这两个 prompt」「评测一下这段 prompt 的质量」。

## 仓库内容

- `SKILL.md` —— 完整评测框架、维度定义、工作流
- `references/` —— 评测维度的细化参考资料

## License

[MIT](LICENSE)
