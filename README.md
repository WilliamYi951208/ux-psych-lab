# UX Psych Lab

**English | [中文](#中文说明)**

UX Psych Lab is an Agent Skill for AI coding/design agents. It helps review app, product, and UX design from user psychology and behavior research perspectives, then turns the critique into concrete interaction recommendations, design insights, and validation plans.

It is designed for Codex, Claude Code, and other agent systems that support `SKILL.md`-based skills.

## What It Does

- Reviews app screens, flows, prototypes, and product concepts
- Diagnoses user motivation, cognitive load, trust, emotion, and behavioral friction
- Improves onboarding, conversion, retention, forms, permissions, empty states, and error states
- Produces lightweight research plans, interview questions, usability test tasks, and experiment ideas
- Uses frameworks such as the Fogg Behavior Model, Nielsen usability heuristics, Google HEART, empathy mapping, Apple/Material guidelines, inclusive design, and Baymard UX research

## Repository Structure

```text
skills/
  ux-psych-lab/
    SKILL.md
    agents/
      openai.yaml
    references/
      psychology-principles.md
      research-methods.md
      design-review-playbook.md
      source-index.md
```

## Install For Codex

Copy the skill folder into your Codex skills directory:

```bash
mkdir -p ~/.codex/skills
cp -R skills/ux-psych-lab ~/.codex/skills/
```

Windows PowerShell:

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.codex\skills"
Copy-Item -Recurse -Force ".\skills\ux-psych-lab" "$env:USERPROFILE\.codex\skills\"
```

## Install For Claude Code

Claude Code supports Agent Skills. Install it as a user-level skill:

```bash
mkdir -p ~/.claude/skills
cp -R skills/ux-psych-lab ~/.claude/skills/
```

Or install it inside a project:

```bash
mkdir -p .claude/skills
cp -R skills/ux-psych-lab .claude/skills/
```

## Usage Examples

```text
Use $ux-psych-lab to review this app homepage from user psychology and behavior research perspectives.
```

```text
Use $ux-psych-lab to identify why users may drop off in this onboarding flow, then give P0/P1/P2 recommendations.
```

```text
Use $ux-psych-lab to design a lightweight research plan for this feature, including interview questions and usability test tasks.
```

In Claude Code, you may also try:

```text
/ux-psych-lab review this app flow from a user psychology perspective
```

Exact invocation may vary by agent client. The core requirement is that the client loads `SKILL.md`.

## Framework Sources

This skill adapts public UX and behavior-design frameworks, including:

- Nielsen Norman Group usability heuristics
- BJ Fogg Behavior Model
- Google HEART metrics
- Empathy mapping
- Apple Human Interface Guidelines
- Material Design onboarding, permissions, errors, empty states, and accessibility
- Microsoft inclusive design principles
- Baymard checkout and form UX research

See `skills/ux-psych-lab/references/source-index.md` for source links.

## License

MIT

---

## 中文说明

UX Psych Lab 是一个面向 AI coding/design agents 的 Agent Skill。它用于在 APP、产品和 UX 设计阶段，从用户心理与行为研究角度进行评审，并把洞察转化成具体的交互建议、设计建议和验证方案。

它适合放进 Codex、Claude Code 或其他支持 `SKILL.md` 的 agent skill 系统里使用。

## 它能做什么

- 评审 APP 页面、流程、原型和产品概念
- 分析用户动机、认知负荷、信任、情绪和行为阻力
- 改进 onboarding、转化、留存、表单、权限、空状态和错误状态
- 输出轻量研究计划、访谈问题、可用性测试任务和实验想法
- 使用 Fogg 行为模型、Nielsen 可用性启发式、Google HEART、同理心地图、Apple/Material 规范、包容性设计和 Baymard UX 研究等框架

## 仓库结构

```text
skills/
  ux-psych-lab/
    SKILL.md
    agents/
      openai.yaml
    references/
      psychology-principles.md
      research-methods.md
      design-review-playbook.md
      source-index.md
```

## 安装到 Codex

复制 skill 目录到 Codex skills 目录：

```bash
mkdir -p ~/.codex/skills
cp -R skills/ux-psych-lab ~/.codex/skills/
```

Windows PowerShell：

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.codex\skills"
Copy-Item -Recurse -Force ".\skills\ux-psych-lab" "$env:USERPROFILE\.codex\skills\"
```

## 安装到 Claude Code

Claude Code 支持 Agent Skills。可以安装为用户级 skill：

```bash
mkdir -p ~/.claude/skills
cp -R skills/ux-psych-lab ~/.claude/skills/
```

也可以安装到项目级目录：

```bash
mkdir -p .claude/skills
cp -R skills/ux-psych-lab .claude/skills/
```

## 使用示例

```text
用 $ux-psych-lab 从用户心理和行为研究角度评审这个 APP 首页。
```

```text
用 $ux-psych-lab 分析这个 onboarding 流程为什么可能流失用户，并给出 P0/P1/P2 建议。
```

```text
用 $ux-psych-lab 为这个功能设计轻量研究计划，包括访谈问题和可用性测试任务。
```

Claude Code 中也可以尝试：

```text
/ux-psych-lab review this app flow from a user psychology perspective
```

具体调用方式可能随 agent 客户端而异；核心是让客户端加载 `SKILL.md`。

## 参考框架

本 skill 整合并转译了以下公开方法论：

- Nielsen Norman Group usability heuristics
- BJ Fogg Behavior Model
- Google HEART metrics
- Empathy mapping
- Apple Human Interface Guidelines
- Material Design onboarding, permissions, errors, empty states, accessibility
- Microsoft inclusive design principles
- Baymard checkout and form UX research

来源链接见 `skills/ux-psych-lab/references/source-index.md`。

## 许可证

MIT
