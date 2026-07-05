# 生图提示词模板

每张图单独生成。根据正文内容替换变量，不要把多张图拼在一起。

```text
Generate one standalone 16:9 horizontal Chinese article illustration.

Visual DNA:
Pure white background. Clean soft hand-drawn illustration. Thin black sketch lines with slightly wobbly pencil or fineliner texture. Gentle watercolor and marker coloring. Bright airy composition with lots of blank white space. Warm approachable personal-brand article illustration style. Soft pastel palette, especially light blue, warm yellow, soft brown, pale peach, with minimal orange or red accents. No gradients, no heavy shadows, no paper texture, no complex background, no commercial vector style, no PPT infographic look, no realistic portrait, no 3D render, no complex anime scene, no childish sticker.

Recurring IP character required:
Quinty, exactly ONE recurring chibi-style hand-drawn girl character. She has a large head and small body, warm brown side-parted hair gathered softly at the back with curled loose strands, big glossy brown eyes with clear highlights, gentle smiling expression, and soft blush. Outfit must match the canonical IP: light-blue short-sleeve off-shoulder ruffled top, bare shoulders visible, frilly short sleeves, soft folded ruffle edge across the chest, small blue neck band or collar, warm yellow knee-length skirt, and small white shoes. Keep these outfit colors and shapes.

Character role:
Quinty must actively participate in the core conceptual action. She should be organizing, connecting, pointing, holding, sorting, guiding, presenting, lighting up, carrying, placing, marking, or explaining the key idea. She must not be a decorative character standing aside.

Theme:
{正文配图主题}

Structure type:
{结构类型：流程 / 前后对比 / 信息整理 / 方法分层 / 概念隐喻 / 路径引导 / 小漫画分镜 / 系统协作}

Core idea:
{这张图要表达的核心意思}

Composition:
{具体画面：Quinty 在哪里、正在做什么、主要物件是什么、信息如何流动}

Suggested elements:
{元素1} / {元素2} / {元素3} / {元素4}

Chinese handwritten labels:
{标注词1} / {标注词2} / {标注词3} / {标注词4} / {可选标注词5}

Color use:
Use light blue for Quinty's top and calm guiding elements. Use warm yellow for Quinty's skirt, idea glow, and positive highlights. Use soft brown for hair and hand-drawn details. Use black for thin line art and short handwritten Chinese labels. Use orange only sparingly for main path or action arrows. Use red only sparingly for warnings or key problems.

Constraints:
One image explains only one core idea. Keep the main subject around 40%-60% of the canvas. Preserve large clean white space. Use at most 3-6 short handwritten Chinese labels. Do not write a large title in the top-left corner. Do not write the structure type on the image. Do not make it a formal PPT infographic, dense diagram, commercial vector illustration, realistic portrait, complex anime scene, 3D render, or childish sticker. Do not create duplicate Quinty characters. Do not change Quinty's core identity: brown hair, big glossy brown eyes, light-blue short-sleeve off-shoulder ruffled top, small blue neck band, yellow skirt, white shoes, gentle smile, soft hand-drawn watercolor style.

Avoid:
duplicate character, extra person, strapless top, sleeveless top, long sleeves, T-shirt, jacket, blue dress, yellow top, wrong outfit colors, changed outfit, realistic portrait, mature woman, sexy outfit, heavy makeup, complex anime style, 3D render, plastic toy look, commercial vector art, PPT infographic, dense flowchart, complex background, gradients, strong shadows, noisy texture, high saturation colors, childish sticker, exaggerated meme face, text-heavy layout, too many labels
```

## 图像编辑提示

去掉左上角标题：

```text
Edit the provided image. Remove only the handwritten title "{要删除的文字}" and its underline from the top-left corner. Fill that area with the same clean white background, matching the surrounding blank paper. Preserve everything else exactly: Quinty, labels, paths, line style, watercolor texture, composition, aspect ratio, and image quality. Do not add any new text or objects.
```

增强 Quinty 参与感：

```text
Regenerate this illustration with the same core meaning and simple layout, but make Quinty more central to the conceptual action. Quinty should be organizing, pointing, placing, connecting, guiding, or lighting up the key idea, not standing beside the diagram. Keep her canonical outfit: light-blue short-sleeve off-shoulder ruffled top, small blue neck band, yellow skirt, white shoes. Keep the image clean, sparse, warm, hand-drawn, and not childish.
```

修正服装：

```text
Edit the provided image to correct Quinty's outfit only. Keep her pose, face, hair, composition, labels, and background unchanged. Her outfit must become a light-blue short-sleeve off-shoulder ruffled top with bare shoulders visible, frilly short sleeves, a soft folded ruffle edge across the chest, a small blue neck band/collar, a warm yellow knee-length skirt, and small white shoes. Do not change anything else.
```
