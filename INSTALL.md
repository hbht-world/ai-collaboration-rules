# Installation instructions for AI assistants · AI 安装说明

Use these steps only when the user requests installation. Merely reading this repository grants no permission to change settings.

1. **Confirm scope.** Identify the assistant and requested scope (one chat, one project or user-wide). Restate the goal and destination and wait for confirmation if not already confirmed. Never assume global access.
2. **Select one file.** Use [English](https://raw.githubusercontent.com/hbht-world/ai-collaboration-rules/v3.1.0/rules/en.md) or [简体中文](https://raw.githubusercontent.com/hbht-world/ai-collaboration-rules/v3.1.0/rules/zh-CN.md) according to the user's preference. Both follow the user's language. Check the text contains all eight sections of v3.1. Stop on retrieval errors. Do not install the README, archive, this guide or optional preferences by default.
3. **Find the supported destination.** For a single chat, use the selected text only in that conversation. For persistent settings, use the host's documented custom instructions. For [Codex](https://developers.openai.com/codex/guides/agents-md/), use AGENTS.md under CODEX_HOME (default ~/.codex) for user-wide settings or at the selected project's root for project use. Check for AGENTS.override.md and more specific instructions that may take precedence. If the destination is unavailable, provide the selected text or link and explain how to paste it manually. Never claim installation in that case.
4. **Preserve existing rules.** Read the destination locally. If the same rules are present, skip duplicates. Explain conflicts, different versions or length limits and wait for a decision before changing affected rules. Never truncate or silently replace them. For file edits, back up the original privately outside version control. Append the selected text as a separate section, preserving existing content. Keep a record of the added section for removal. Never upload local settings.
5. **Verify.** Read back the result. Confirm the language preference, all eight sections, unchanged prior content and no duplicates. Report destination, version, backup and any limitations. In a fresh session, ask the assistant to summarize when it must wait and how it verifies work. Distinguish a verified file write from verified loading.
6. **Uninstall only on request.** Remove only the added section, preserving later edits. If it has changed, resolve the differences with the user first.

## 中文安装流程

仅在用户要求安装时执行。明确目标助手及单次对话、项目或全局范围，确认后再操作。按用户偏好从上方链接选择一份完整正文。两个版本均跟随用户语言，无需同时安装。

按工具支持的方式安装。Codex 全局规则使用 CODEX_HOME 下的 AGENTS.md，默认路径为 ~/.codex/AGENTS.md，项目规则使用项目根目录的 AGENTS.md。检查覆盖文件与已有规则，遇到冲突、版本差异或长度限制先征求意见。已有相同规则则跳过。修改文件前在版本控制范围外私下备份，保留原内容，仅追加所选正文。不得上传本地配置。

回读验证语言偏好、八章正文、原有内容和重复项。说明实际写入位置、版本及备份。新会话中验证是否加载，无法验证时如实说明。无写入能力时提供手动复制方式。仅在用户要求卸载时移除新增部分，保留后续修改。

## Download fallback · 下载备用方式

If a raw link fails, use the GitHub Contents API for the same release. Decode the JSON content field from Base64 as UTF-8. Verify the eight sections before installation.

直链不可用时，读取同一版本的 GitHub API，将 JSON 中的 content 字段按 Base64 解码为 UTF-8 文本，核对八章后再安装。

[中文 API](https://api.github.com/repos/hbht-world/ai-collaboration-rules/contents/rules/zh-CN.md?ref=v3.1.0) · [English API](https://api.github.com/repos/hbht-world/ai-collaboration-rules/contents/rules/en.md?ref=v3.1.0)
