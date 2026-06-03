# Humanizer-zh

中文 AI 写作去痕 Agent Skill。它用于识别并改写 AI 生成文本中常见的机械痕迹，让中文内容更自然、更像真人写作。

本仓库是一个合并版：基于 `op7418/Humanizer-zh` 主线和当前 open PR 整理而成，采用模块化 `references/` 结构，并补入 42 种模式、二次审计、语气校准、URL 原文获取和中文标点保留规则。

## 适用场景

- 润色 AI 生成的中文文章、说明文、邮件、报告和社媒文案
- 检查文本是否有明显 AI 味
- 按用户写作样本做语气校准
- 处理公开 URL、GitHub raw 文档或 PDF 中的文本
- 保留中文标点，避免中文内容被改成英文标点风格

## 安装

### npx 安装

```bash
npx skills add https://github.com/tianpeng-dev/Humanizer-zh.git
```

### Git 克隆

```bash
git clone https://github.com/tianpeng-dev/Humanizer-zh.git ~/.claude/skills/humanizer-zh
```

### 手动安装

下载或克隆本仓库后，将整个 `Humanizer-zh` 文件夹放到 Agent 的 skills 目录中。常见路径：

```text
macOS/Linux: ~/.claude/skills/humanizer-zh/
Windows:     %USERPROFILE%\.claude\skills\humanizer-zh\
```

## 使用方式

直接描述你的需求即可：

```text
帮我检查这段文字有没有 AI 味，并改得自然一点：

[粘贴文本]
```

也可以显式指定技能：

```text
使用 humanizer-zh 技能处理这段文本：

[粘贴文本]
```

如果你有自己的写作样本，可以一起给出：

```text
请按我的语气改写下面这段话。
我的写作样本是：[样本]
待处理文本是：[文本]
```

## 核心能力

### 42 种 AI 写作模式

| 类别 | 覆盖内容 |
|------|----------|
| 内容层面 | 夸大象征意义、知名度强调、肤浅分析、宣传语言、模糊归因、公式化挑战章节 |
| 语言层面 | AI 高频词、系动词回避、否定排比、三段式法则、同义词循环、虚假范围 |
| 风格层面 | 破折号滥用、粗体滥用、内联标题列表、标题大小写、表情符号、弯引号 |
| 交流层面 | 对话痕迹、知识截止免责声明、谄媚语气、填充短语、过度限定、空洞结论 |
| 扩展层面 | 空心强化词、推理链痕迹、确认循环、过度结构化、情感平线、标签堆叠、中文标点替换等 |

### 二次审计

处理流程不是一次性改写，而是：

1. 识别 AI 痕迹
2. 输出初稿
3. 自问“下面这段文字有什么明显的 AI 生成痕迹？”
4. 修掉残留问题
5. 输出终稿

### 语气校准

当用户提供写作样本时，技能会先分析：

- 句子长度
- 选词习惯
- 段落开头方式
- 标点偏好
- 常用短语
- 过渡方式

然后按样本风格改写，而不是只做通用润色。

### URL 原文获取

当输入是公开 URL 时，技能会先抓取内容，再执行标准改写流程。支持网页、GitHub raw 文件、公开 `.txt` / `.md` 文档和部分 PDF。

需要登录、受 Cloudflare 保护或无法公开访问的页面，仍需要用户直接粘贴文本。

### 中文标点保留

技能会避免把中文文本改成英文标点，例如：

```text
错误：这个问题很重要. 我来帮你分析: 首先, 检查配置文件;
正确：这个问题很重要。我来帮你分析：先检查配置文件；
```

## 文件结构

```text
Humanizer-zh/
├── SKILL.md
├── README.md
├── LICENSE
└── references/
    ├── content-patterns.md
    ├── language-patterns.md
    ├── style-patterns.md
    ├── communication-patterns.md
    ├── extended-patterns.md
    ├── severity.md
    ├── lexicons.md
    ├── workflow-guides.md
    └── scoring.md
```

`SKILL.md` 只保留核心规则、流程和参考文件索引。具体模式、词表、评分和示例放在 `references/` 中，便于 Agent 按需读取，减少上下文占用。

## 示例

### 输入

```text
好问题！在当今快速发展的技术格局中，这款产品作为公司致力于创新的有力证明，提供了无缝、直观和强大的用户体验。此外，它不仅仅是一次升级，而是一次真正意义上的革命。首先, 它提升效率; 其次, 它增强协作; 最后, 它赋能团队.
```

### 输出

```text
这次升级主要改了三件事：页面加载更快，协作入口更清楚，后台批量处理少点等待。团队不用重新学一套流程，原来的操作路径基本还在。

真正有用的是它把几个重复步骤合并了。以前要来回点四五次，现在一次就能完成。省下来的时间不算夸张，但每天都用的话，差别能感觉到。
```

## 质量评分

改写完成后，可从 5 个维度打分，每项 10 分，总分 50 分：

| 维度 | 检查点 |
|------|--------|
| 直接性 | 是否直接陈述事实，还是绕圈宣告 |
| 节奏 | 句子长度是否有变化 |
| 信任度 | 是否尊重读者，不做过度解释 |
| 真实性 | 是否像真人表达 |
| 精炼度 | 是否还有可删减内容 |

评分参考：

- 45-50：优秀，基本去除 AI 痕迹
- 35-44：可用，但还有明显优化空间
- 低于 35：需要重新修订

## 合并来源

本仓库参考并合并了以下项目和资料：

- [op7418/Humanizer-zh](https://github.com/op7418/Humanizer-zh)
- [blader/humanizer](https://github.com/blader/humanizer)
- [hardikpandya/stop-slop](https://github.com/hardikpandya/stop-slop)
- [conorbronsdon/avoid-ai-writing](https://github.com/conorbronsdon/avoid-ai-writing)
- [Wikipedia: Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing)

## 兼容工具

- [Claude Code](https://claude.com/product/claude-code)
- [AdaL](https://sylph.ai/adal)
- 其他支持 Agent Skills / SKILL.md 的工具

## 验证

已通过以下检查：

- `skills add --list` 能识别 `humanizer-zh`
- `skills use` 能加载 `SKILL.md` 和 supporting files
- `SKILL.md` frontmatter 可解析
- `references/` 文件路径完整
- 模式 1-42 均存在
- 无 Git 冲突标记

## 许可

MIT License
