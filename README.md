# Skill Memory

AI 对话记忆存储技能集合，帮助用户保存和管理与 AI 工具的对话历史。

## 当前能力

### Memory Trae

将 Trae IDE 对话内容存储到用户目录的记忆文件中。

**功能特点：**
- 按日期自动命名文件：`memory-YYYY-MM-DD.md`
- 存储位置：`~/.trae-cn/memory/`
- 支持追加写入，保留完整对话历史
- UTF-8 无 BOM 编码，确保中文兼容

**触发方式：**
- 输入 `/memory` 命令
- 说"保存对话记忆"、"存储对话内容"

## 未来扩展

本项目计划支持更多 AI 工具的对话记忆存储：

- **Memory Cursor** - Cursor IDE 对话记忆
- **Memory Copilot** - GitHub Copilot 对话记忆
- **Memory Claude** - Claude 对话记忆
- **Memory ChatGPT** - ChatGPT 对话记忆

## 安装使用

将技能目录复制到对应 AI 工具的技能目录下即可使用。

## License

本项目采用 MIT License 开源协议。
