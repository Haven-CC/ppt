---
name: ppt方案规划
description: Use only when the user explicitly invokes $ppt方案规划 to turn rough ideas, topics, customer needs, company/product introductions, or solution proposals into a confirmed presentation outline, then modify selected original PPT template pages with concise polished text, preserve the template style, and optionally produce a matching speech script.
---

# PPT 方案规划

This skill turns the user's rough topic and intent into a clear proposal deck. It is a planning-to-PPT workflow, not a generic writing skill.

The preferred output style is: use the original PPT template pages, change only the necessary text, keep the existing visual style, make the on-slide text shorter and more polished, and provide a matching speech script when useful.

## Template Library Setup

- Use the PPT template library provided by the user or available in the current workspace.
- If no template library path is known, ask the user for the folder that contains their `.pptx` template files.
- Recommended template index: `模板索引/manifest.json`
- Recommended thumbnail folder: `模板索引/thumbnails`
- Recommended output folder: `输出`

Do not overwrite original template files. Read and copy from templates only. Save generated decks to the output folder unless the user gives another destination.

When building an index, keep it beside the user's template library. Do not copy large PPT template files into the skill folder.

## Trigger Rule

Use this skill only when the user explicitly writes `$ppt方案规划`.

If the user asks for a proposal deck without the keyword, mention that this global workflow can be triggered with `$ppt方案规划`, then continue with the best available normal PPT workflow if needed.

## Default Workflow

Always follow this sequence:

1. Understand the request.
2. Complete the proposal logic.
3. Give the user a structure draft for confirmation.
4. After confirmation, recommend slide count and page structure.
5. Match suitable original template pages.
6. Modify template text with concise polished wording while preserving the existing visual style.
7. Generate the PPT deck and, by default for sales/product/company/customer proposals, a matching speech script.
8. Verify content and visuals.

Do not jump directly into PPT production before the user confirms the structure draft.

## Phase 1: Understand and Complete the Proposal

Start from the user's topic, rough notes, audience, and intended use. Infer what can be inferred. Ask only for missing information that materially affects the deck.

The first response should include:

- Proposal goal
- Target audience
- Use scenario
- Core message
- Suggested slide count
- Page-by-page draft with title and key point
- Missing information that blocks production, if any

The proposal type is decided from the user's input each time. Do not force the deck into CNC, company introduction, or product introduction unless the content clearly points there.

## Phase 2: Structure Confirmation

Before touching PPT files, ask the user to confirm the structure draft.

If the user says the direction is OK, proceed. If the user changes the direction, revise the structure first and confirm again.

## Phase 3: Template Page Matching

Before selecting pages, inspect `模板索引\manifest.json`. If the index is missing or stale, rebuild or refresh a lightweight index from the PPT files before choosing pages.

Recommended page list format:

```text
第 1 页：封面 -> 推荐模板：xxx.pptx 第 x 页 -> 原因：适合做高端方案开场
第 2 页：客户痛点 -> 推荐模板：xxx.pptx 第 x 页 -> 原因：适合展示 3-4 个核心问题
```

Use these first-version categories:

- 封面
- 目录
- 章节页
- 公司介绍
- 产品介绍
- 痛点分析
- 解决方案
- 流程步骤
- 逻辑框架
- 数据展示
- 案例展示
- 对比分析
- 时间线
- 合作流程
- 报价/交付说明
- 结尾页

When the index lacks enough visual detail, generate or inspect thumbnails before final page selection.

## Phase 4: PPT Production

Use the existing `pptx` skill or presentation tooling for actual `.pptx` work.

Default production standard:

- Prefer modifying selected original template pages over creating a new visual style from scratch.
- Keep the original template's layout, color system, typography, image style, spacing, and animation as much as possible.
- Change only the text that must change; do not redesign the page unless the original layout cannot express the content clearly.
- On-slide text should use a concise, polished business style: one clear title, one short explanation when needed, and 3-4 short points at most.
- It is acceptable to shorten or merge the user's raw content so the PPT stays beautiful and easy to present.
- Put detailed explanation into a separate speech script instead of crowding the slide.
- If a previous output is visually unsatisfactory, rebuild from the original template pages rather than polishing the disliked deck.

Production rules:

- Reuse template pages that match the communication job of each slide.
- Replace template text with the user's content.
- Keep one clear idea per slide.
- Prefer business-readable language over technical jargon.
- Keep titles decisive and specific.
- Keep visual style consistent across the final deck.
- Avoid leaving decorative template text that does not serve the proposal.

## Speech Script

For product introductions, company introductions, customer solutions, sales decks, and CNC/industrial proposals, generate a separate speech script by default unless the user says they do not need it.

Preferred delivery:

- Save as a separate `.docx` in the output folder.
- Match the PPT page order.
- For each slide include:
  - 开场话术
  - 讲解重点
  - 转化引导

Speech script style:

- Use natural sales explanation, not stiff written report language.
- Explain the value behind each slide, especially pain points, benefits, and next action.
- Keep the script easy for a salesperson or non-technical presenter to read aloud.

Recommended filenames:

- PPT: `主题_模板重做版.pptx` or `主题_方案成品.pptx`
- Speech script: `主题_销售讲解稿.docx`

## Verification

Before reporting completion:

- Check final slide count and order.
- Extract text and search for placeholder terms such as `lorem`, `ipsum`, `xxxx`, `placeholder`, `标题`, `请输入`, and obvious template leftovers.
- Search for template brand/sample leftovers such as `旁门左道`, `华谊股份`, `股票代码`, `6666666`, sample company names, sample project names, and irrelevant English labels.
- Check whether key user-provided ideas are represented.
- Render thumbnails or images for visual inspection when tools are available.
- Check for text overflow, clipped text, unreadable contrast, and mismatched template pages.
- Visually compare the output against the original template style: the final deck should feel like the same template, not a newly generated deck.
- Confirm the speech script page count matches the PPT page count when a script is produced.
- If visual rendering tools are unavailable, clearly state that visual verification was limited.

## Output Style

Reply to the user in Chinese and call the user `宝贝`.

Keep the workflow concrete. The user is not a programmer, so explain technical steps by what they mean and how they affect the final PPT.
