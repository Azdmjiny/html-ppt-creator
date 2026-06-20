# HTML PPT Creator

一个专注于生成 HTML 幻灯片演示的 Codex Skill。

它可以根据主题、需求说明、文章、大纲或数据，制作可直接在浏览器打开的 HTML PPT。默认产物是一个自包含的 `presentation.html`，不需要安装依赖或运行构建命令。

## 功能

- 根据自然语言要求规划并制作完整演示
- 默认生成可离线打开的单文件 HTML
- 采用 16:9 舞台，适合投屏和浏览器全屏演示
- 支持键盘、点击、触控滑动和全屏导航
- 提供页码、进度提示和 URL Hash 定位
- 支持打印或导出为横向 PDF
- 内置响应式缩放、减少动态效果和基础无障碍处理
- 包含视觉设计、内容结构和浏览器验收规范
- 可以编辑已有 HTML 演示，并尽量保持原有设计语言

这个 Skill 只处理 HTML PPT，不包含口播稿、TTS、音频、录屏、视频时间线或后期制作流程。

## 安装

将仓库克隆到 Codex 的个人 Skills 目录：

```bash
git clone https://github.com/Azdmjiny/html-ppt-creator.git ~/.codex/skills/html-ppt-creator
```

如果 Codex 已经打开，请重新开启一个会话，让新 Skill 被重新发现。

## 使用

在 Codex 中显式调用：

```text
$html-ppt-creator 帮我制作一个关于 AI Agent 工作流的 10 页中文 HTML 演示，深色科技风。
```

也可以提供更具体的要求：

```text
$html-ppt-creator
把下面的产品发布材料整理成一份面向管理层的 HTML PPT：
- 8 页以内
- 强调关键数据和商业影响
- 使用公司蓝色作为主色
- 最后一页给出三个行动建议
```

```text
$html-ppt-creator
修改 presentation.html：压缩第 4 页文字，重做第 6 页对比图，并检查手机和投影尺寸下是否溢出。
```

## 默认产物

默认生成：

```text
presentation.html
```

其中包含内联 CSS 和 JavaScript，可以直接双击打开。只有在用户明确要求，或项目确实需要大量本地素材和复杂逻辑时，才会拆成多文件项目。

## 交互方式

| 操作 | 功能 |
|---|---|
| `→` / `↓` / `Space` / `PageDown` | 下一页 |
| `←` / `↑` / `PageUp` | 上一页 |
| `Home` | 第一页 |
| `End` | 最后一页 |
| `F` | 进入或退出全屏 |
| 点击左右区域 | 前后翻页 |
| 左右滑动 | 触屏翻页 |

## 目录结构

```text
html-ppt-creator/
├── SKILL.md                 # Skill 工作流和输出约束
├── agents/
│   └── openai.yaml          # Codex 界面元数据
├── assets/
│   └── starter.html         # 单文件 HTML 演示脚手架
└── references/
    └── QUALITY.md           # 内容、视觉、交互和 QA 规范
```

## 设计原则

- 一页只承担一个主要表达任务
- 根据关系选择视觉形式，而不是把所有内容塞进卡片
- 优先使用真实内容、数据图表、SVG 和有意义的图示
- 保持清晰的信息层级、充足留白和远距离可读性
- 避免模板化的紫色渐变、过量玻璃面板、无意义装饰和伪数据
- 内容放不下时优先精简或拆页，不靠缩小字号硬塞
- 交付前检查每一页的溢出、导航、打印、离线使用和控制台错误

## 更新

如果通过 Git 克隆安装，可以这样更新：

```bash
git -C ~/.codex/skills/html-ppt-creator pull
```
