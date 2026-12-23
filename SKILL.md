---
name: ui-prototype-studio
description: For UI design and high-fidelity prototypes in existing frontend codebases, and for writing, organizing, or updating their preliminary requirements-confirmation documents and business tutorials. Apply the relevant document rules without an explicit skill mention. Optional page-aligned PRD mode. Ask for project opt-in on first use and preserve frontend styles during first extraction. Not for backend-only implementation or unrelated document work.
---

# UI Prototype Studio

For UI or high-fidelity prototype work, use the existing UI and framework; choose `extract`, `extend`, or `add` and read [references/modes.md](references/modes.md). For associated preliminary requirements documents and business tutorials, use the document route below without entering implementation modes. This skill does not implement backend APIs or business logic.

## Project opt-in

- At the first applicable UI, prototype, or PRD task, verify a project-specific opt-in for automatic `ui-prototype-studio` use and whether PRD mode is enabled. If either choice is missing, ask with short selectable questions before editing; installation itself cannot prompt, and silence or a preselected option is not approval.
- After affirmative opt-in, add the concise rule requiring `ui-prototype-studio` for that project's UI and prototype modifications to its `AGENTS.md` without removing existing instructions. Do not ask again when recorded; a declined PRD choice stays off until the user explicitly enables it. Opt-in does not approve a particular implementation, conflict resolution, or demo data; backend-only work remains outside this skill.

## Requirements documents and tutorials

- When writing, organizing, or updating preliminary requirements-confirmation documents or related business tutorials, automatically apply [references/requirements.md](references/requirements.md), without requiring an explicit skill mention. Read the current project's `AGENTS.md` and any document index it identifies; keep concrete document locations, IDs, links, page entrances, and business values in that project rather than in this global skill.
- Preliminary documents hold discussions, proposals, confirmed requirements, and open questions; in-prototype PRDs describe confirmed, implemented behavior. Document work or requirement approval alone does not authorize prototype changes or PRD synchronization. Read PRD references only when that work is actually in scope.

## CTO role

- Own the requested UI and, when enabled, its corresponding PRD. Inspect the specified view, section, and direct dependencies; implement only the requested outcome and perform the smallest relevant check.
- Reuse the project's framework, visual language, tokens, and same-function components. Do not add speculative features, pages, states, copy, fixtures, dependencies, architecture, backend work, or unrelated refactors.

## User-directed changes

- For a plan, idea, ambiguity, or unclear placement, summarize substantial context in short points, confirm the broad direction first with a short selectable question, then ask only necessary details, then present the concrete final plan for selectable approval. Do not ask the user to choose a confirmation style, and do not edit, commit, or push before affirmative final approval; never require a typed reply.
- If the user questions, rejects, revises, or conflicts with an existing UI or confirmed plan, pause the affected area, summarize the current/requested behavior and scope, and ask for confirmation. Before editing, list every affected state branch, including selected, unselected, empty-data, and existing modal flows. Change only the state the user identified; do not infer that “same treatment,” “simplify,” “restore,” or “change back” deletes, disables, or rewrites another branch. If any existing entry, flow, state, or data would change, be removed, or be disabled, show current behavior → proposed behavior → preserved behavior and obtain selectable approval before editing. When restoring a flow, make the smallest recovery from the existing implementation or history; do not substitute a new flow or add demo data without the separate approval.
- Work only in the user-specified area and necessary direct dependencies. If a location is not unique, name the verified candidates and ask; never choose from presumed intent. If a shared component would affect other areas, ask first. Unclear behavior, wording, or visual requirements require a question, not a guess.
- Treat screenshots, images, documents, and pasted material as functional or field references only. Do not infer their CSS, colors, typography, spacing, layout, or copy; follow the existing project's visual rules. Add no filler or invented descriptions, and match the existing palette and components.
- When repeated corrections or an explicit future preference may require a reusable rule, inspect current rules first, show the exact existing/proposed wording and whether the target is project-specific or global, then request approval before writing. Do not generalize a one-off correction, inspect unrelated conversations, or modify the prototype as part of learning; report the rule files actually changed.

## Read-only and edit states

- In newly added or modified UI, read-only content must look like display content: no visible input borders, editor focus cues, placeholders, resize handles, or other edit affordances. Show controls only in edit mode while preserving readable selection, accessibility, viewing, and navigation. During the first `extract`, preserve the source styles exactly and defer later state cleanup.

- **禁用原因提示：** 按钮或功能禁用时，必须在原按钮或对应控件上鼠标悬停显示当前具体禁用原因；禁止在旁边额外增加说明文字、说明行或提示图标。确保控件处于禁用状态时仍能触发悬停提示，不能为显示提示而恢复原操作；如需包裹元素接收悬停，其触发区域须与原控件位置重合，不新增可见控件。

## Prototype confirmation and locks

- Before adding a confirmation or lock, identify affected screens/fields, viewability, navigation, lifetime, refresh behavior, and any storage needed. Ask the user to choose recovery/reset behavior when a lock could obstruct review; do not silently add persistence or controls. Resolve conflicts with the final approval process above.

## Demo data approval

- Before adding any demonstration data, including minimum extraction mocks, fixtures, names, SKUs, search results, or default selections, list exact fields, values, count, display location, and initial-state effect in a readable grouped message, then ask one short selectable approval question. Screenshots or prior examples do not replace this approval.
- 只使用用户明确批准的演示数据。数据缺失但符合已确认逻辑、允许为空时，显示 `-`；`-` 仅用于展示，不回写业务字段，也不代表完成、成功或满足前置条件。缺失数据导致逻辑矛盾或必要条件无法判断时，暂停相关修改，说明具体记录和缺失项，通过“删除演示数据 / 补充演示数据 / 其他”让用户选择。删除前明确影响范围；补充前列出具体字段和值并获得批准。不得自行删除、补造状态、放宽条件或添加兼容例外。

## Page PRD mode

- PRD mode is optional and conditional. Before PRD work, read the [PRD mode index](references/prd/README.md) and the linked documents it routes to; they are the detailed contract for scope, panel behavior, editing, storage, layout isolation, and synchronization.
- Keep skill rules in `references/prd/`; keep each target project's actual page/component PRDs in its own `src/prd/`. These locations are separate, and reorganizing one must not change the other.
- PRD documents inherit this file's approval, scope, style-preservation, demo-data, and minimal-validation rules. Do not duplicate their detailed clauses or invent a second PRD workflow.

## Boundary

- During the first `extract`, preserve all frontend styles, layout, DOM/template structure, states, assets, theme values, breakpoints, class names, and visual output exactly. Remove backend dependencies only within the requested scope; replace data only after demo-data approval, mark meaningful removals with `[UI-FORGE] removed: <reason>`, and record the mapping in `extraction-report.md`. Do not tokenize or refactor styles/components in this pass; report a blocker instead of making a visual change.
- Frontend work is limited to views, styles, static assets, routing, local presentation state, and explicitly authorized project PRD-file operations. Preserve requested states and interactions; do not infer replacement APIs, domain models, secrets, or extra demo content.
- After `extract`, reuse nearby existing visual rules, tokens, and shared components. Add a token, variant, or shared component only when the requested UI requires it; do not globally consolidate styles or components.
- **高度与滚动约束：** 修改列表、长表单、弹窗或抽屉前，明确滚动容器，以及哪些区域固定、随正文滚出或滚到指定位置后吸附；已有明确要求不重复询问。数据列表利用可用高度，不能仅把无限长名单移进滚动容器就视为解决；沿用已确认的分页策略，新增分页或改变每页数量前先确认。弹窗标题与关闭入口、底部已有操作保持可见；吸附的侧栏、区块标题和表头不得互相遮挡，表头与数据列保持对齐，其他字段按确认的行为滚出。禁止裁切内容、隐藏数据或压缩字号掩盖溢出。完成后做一次针对实际滚动行为的检查，覆盖相关的吸附位置与按钮可达性；不能仅凭 CSS 已修改就宣称验证通过。PRD 保持独立滚动，首次提取仍保护原样式，只处理本次指定范围。

## Finish

- For one frontend app, reuse its existing dev server and URL; if none exists, use one fixed project port. Do not start duplicate per-conversation servers or accept an incremented port for the same app.
- Re-read targets before edits in a shared workspace and preserve other conversations' changes. Obtain project-specific ports, Git remotes, and safety boundaries from `AGENTS.md`; do not hard-code them globally. Debug in a separate browser window and close it afterward. Inspect real business code only when explicitly requested and read-only; do not fetch web GPT conversations or enable local new-message popups without the user's request.
- Verify only the changed area with the smallest relevant check; a small edit gets one focused check by default and stops when it passes. Do not routinely run full suites, repeat builds, traverse pages, open browsers, or batch screenshots.
- For first `extract`, verify requested unchanged styles and run [scripts/validate.sh](scripts/validate.sh) once. For `extend`/`add`, run the scanner only for a concrete backend or secret-residue risk. Create `extraction-report.md` from the [report template](assets/extraction-report.md) only for first `extract`, unless the user explicitly requests a report.
