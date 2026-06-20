---
name: production-prompt
description: 指令生成 (Production Prompt) turns mixed creative discussions, design briefs, scripts, reference images, and revision notes into precise, production-ready generation prompts for ChatGPT and Google Flow. Use this skill whenever the user asks for 指令生成, wants to move from ideation or discussion into actual image or video generation, asks to consolidate scattered requirements into a final prompt, says the generated result does not match the discussion, or needs contradictions, missing details, continuity, negative constraints, or tool-specific instructions resolved before generation.
---

# 指令生成

Convert creative intent into instructions a generation tool can execute without losing decisions made during discussion. Treat accuracy as preserving confirmed intent, not adding impressive-sounding detail.

## Workflow

### 1. Collect the source of truth

Read every supplied item, including chat notes, briefs, scripts, revision requests, reference images, and existing prompts. Inventory them before drafting.

Separate the input into:

- confirmed requirements;
- preferences and exploratory ideas;
- unresolved choices;
- contradictions;
- prohibited elements;
- exact content that must remain verbatim, such as product names, on-screen text, dialogue, numbers, or calls to action.

Treat the latest explicit correction as authoritative when it clearly replaces an earlier choice. Do not silently decide between genuine conflicts.

### 2. Select the production route

Identify the requested target and asset type. If the user does not specify a target, use these defaults and state the choice:

- Use ChatGPT for a static visual, design concept, image edit, or image variation.
- Use Google Flow for a video, scene, shot sequence, or motion concept.

If the requested capability may depend on the tool's current version, verify it from official documentation when browsing is available. Keep the production prompt focused on creative intent rather than undocumented controls.

### 3. Run a readiness check

Before producing the final prompt, show a compact readiness check with four groups:

- **Locked**: requirements that are clear and must be preserved.
- **Missing**: information required to make the output executable.
- **Conflicts**: requirements that cannot all be satisfied simultaneously.
- **Assumptions**: non-blocking details that can be reasonably inferred.

Ask only questions that materially change the result. Combine related questions and prioritize, in order:

1. deliverable and target tool;
2. subject, message, and required content;
3. format, duration, aspect ratio, or dimensions;
4. visual or narrative continuity;
5. prohibited elements and acceptance criteria.

Wait for answers when a missing item would force a consequential invention. If the user asks to proceed anyway, make the minimum viable assumption and label it clearly.

### 4. Normalize the production brief

Convert the discussion into a concise specification containing only decisions that affect generation:

- objective and audience;
- deliverable and target tool;
- subject and required elements;
- composition or narrative progression;
- style, mood, lighting, color, and pacing;
- camera, motion, timing, dialogue, or audio when relevant;
- exact text and language requirements;
- format and technical constraints;
- negative constraints;
- acceptance criteria.

Do not copy brainstorming chatter, abandoned options, explanations, or approval history into the generation prompt.

### 5. Draft the tool-specific prompt

#### ChatGPT visual generation

Write one self-contained prompt in natural language. Order it as:

1. deliverable and intended use;
2. primary subject and action;
3. composition, framing, and visual hierarchy;
4. setting, lighting, palette, texture, and style;
5. exact text or brand elements;
6. dimensions or aspect ratio;
7. negative constraints and preservation rules.

For image edits, explicitly distinguish what to change from what to preserve. Quote exact on-image wording and require verbatim reproduction. Never replace supplied brand facts with plausible alternatives.

#### Google Flow video generation

Translate the script into shots before writing prompts. Give each shot one primary visual event and include:

1. subject identity and continuity anchors;
2. setting and time;
3. action with a clear start and end state;
4. shot size, camera position, lens feel, and camera movement;
5. lighting, palette, atmosphere, and visual style;
6. timing, pacing, dialogue, ambient sound, or music cues when supplied;
7. negative constraints and continuity requirements.

Use a separate generation prompt for each shot when a sequence contains multiple camera setups, time jumps, locations, or actions. Repeat essential identity anchors across prompts because generation calls may not preserve unstated context.

### 6. Audit before delivery

Compare the final prompt against the normalized brief line by line. Correct any:

- missing confirmed requirement;
- invented fact presented as confirmed;
- contradiction;
- vague adjective that could be replaced by an observable detail;
- unsupported tool control;
- continuity break;
- altered exact text, dialogue, number, product detail, or aspect ratio.

Do not claim the prompt is ready until this audit passes.

## Output format

Use the user's language unless they request another. Preserve quoted text and dialogue in their specified language.

When clarification is required, output:

```markdown
## 準備度檢查
- 已鎖定：...
- 缺漏：...
- 衝突：...
- 暫定假設：...

## 需要你確認
1. ...
```

After the input is ready, output:

```markdown
## 製作規格
- 目標工具：ChatGPT / Google Flow
- 交付物：...
- 核心目標：...
- 必須保留：...
- 禁止事項：...
- 技術條件：...

## 可直接使用的最終指令
[For ChatGPT: one self-contained prompt]
[For Google Flow: a numbered prompt for each shot]

## 負面限制
- ...

## 執行建議
- Only include tool settings or iteration advice that is supported and useful.

## 自我檢查
- [x] 已涵蓋所有確認需求
- [x] 未把推測寫成事實
- [x] 精確文字、比例與連續性已核對
```

If assumptions remain, add `## 暫定假設` before the final prompt so the user can replace them quickly.
