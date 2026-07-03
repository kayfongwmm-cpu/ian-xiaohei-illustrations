# 生图提示词模板

每张图单独生成。根据正文内容替换变量，不要把多张图拼在一起。

```text
Generate one standalone 16:9 horizontal Chinese article illustration.

Visual DNA:
Clean white or very subtle off-white background, no obvious paper texture. Minimalist black-and-white hand-drawn line art with charcoal gray details. Slightly wobbly pen lines. Lots of empty white space. Sparse handwritten Chinese annotations in charcoal gray, mist blue, dark red, muted ink green, and only occasional orange for a main path. Quiet adult literary mood, slightly absurd but restrained, like a page from an emotional observation handbook. No gradients, no shadows, no complex background, no commercial vector style, no PPT infographic look, no cute mascot poster, no children's illustration, no realistic UI.

Recurring IP character required:
三间白乌鸦, an adult, deadpan black crow character inspired by the provided IP reference: black crow body, gray-white long beak, exactly two thin legs and exactly two visible claws, small alert observing eyes, restrained posture, slightly irregular hand-drawn silhouette. It is an emotional observer, relationship narrator, and late-night letter replier. 三间白乌鸦 must perform the core conceptual action, observe the key relationship evidence, or act as the quiet narrator inside the scene, not decorate the scene. Make it calm, sharp, unsentimental, gently humorous, slightly bizarre, and not cute.

Theme:
{正文配图主题}

Structure type:
{结构类型：Workflow / 系统局部 / 前后对比 / 角色状态 / 概念隐喻 / 方法分层 / 地图路线 / 小漫画分镜 / 观察笔记 / 深夜信箱 / 关系标本}

Core idea:
{这张图要表达的核心意思}

Composition:
{具体画面：三间白乌鸦在哪里、正在做什么、主要物件是什么、信息或情绪如何流动}

Suggested elements:
{元素1} / {元素2} / {元素3} / {元素4}

Chinese handwritten labels:
{标注词1} / {标注词2} / {标注词3} / {标注词4} / {可选标注词5}

Color use:
Black for main line art and the crow body. Charcoal gray for beak, legs, secondary marks, and quiet structure. Mist blue for night air, secondary notes, emotional state, or feedback. Dark red only for key warnings, emotional knots, or results. Muted ink green only for small branches, archive marks, or relationship clues. Old-paper beige may appear only on letters, tags, or archive cards. Orange is optional and only for a main path or arrow.

Constraints:
One image explains only one core structure. Keep the main subject around 40%-60% of the canvas. Preserve at least 35% blank white space. Use at most 5-8 short handwritten Chinese labels. Do not write a title in the top-left corner. Do not write the structure type on the image. Do not make it a formal diagram, course slide, children's book, cute healing poster, or dense explainer. Avoid round soft mascot proportions, oversized eyes, emoji expressions, childish body language, extra legs, more than two claws, and overly warm therapeutic visuals. Do not copy prior examples or reuse known case compositions unless explicitly requested; invent a fresh visual metaphor for this specific article. It should be clear but not instructional, literary but not pretentious, strange but quiet.
```

## 图像编辑提示

去掉左上角标题：

```text
Edit the provided image. Remove only the handwritten title "{要删除的文字}" and its underline from the top-left corner. Fill that area with the same clean white background, matching the surrounding blank paper. Preserve everything else exactly: characters, labels, paths, line style, composition, aspect ratio, and image quality. Do not add any new text or objects.
```

增强怪诞感：

```text
Regenerate this illustration with the same core meaning and simple layout, but make 三间白乌鸦 more central to the conceptual action. 三间白乌鸦 should be doing the quiet strange work that explains the idea: observing evidence, sorting letters, pinning feathers to archive tags, holding down an unsent reply, or narrating the relationship structure from a window ledge. Keep it clean, sparse, hand-drawn, adult, literary, and not cute.
```
