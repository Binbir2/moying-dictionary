# 末影·Dictionary

> 仓库名：`moying-dictionary`

一份面向 **AI 通识课** 的单文件提示词词典：打开 `index.html` 即可使用，无需安装、无需联网、无需构建。

- **568 条词条**，按「语言 / 代码 / 图像」三大类组织，二级分类可折叠
- **7 套完整模板**（通用写作 / 教学讲解 / 总结与分析 / 代码生成 / 代码审查与调试 / 图片生成 / 视频生成）
- **拖入即用**：把词条拖进模板槽位（或点卡片「＋」），自动归类到合适槽位并扩写成要求
- **自动补全**：没填或写得太简略的槽位会自动补全成完整要求，生成结果直接可用，也可随时手动改写
- **目标模型适配**：豆包 / DeepSeek / 通义千问 / Kimi / GPT / Claude / Gemini，以及即梦、Midjourney、Stable Diffusion、可灵、Sora 等，按各自习惯重排提示词
- **Apple 风格界面**：毛玻璃吸顶栏、胶囊分段标签、卡片与面板过渡，适配 `prefers-reduced-motion`，手机端工作区变为底部抽屉
- 内置全文搜索（`/` 聚焦、`Esc` 清空、多关键词空格分隔、命中高亮），刷新后保留模板工作区状态

## 内容结构

| 大类 | 词条数 | 内容 |
| --- | --- | --- |
| 语言 | 150 | 提示词技术、任务类型、内容风格、修辞与写作手法、论证与说明方法、结构与格式、约束与边界、安全与质量、语言与写作术语 |
| 代码 | 120 | 任务类型、语言与环境、技术栈与框架、质量约束、安全专题、输出形式、角色与风格、调试与验证、工程实践、算法与数据结构、编程概念术语 |
| 图像 | 298 | 图片生成（构图、画风、光影、色彩与配色、滤镜与特效、摄影参数、光学效应、语法）、视频生成（镜头运动、景别、动作、动态细节、特效与转场、画风、声音设计等）、UI 与设计（设计风格、布局与原则、工具与技术、动效与交互、色彩与无障碍） |

## 参考来源

词条释义与示例参考了以下公开文档与研究：

- Prompt Engineering Guide（DAIR.AI）— https://www.promptingguide.ai/
- OpenAI Prompt Engineering Guide — https://platform.openai.com/docs/guides/prompt-engineering
- Anthropic Prompt Engineering Overview — https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/overview
- Learn Prompting — https://learnprompting.org/
- Midjourney Docs — https://docs.midjourney.com/
- Prompts.chat — https://prompts.chat/
- Apple Human Interface Guidelines、Google Material Design、Microsoft Fluent Design、W3C WCAG、OWASP Top 10、MDN、CSS 规范等

论文类条目在卡片「参考 · 出处」中标注作者与年份（如 Wei et al. 2022、Yao et al. 2023、Dhuliawala et al. 2023、Gao et al. 2022 等）。

## 使用与部署

- 直接下载 `index.html`，双击用浏览器打开即可。
- 可托管到任意静态空间：在仓库 Settings → Pages 选择 `main` 分支根目录，即可得到在线地址。
- 本词典为基础教学用途整理，商用前请自行核对各来源的许可条款。
