# AI_INTERACTIVE_EXPERIENCE_ENGINE — NEXT_ACTIONS

Project: AI_INTERACTIVE_EXPERIENCE_ENGINE
Status: In Development

## Recommended Next Step

請 Joey 在 Vercel 設定 AIEE_AI_ENABLED=true、OPENAI_API_KEY、AIEE_AI_PASSCODE 後重新部署，再到原公開網址驗收 v0.9.0–v0.9.4：老師端「我的主題」按「從範例開始」發布一個主題並勾進班級，學生用班級代碼加入後在「你的班級主題」打開它；做任務並寫說明，回老師端「說明題」分頁看說明來源標記（自己寫／參考 AI／貼上）與 AI 內容，試 AI 建議與評分、匯出成績；考試分頁按「看答卷」（含 AI 提示、貼上、離開頁面紀錄）、學生分頁按「看任務」；學生端用主題頁上方快捷列走一遍、考試時試 AI 提示。v0.8.3 的班級流程（前後測、掌握度、考卷）一併確認。再把 docs/professor-review.md 交給各學系教授確認數值。

## Memo

- 2026-12-02 — Joey: build the suspicious-signal logging (paste, leaving the page, time), AI hints that give direction but not answers in exams, show them in the teacher's answer view, and redesign the student layout; merge directly and update MC (v0.9.3 PR #72, v0.9.4 PR #73). The AI key stays Joey's personal test key for now; move to a school-owned key at launch.
- 2026-12-02 — Joey: teacher must see exam papers and students' challenge tasks, AI hint outside tasks (built and merged as v0.9.2, PR #70); student-side layout is "too many clicks" — revisit after the features settle.
- 2026-12-02 — Joey asked that the teacher can tell a student's own explanation from AI-helped or pasted text; built and merged as v0.9.1 (PR #68) with Joey's OK.
- 2026-12-01 — Joey: do not wait for professors; build the remaining majors from public standards and list what faculty should confirm later (v0.6.1, PR #51).
- 2026-12-01 — Joey asked to build the full learning framework, then to merge, publish to the public URL and update MC/Handoff (v0.6). AI assistant code is in but off; enabling still follows the 2026-10-15 decision.
- 2026-11-18 — Joey explicitly authorized extending the solar logic/technology to all existing experiences, same-site publication and MC/Handoff/master-record updates; this supersedes the earlier solar-only increment. It does not authorize live/paid AI or a new project.

- 2026-12-02 — Joey chose to connect OpenAI (gpt-4.1-mini, also pinned on the OpenAI project). Joey sets the key in Vercel, never in chat; the student AI passcode is separate from the class code. This replaces the 2026-10-15 rule that the AI key waits for professors.
- 2026-12-02 — Official site page (nexaeon-web /projects/ai-interactive-experience-engine) shows v0.9 per-language screenshots; refresh it whenever the engine's look changes.
- Every accepted version must be synced to this MC record by the developing Agent (version, state, next step).

## Blockers

None for current work. AI features turn on once Joey sets the OpenAI key in Vercel and redeploys.

## Registration source

Repository: JoeyAJ/ai-interactive-experience-engine
Branch: main
Verified document baseline: a615f0d38fdba82b6d848a92d8a76bc6fc2cbe95
Entry: HANDOFF.md
Entry SHA256: 3e337e5595d7db8f12a853ac7e81bc0d16520f3f96890ed610299833aec9c3d3
Approval: Sentinel_18f336a6d41c81919379e9483fb7cca8

The registration baseline above is historical. Development progress is synced here by the developing Agent after every accepted version (see the project repository HANDOFF.md, "Mission Control sync rule").
