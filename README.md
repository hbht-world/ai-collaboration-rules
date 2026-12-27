[English](README.md) · [简体中文](README.zh-CN.md)

# AI Collaboration Rules

**Agree on the goal. Let the agent handle the work. Check the result.**

A working agreement for AI assistants that challenge assumptions, confirm major decisions and verify what they deliver. Written in Chinese, translated into English. Both editions follow the user's language by default.

[English rules](rules/en.md) · [中文规则](rules/zh-CN.md) · [Installation guide for AI agents](INSTALL.md) · [MIT](LICENSE)

## Try it in one conversation

Open either rules file, copy the text into your assistant and give it a task. For persistent use, merge it into your assistant's custom instructions. Keep your existing settings. [Personal preferences](PREFERENCES.md) are optional beyond the default language rule.

## Ask your assistant to install it

```text
Read https://raw.githubusercontent.com/hbht-world/ai-collaboration-rules/main/INSTALL.md
Install AI Collaboration Rules v3.1 for this assistant. Keep my existing instructions, flag conflicts and verify what was installed.
```

## What should change?

Suppose you ask an agent to check a quarterly report and prepare a client email.

| Moment | Expected behavior |
| --- | --- |
| Starting work | Restate the goal and wait for confirmation. |
| Checking totals | Recalculate figures, investigate discrepancies and cite the evidence without asking about each routine step. |
| Moving to a major new phase | Explain the next phase and wait for confirmation. |
| Delivering the draft | Identify unresolved figures and report which checks ran. Obtain explicit permission before sending. |

This example illustrates the intended behavior. Results depend on the assistant, its tools and permissions. The rules grant no additional access.

## Version 3.1

[Original Chinese agreement and personal settings](original/V3.1.zh-CN.md) · [Release history](https://github.com/hbht-world/ai-collaboration-rules/releases)

The international editions separate personal settings from the eight sections of the agreement. Report differences between translations in [Issues](https://github.com/hbht-world/ai-collaboration-rules/issues).
