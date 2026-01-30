# 🐙 GitHub Trending 飞书智能推送 (AI 深度分析版)

![n8n](https://img.shields.io/badge/Platform-n8n-orange) ![LLM](https://img.shields.io/badge/AI-DeepSeek-blue) ![Feishu](https://img.shields.io/badge/Bot-Feishu-blue)

**让 GitHub 每日热榜真正变咸鱼翻身的利器！** 
不再只是冷冰冰的项目链接，本自动化流程结合了 **GitHub API** 与 **DeepSeek AI**，为你提供带有“人味”的项目深度解读。

## ✨ 核心特性
- 🚀 **深潜抓取**：不只是爬取 Trending 列表，而是通过 GitHub API 深度获取项目的官方描述。
- 🤖 **AI 深度分析**：利用 DeepSeek 模型，实时生成通俗易懂的“大白话”项目总结，彻底告别看不懂的技术黑话。
- 🔗 **互动卡片**：精致的飞书互动卡片展示，标题直跳 GitHub，拒绝冗余。
- ⏰ **定时推送**：支持 Cron 定时（默认每天上午 9 点），让你每天开启元气满满的技术早晨。

## 🛠️ 技术架构
- **n8n**: 负责整个流程的编排与逻辑流转。
- **GitHub API**: 获取项目详细原始数据，解决 AI 知识库滞后问题。
- **DeepSeek AI**: 负责将晦涩的英文简介转换为直白的中文总结。
- **飞书机器人**: 最终的消息触达平台。

## 🚀 快速上手
1. **获取 API Key**：
   - 获取 [DeepSeek API Key](https://platform.deepseek.com/)。
   - 在飞书开发者后台创建自建应用，获取 `App ID` 和 `App Secret`，并获取群聊 `Chat ID`。
2. **导入工作流**：
   - 下载 `workflows/github_trending_feishu_v1.json`。
   - 在 n8n 控制台点击 `Import from File` 导入。
3. **配置参数**：
   - 在 `Get Token` 节点填入飞书凭据。
   - 在 `AI Summarize` 节点填入 DeepSeek API Key。
   - 在 `Build Final Card` 节点修改 `receive_id` 为你的飞书群 ID。
4. **激活**：点击右上角 `Active`，搞定！

## 📸 运行预览
> 请查看项目目录下的运行截图，感受 AI 深度分析的魅力。

## ⚖️ 许可证
MIT License.
