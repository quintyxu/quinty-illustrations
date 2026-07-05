# Quinty Illustrations

> 把中文文章里的判断、流程、状态和隐喻，变成一张张白底、淡彩、温柔清爽的正文配图。
>
> 16:9 横版 | Quinty IP | 纯白手绘 | 短袖荷叶边 | 少量中文批注 | Codex Skill

---

## 这个仓库是什么

Quinty Illustrations 是一个 Codex Skill，用来指导 AI Agent 为中文文章、帖子、博客、Notion 文档和方法论内容生成正文配图。

它不是通用插画 prompt，也不是 PPT 信息图模板。它的核心目标是：先理解文章里的认知锚点，再把其中一个判断、流程、结构、状态或隐喻，变成一张有个人识别度、温柔清爽、适合放进正文的手绘解释图。

默认视觉 IP 是 **Quinty**：一个棕发大眼、浅蓝短袖露肩荷叶边上衣、小蓝色颈带、黄色半身裙、白色小鞋的 Q 版手绘少女。Quinty 不是头像贴纸，也不是站在角落里的装饰，而是正在认真整理、连接、指引文章核心意思的温柔讲解者。

一句话：**让 AI 不只是“配一张图”，而是把文章里的一个关键认知动作画出来。**

---

## 适合谁用

特别适合：

- 写中文文章，需要正文配图和文章插图的人
- 做知识型内容、方法论内容、AI 工作流内容的人
- 想把抽象判断画成具体隐喻的人
- 想建立个人品牌视觉 IP 的创作者
- 想要一种比 PPT 信息图更轻、更温柔、更有识别度的配图风格的人
- 用 Codex 做内容生产，希望稳定复用一套视觉语言的人

不适合：

- 想要商业 KV、品牌海报或精致广告插画的人
- 想要传统 PPT 信息图、复杂架构图或流程图的人
- 想要写实人物肖像、复杂二次元或 3D 角色的人
- 想把大量正文、长段解释或完整课程页塞进一张图里的人
- 需要严格可编辑矢量源文件的人

---

## 它会产出什么

默认输出：

- 16:9 横版正文配图
- 一篇文章的 4-8 张 shot list
- 每张图的主题、核心意思、结构类型、Quinty 动作和中文标注建议
- 最终 PNG 图片，保存到 workspace 的 `assets/<article-slug>-illustrations/`

默认不输出：

- PPTX / PDF / Keynote
- SVG / HTML / Canvas 可编辑图
- 商业海报或封面 KV
- 大段文字型信息图

---

## 视觉风格

这个 skill 默认使用 Quinty 温柔手绘正文配图风格：

- 纯白背景，不要纸纹、米色、阴影、渐变
- 黑色细线手绘线稿，轻微抖动
- 柔和淡彩 / 水彩 / 马克笔上色质感
- 大量留白，主体只占画面约 40%-60%
- 少量短中文手写批注
- 一张图只表达一个核心动作、结构、状态或隐喻
- Quinty 必须参与核心动作，不能只是装饰
- 温柔、明亮、清爽、有陪伴感，但不幼稚、不商业

Quinty 固定形象：

- 棕色侧分头发，后方自然收起，发尾微卷
- 大而有高光的棕色眼睛
- 自然微笑和柔和腮红
- 浅蓝短袖露肩荷叶边上衣
- 小蓝色颈带或领圈
- 黄色及膝半身裙
- 白色小鞋

---

## 示例效果

### 信息整理

![信息整理](examples/images/01-organize-ideas.png)

### 承接路径

![承接路径](examples/images/02-handoff-path.png)

### 方法分层

![方法分层](examples/images/03-method-layers.png)

### 信任建立

![信任建立](examples/images/04-trust-evidence-bridge.png)

### 内容复用

![内容复用](examples/images/05-content-repurpose.png)

### 常见坑

![常见坑](examples/images/06-common-pitfalls.png)

### 人和 AI 协作

![人和 AI 协作](examples/images/07-human-ai-collaboration.png)

### 想法点亮

![想法点亮](examples/images/08-light-up-idea.png)

这些图片是风格校准样例，不是构图模板。使用时应该从当前文章重新发明隐喻，不要照抄旧案例的物件和构图。

---

## 安装

复制 skill 到 Codex skills 目录：

```bash
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
cp -R ./quinty-illustrations "${CODEX_HOME:-$HOME/.codex}/skills/"
```

安装后，在 Codex 里使用：

```text
Use $quinty-illustrations 为这篇中文文章设计并生成几张 Quinty 温柔手绘正文配图。
```

---

## 怎么用

### 只做配图规划

```text
Use $quinty-illustrations 先不要生图。
请分析下面这篇文章哪里值得配图，输出 5 张左右的 shot list。
每张图写清楚：放在哪段后、主题、核心意思、结构类型、Quinty 在做什么、建议中文标注词。

<粘贴文章>
```

### 直接生成正文配图

```text
Use $quinty-illustrations 把下面这篇文章生成 4 张 Quinty 温柔手绘正文配图。
要求：16:9 横版、纯白背景、淡彩手绘、少量短中文手写批注。

<粘贴文章>
```

### 为单个概念生成一张图

```text
Use $quinty-illustrations 为“信任不是喊出来的，而是一块证据一块证据铺过去”生成一张正文配图。
画面要温柔清爽，Quinty 必须承担核心动作。
```

### 修正服装

```text
Use $quinty-illustrations 帮我编辑这张图。
保持构图不变，只把 Quinty 的服装修正为：浅蓝短袖露肩荷叶边上衣、小蓝色颈带、黄色半身裙、白色小鞋。
```

更多示例见 [examples/prompts.md](examples/prompts.md)。

---

## 工作流程

这个 skill 的流程是：

1. 读取文章、Markdown、Notion 内容、截图或用户给的主题
2. 提炼核心观点、认知转折、流程结构和适合视觉化的段落
3. 先输出 shot list：每张图只选一个认知锚点
4. 为每张图选择结构类型：流程、信息整理、前后对比、方法分层、路径引导、概念隐喻、小漫画分镜或系统协作
5. 重新发明一个温柔、低复杂度、有记忆点的物理隐喻
6. 让 Quinty 承担核心动作
7. 每张图单独调用图像模型生成
8. 按 QA checklist 检查：白底、留白、Quinty 动作、服装稳定、中文标注、非 PPT 感、非旧案例复刻
9. 保存最终 PNG，并报告用途和路径

---

## 目录结构

```text
.
├── README.md
├── examples/
│   ├── images/
│   │   ├── 01-organize-ideas.png
│   │   ├── 02-handoff-path.png
│   │   └── ...
│   └── prompts.md
└── quinty-illustrations/
    ├── SKILL.md
    ├── agents/
    │   └── openai.yaml
    ├── assets/
    │   └── examples/
    └── references/
        ├── style-dna.md
        ├── quinty-ip.md
        ├── composition-patterns.md
        ├── prompt-template.md
        └── qa-checklist.md
```

真正需要安装到 Codex 的是子目录：

```text
quinty-illustrations/
```

根目录的 README 和 examples 是 GitHub 分享文档。

---

## 注意事项

- 图片里的中文文字越短越稳定。
- 每张图只讲一个核心结构，不要把文章做成说明书。
- Quinty 必须承担核心动作；如果去掉 Quinty 画面仍然完全成立，说明她太装饰了。
- 服装要稳定：浅蓝短袖露肩荷叶边上衣、小蓝色颈带、黄色半身裙、白色小鞋。
- 示例图只用于校准线条密度、留白、颜色克制和 Quinty 参与方式，不要复刻构图。
- AI 图像模型可能出现错字、幻觉标签、风格漂移、服装跑偏或多余标题，生成后需要检查。
- 如果中文错字严重，优先减少标注词并重生成。

---

## License

MIT License.
