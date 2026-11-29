---
name: "meeting-minutes-generator"
description: "Generates structured meeting minutes from audio transcripts and supporting tables. Invoke when user provides a meeting transcript (recording-to-text) and asks for meeting minutes, summary, or notes."
---

# Meeting Minutes Generator

Generates structured meeting minutes from meeting audio transcripts (recording-to-text documents) and any supporting reference tables. The output follows a consistent three-section framework. Optionally exports the final minutes to a Feishu docx or a Word document at the user's request.

## When to Invoke

Invoke this skill when:
- User provides a meeting transcript / recording-to-text document and asks for meeting minutes
- User says "生成会议纪要", "整理会议记录", "summarize the meeting", "write meeting notes"
- User provides a transcript along with supporting tables (e.g., WBS tables, risk tables, issue tracking tables) and wants a summary

## Input Requirements

### Primary Inputs
1. **Meeting transcript** (required): A recording-to-text document (PDF, docx, or plain text). Contains multi-speaker conversation with timestamps.
2. **Supporting tables** (optional): Reference tables mentioned in the meeting — such as project progress tables, risk assessment tables, issue tracking tables, WBS tables, or responsibility/assignment tables.

### User-Provided Context
- Meeting date (or extract from document title)
- Meeting title / project name
- User's own draft or key points they want included (if provided)

### Optional Export Preference
After generating the minutes, the skill may ask or detect whether the user wants an export:
- **Feishu docx export** — requires the agent to have Feishu (lark-cli) connection/authentication available. If Feishu is not connected, inform the user and proceed with markdown only.
- **Word (.docx) export** — generate directly as a Word document, no external connection needed.
- If the user does not specify, output markdown only.

## Output Framework

The meeting minutes must follow this three-section structure:

### 一、主要内容要点 (Key Discussion Points)
Organize by major agenda topics. Each topic should have 3-5 sub-bullets summarizing the key discussion points, decisions, and conclusions.

Typical agenda sections for game project meetings:
- **项目进度同步** (Project Progress Sync) — milestones, timeline, resource status
- **版本验收/体验反馈** (Version Review / Playtest Feedback) — T0/T1/T2 priority issues, key discussion points, decisions made
- **风险评估** (Risk Assessment) — risk description, impact, mitigation plans, owners
- **竞品分析** (Competitive Analysis) — competitor products, reference points, takeaways
- **方案讨论** (Design Discussion) — feature design decisions, trade-offs

For each point, capture:
- What was discussed (the problem / topic)
- Why it matters (the impact / context)
- What was decided (the conclusion / next step direction)

### 二、会后待办 (Action Items)
Split by role / team. Typical categories:
- **研发侧待办** (R&D / Engineering)
- **方案小组待办** (Design / Planning team)
- **运营/发行待办** (Operations / Publishing)

Each action item should include:
- Specific task description
- Owner / responsible team (if mentioned)
- Deadline or priority (if mentioned)

### 三、其他内容 (Other Notes)
Catch-all section for:
- Process / workflow decisions
- Tooling / meeting cadence changes
- Side discussions that don't fit above
- Follow-up meeting scheduling

## Working Procedure

1. **Read the transcript** fully to understand the meeting flow and major topics
2. **Read supporting tables** (if provided) to understand context for referenced items
3. **Identify speakers and roles** (PM, lead, dev lead, design lead, ops, etc.) from context
4. **Map discussion to framework sections**:
   - Identify major agenda topics
   - Extract decisions and action items
   - Note side discussions for "Other Notes"
5. **Incorporate user's draft** (if provided): expand, refine, and organize it rather than starting from scratch
6. **Write the minutes** in the same language as the meeting transcript
7. **Save to file** with naming convention: `{项目名}周会纪要_{YYYYMMDD}.md`
8. **Check for export request**:
   - If user asked for **Feishu docx export**: import the markdown into a Feishu docx using the available Feishu / lark-cli capability. Return both the local file path and the Feishu doc link. If Feishu is not connected, clearly state so and still return the markdown.
   - If user asked for **Word export**: generate a `.docx` file directly (using the available Office/docx tooling) and return the file path.
   - If neither requested: just return the markdown content and file path.

## Export Notes

- **Feishu export**: requires an active Feishu (lark-cli) session. If the current environment does not have Feishu connected, do NOT attempt the upload — gracefully decline and explain.
- **Word export**: purely local, no network or account needed. Use the office-plugin docx tool (or equivalent) to produce the file.
- **Markdown is always produced** first; Feishu / Word exports are additional outputs on top of the markdown.

## Quality Checklist

- [ ] All major agenda topics from the meeting are covered
- [ ] Action items are specific and assigned to the right team
- [ ] Decisions and conclusions are clearly stated, not just discussion points
- [ ] Priority is indicated for key issues (T0/T1/T2 if mentioned)
- [ ] The user's draft points (if provided) are all incorporated and expanded
- [ ] No sensitive or personal information beyond what's in the source materials
- [ ] Language matches the source transcript language
