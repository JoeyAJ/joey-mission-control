# AI_INTERACTIVE_EXPERIENCE_ENGINE — CURRENT_STATE

Project: AI_INTERACTIVE_EXPERIENCE_ENGINE
Status: In Development

```yaml
version: v0.9.4
current_agent: Claude Code
agent_model: claude-opus-5-5
as_of: 2026-12-02
public_url: https://ai-interactive-experience-engine.vercel.app
```

## Current Stage

v0.5 interaction core accepted by Joey and live. v0.9.4 (2026-12-02) redesigns the student topic page with a sticky study dock (try it, task, AI hint, quiz status, key ideas, waiting exams) and no empty side column. v0.9.3 adds exam AI hints that give a direction but never the answer, and records per question for the teacher the AI hints used, pasted text, leaving the page (count and seconds) and time spent. v0.9.2 (2026-12-02) lets the teacher open each student's exam answers question by question (with the right answer and who has not handed in), see each student's challenge tasks (stars, tries, hints, AI hints), and gives students an AI hint while exploring outside a task. v0.9.1 (2026-12-02) marks for the teacher which student explanations were their own words, written after an AI hint, pasted, or very close to the AI text, and shows what the AI said. v0.9.0 is live on the original site and adds a class layer on top of the v0.7.0 JOEY brand and key-theory cards: a question bank with a pre-quiz, a post-quiz and up to eight seeded number variants per question; class codes with a student-ID lock and cloud sync (Supabase project joey-classroom); a teacher side at /teach with a student list, a knowledge-point mastery map, a learning-gain report, a gradebook CSV export, class topic selection with a share link, and exams built from each student's weak points with formula grading. One class entry sits as a button at the top right of the header: students join with a class code and student ID, teachers sign in and open the teacher side; a badge counts waiting exams, which open from that menu with a start button, and the scene and side panel can be resized by dragging. New in v0.9.0: teachers write their own topics on the teacher side (adjustable values, result formulas, one task, must-know concepts, formula-graded and choice questions) with live checks and a student preview, and publish them to a class; a class tab scores students' written explanations 0 to 2, with optional AI suggestions the teacher accepts. Joey chose to connect an OpenAI key; the AI routes accept OpenAI or Anthropic and stay off until Joey sets the switch and key in Vercel. Build continues with Joey review next; student efficacy is unmeasured.

## Work log

- 2026-12-02T15:35:00+09:00 | Claude Code | completed | v0.9.4 學生端排版：主題頁上方固定快捷列（動手試、任務含星等、AI 提示、小測驗前後測狀態、必懂理論、待作答考試數），智慧住宅與鐵道不再留右側空白，滑桿預設打開；PR #73 已合併上線，348 tests，Joey 待驗收
- 2026-12-02T15:15:00+09:00 | Claude Code | completed | v0.9.3 考試 AI 提示與可疑訊號：考卷每題可請 AI 提示（只給方向，不含數字與正確選項），每題記錄 AI 提示、貼上、離開頁面次數與秒數、作答時間，老師看答卷可見；空白數字題不再算成 0；PR #72 已合併上線
- 2026-12-02T14:40:00+09:00 | Claude Code | completed | v0.9.2 老師看答卷與挑戰任務：考試分頁可看每位學生答卷（每題答案、正解、對錯）與未交名單，「結束」改為「停止作答」；學生分頁可看挑戰任務（星等、嘗試、提示、AI 提示）；學生探索時也能請 AI 提示；PR #70 已合併上線，344 tests，Joey 待驗收；學生端排版待功能定案後再改
- 2026-12-02T14:15:00+09:00 | Claude Code | completed | v0.9.1 說明題標出 AI 協助：記錄學生收到的 AI 提示／回饋與貼上行為，老師端「說明題」標示自己寫／看過 AI 提示後寫／有貼上／和 AI 很像，可展開看 AI 內容、篩選，CSV 加說明來源欄；PR #68 已合併上線，342 tests，Joey 待驗收
- 2026-12-02T13:25:00+09:00 | Claude Code | completed | v0.9.0 後續：說明題分頁的 AI 關閉提示改成「要在 Vercel 設定 AI 金鑰」（PR #65）；Joey 官網的專案頁換成 v0.9 截圖，依網站語言顯示中／韓／英介面，介紹與成果、限制文字同步更新（nexaeon-web PR #81 與 Notion 公開欄位）；HANDOFF 下一步改為 v0.9.0 驗收、OpenAI 設定、教授確認與班級試用（PR #66）。
- 2026-12-02T12:35:00+09:00 | Claude Code | completed | v0.9.0 老師自建主題與說明題評分：老師端「我的主題」可填數值、公式、任務、必懂觀念與題目並即時預覽，發布後勾進班級；班級新增「說明題」分頁，老師 0–2 分評分，AI 可先給建議、老師採用才算；AI 改成可接 OpenAI，等 Joey 在 Vercel 設定金鑰；PR #63 已合併上線，337 tests，Joey 待驗收。
- 2026-12-02T11:22:00+09:00 | Claude Code | completed | v0.8.3 班級入口移到右上角：學生／老師入口改成頁首按鈕，點開選單加入班級或登入，待作答考卷以紅點數字提示並可從選單作答；PR #61 已合併上線，320 tests，Joey 待驗收。
- 2026-12-02T11:04:27+09:00 | Claude Code | completed | v0.8.2 首頁排版與考卷入口：加入班級後改成一行狀態列、待作答考卷顯示在首頁並可直接作答、左右視窗可拖拉調整寬度、主題卡片對齊；PR #59 已合併上線，320 tests，Joey 待驗收。
- 2026-12-02T10:40:52+09:00 | Claude Code | completed | v0.8.1 首頁共同入口：首頁一張卡片分「我是學生／我是老師」，學生輸入班級代碼與學號加入、老師登入後進老師端；PR #57 已合併上線，320 tests，Joey 待驗收。
- 2026-12-02T10:33:00+09:00 | Claude Code | completed | v0.8.0 題庫、班級與考試：前測／後測題庫與隨機數字變化題、班級代碼＋學號鎖定＋雲端同步、老師端 /teach（學生列表、掌握度地圖、學習成效、成績匯出 CSV、班級指定主題與分享連結、依弱點出考卷公式評分）；PR #55 已合併上線，320 tests，Joey 待驗收。
- 2026-12-01T13:15:00+09:00 | Claude Code | completed | v0.7.0 品牌與必懂理論：套用 SLIP 的 JOEY 品牌（標誌、漸層、跟隨系統／淺色／深色、玻璃質感、產品首頁）、7 個專業場景重繪、每個主題標出必懂／延伸理論並附思考題、韓文與中文改成母語用語、教學與評量指南文件；PR #53 已合併上線，302 tests，Joey 待驗收。
- 2026-12-01T12:40:00+09:00 | Claude Code | completed | v0.6.1 科系主題：依公開標準新增鐵道煞車、鐵道直流供電、成人 CPR、物理治療手肘力矩、烘焙百分比五個主題；首頁「更多科系主題」列出全部 7 個並標示「依公開標準・待教授確認」；新增待教授確認清單；PR #51 已合併上線，298 tests，Joey 待驗收。
- 2026-12-01T11:55:00+09:00 | Claude Code | completed | v0.6 學習框架：首次使用引導、各主題同畫面＋步驟、先預測再說明的評量與 CSV 學習紀錄、首頁改為餐飲菜單、領域包＋護理點滴／火災疏散兩個草稿主題（待教授審核）、AI 輔助框架（預設關閉）；PR #44–#49 已合併上線，282 tests，Joey 待驗收。

- 2026-11-18T12:35:16+09:00 | Codex | completed | v0.5.2 依太陽能標準優化其餘既有教學：住宅／商店／鐵道原創3D、流程前後比較、辨識與回退；259 tests、三語、保存分享及原站驗證通過；主記錄與handoff更新，Joey待驗收。

- 2026-11-18T10:45:32+09:00 | Codex | completed | v0.5.1 太陽能 3D A–E 增量：原專案七零件拆層、旋轉聚焦、辨識挑戰與 SVG 回退；241 tests/typecheck/build 通過；主記錄含 Anatomy 方法來源；Joey 待驗收，學生效果未測。

- 2026-10-23T11:20:00+09:00 | Claude Code | completed | v0.5 顯示與互動更精細：深淺色模式文字都看得清楚、可點物件有三語名稱標籤與按下回饋（PR #39，已上線，Joey 已驗收）
- 2026-10-23T10:55:00+09:00 | Claude Code | completed | 修好 MC 讀不到交接檔（HANDOFF.md 瘦身到 64 KB 以下）並補齊 8 筆舊回報的「完成」（PR #38）
- 2026-10-16T10:51:19+09:00 | Claude Code | completed | 修好總覽偶爾看不到本專案與技術工作台兩個入口（MC PR #10、#11，Joey 已確認）
- 2026-10-16T00:44:20+09:00 | Claude Code | completed | MC 技術工作台加入本專案，可看到即時回報（MC PR #9，Joey 已確認）
- 2026-10-15T19:42:39+09:00 | Claude Code | completed | MC 即時回報開通驗收：開始、進度、完成三筆回報已顯示在卡片與技術工作台（Joey 已確認）
- 2026-10-15T15:33:30+09:00 | Claude Code | completed | 專案文件加入 MC 同步規則與 Claude API 開放時程決定
- 2026-10-15T15:22:29+09:00 | Claude Code | completed | v0.5 互動核心：探索、挑戰與星等、存檔分享＋料理菜單定價案例（Joey 已驗收）
- 2026-10-15T15:06:20+09:00 | Claude Code | completed | 記錄 Joey 確認的產品核心與路線圖
- 2026-10-15T14:54:26+09:00 | Claude Code | completed | v0.4 Runtime 骨架＋兩個預設案例（Joey 已驗收）
- 2026-10-15T12:54:56+09:00 | Codex | completed | 專案正式登記與文件準備（未開發產品）

## Latest delivery

- Version: v0.9.4, Agent Claude Code, PR #73 (https://github.com/JoeyAJ/ai-interactive-experience-engine/pull/73, main 486291aa83b499548d74cbdf99bc3e36539a1fcf) on top of v0.9.3 PR #72, v0.9.2 PR #70, v0.9.1 PR #68, v0.9.0 PR #63, v0.8.3 PR #61, v0.8.2 PR #59, v0.8.1 PR #57 and v0.8.0 PR #55
- Main merge: 486291aa83b499548d74cbdf99bc3e36539a1fcf (v0.9.4; v0.9.3 was f42a2dc, v0.9.2 78460cb, v0.9.1 was df1a2d5, v0.9.0 f40dcb2); Vercel preview success, original public alias.
- 348 tests/typecheck (v0.9.4). Local mock-backend browser check of student and teacher flows; real class database sync confirmed by Joey's test (student records reached the teacher view).
- Teacher side: https://ai-interactive-experience-engine.vercel.app/teach
- Class database: Supabase project joey-classroom (free tier); students use code-checked functions, teachers use row-level security. Woosong-buddy's Supabase project was set aside by Joey to free the slot.
- AI routes /api/assist and /api/explain-grade accept OPENAI_API_KEY or ANTHROPIC_API_KEY; off until Joey sets AIEE_AI_ENABLED and the key in Vercel; no real API call made yet. Class database adds tables custom_topics and explanation_scores (migrations 0003, 0004).
- Handoff: https://github.com/JoeyAJ/ai-interactive-experience-engine/blob/main/HANDOFF.md
- Student learning outcomes NOT_RUN. Joey acceptance PENDING. All 7 department topics need faculty confirmation.

## Version history

- v0.9.4 · Student topic page study dock; full-width scenes — delivered 2026-12-02, Joey acceptance pending (PR #73)
- v0.9.3 · Exam AI hints (no answer) and per-question answering signals for the teacher — delivered 2026-12-02, Joey acceptance pending (PR #72)
- v0.9.2 · Teacher views each student's exam answers and challenge tasks; AI hint while exploring — delivered 2026-12-02, Joey acceptance pending (PR #70)
- v0.9.1 · Explanations marked as own words / after an AI hint / pasted / close to AI, with the AI text shown to the teacher — delivered 2026-12-02, Joey acceptance pending (PR #68)
- v0.9.0 · Teacher-written topics, explanation scoring with optional AI suggestions, OpenAI-ready AI routes — delivered 2026-12-02, Joey acceptance pending (PR #63)
- v0.8.3 · Class entry moved to a top-right header button with a waiting-exam badge — delivered 2026-12-02, Joey acceptance pending (PR #61)
- v0.8.2 · Home layout tidied, waiting exams on the home page, draggable scene/side-panel split — delivered 2026-12-02, Joey acceptance pending (PR #59)
- v0.8.1 · One class entry on the home page for students (class code + student ID) and teachers (sign-in to the teacher side) — delivered 2026-12-02, Joey acceptance pending (PR #57)
- v0.8.0 · Question bank with pre/post quiz and number variants, class codes and student-ID sync, teacher side with mastery map, learning gain, gradebook export, class topics and exams — delivered 2026-12-02, Joey acceptance pending (PR #55)
- v0.7.0 · JOEY brand from SLIP, redrawn scenes, key-theory cards with thinking points, native zh-TW/ko/en wording, teaching and assessment guide — delivered 2026-12-01, Joey acceptance pending (PR #53)
- v0.6.1 · Seven department topics from public standards on the home page with faculty-check badges, professor checklist — delivered 2026-12-01, Joey acceptance pending (PR #51)
- v0.6 · Learning framework: first-run guide, same-screen tasks, assessment + CSV, culinary home entry, domain packs (2 drafts), AI framework off — delivered 2026-12-01, Joey acceptance pending (PR #44–#49)

- v0.5.2 · Existing-topic shared anatomy / causal comparisons — delivered 2026-11-18, Joey acceptance pending (PR #42 / #43)

- v0.5.1 · Solar 3D A–D + E technical evaluation/protocol — delivered 2026-11-18, Joey acceptance pending (PR #41)

- v0.4 · Runtime skeleton + two preset cases — accepted 2026-10-15 (PR #1)
- v0.5 · Interaction core: explore, challenges, save & share + culinary menu pricing — accepted 2026-10-15 (PR #2)
- v0.5 · Refined display and interaction: readable in dark and light mode, clickable name tags and press feedback — accepted 2026-10-23 (PR #39)

## Product core

Interaction learns from Gemini (drill-down exploration, challenges, AI explanation of the learner's actions); reliability goes our own way (specs only, approved deterministic models, expert-verifiable formulas); the engine extends to any discipline through domain packs. Detail: docs/PRODUCT_CORE.md in the project repository.

## Registration source

Repository: JoeyAJ/ai-interactive-experience-engine
Branch: main
Verified document baseline: a615f0d38fdba82b6d848a92d8a76bc6fc2cbe95
Entry: HANDOFF.md
Entry SHA256: 3e337e5595d7db8f12a853ac7e81bc0d16520f3f96890ed610299833aec9c3d3
Approval: Sentinel_18f336a6d41c81919379e9483fb7cca8

The registration baseline above is historical. Development progress is synced here by the developing Agent after every accepted version (see the project repository HANDOFF.md, "Mission Control sync rule").
