# WOOSONG_3D_CAMPUS — CURRENT_STATE

Project: WOOSONG_3D_CAMPUS
Status: Pending Development

```yaml
version: v1.13
current_agent: Claude Code
agent_model: claude-opus-5-5
as_of: 2026-12-04
public_url: https://joeyaj.github.io/woosong-3d-campus/
```

## Current Stage

v1.13 (2026-12-04, PR #15 merged to main 72b1ad4 at Joey's request) is step 4 of the 3D upgrade: Joey chose to keep the two arrival routes and only fix clipping, so Sol-i's camera now avoids the new models by their real height and plan (W7 colonnade, W13 core); route text unchanged.

v1.12 (2026-12-04, PR #14 merged to main ebe579e at Joey's request, live on the public URL) wires the 21 new West Campus models (W1–W19, 03, 04) into index.html: the v1 scene shows first, then each building is swapped for its GLB with baked day/night lightmaps (v1 model kept if a file fails); phones load 1024 px lightmaps, 1.31 MB for all 21 plus the Draco decoder, network-only 2.43 s on a simulated 4G phone; checked on the public URL in Chrome (21/21 loaded, no errors, 2.97 s desktop). Real-phone fps not measured; winter roof snow not carried over to the new models; details in docs/WEB_v1.12.md. Next: step 4, Sol-i view and arrival routes on the new models.

3D upgrade track (v1.1, building by building): step 3 (2026-12-04, PR #13 merged to main 17bf5ef at Joey's request, after PR #12 merged as d64c1b6) applies the W13 standard to the other 20 West Campus buildings (W1–W12, W14–W19, dorms 03/04; W3 includes Cheongwoon 2) as v1.1-<id>-01: one shared script with per-building specs from the official building photos, baked day/night lightmaps, each GLB 12.9–61.2 KB, phone first download 52–141 KB per building (1.81 MB for all 20), 0.72–0.74 s on a simulated 4G phone; no signs, building numbers or logos were added (no official artwork); JCFS skipped (no surveyed footprint); details in docs/WEST_v1.1-01.md. W13 is the first building built with the new Blender → three.js pipeline as v1.1-W13-01 (2026-12-04, PR #12 merged to main d64c1b6; GLBs are on GitHub Pages under assets/3d/ but index.html does not load them yet): scripted model from the OSM footprint, roof sign box shaped from 2019 Wikimedia Commons photos and carrying the official Woosong mark exactly, baked day/night lightmaps, GLB 40.0 KB, phone first download 106.1 KB, 736 ms on a simulated 4G phone; real-phone timing and fps follow after Joey merges. v1 was fixed by Joey as the first version on 2026-11-16. v1.11 (2026-12-03, PR #11 merged to main 202ad02 at Joey's request) makes jack-o'-lanterns flicker, shows a surprise burst and Sol-i card in the middle of the screen when a pumpkin or gift is tapped, adds Sol-i's tap hint that flies the camera to the nearest one, and switches Halloween (10 Oct–1 Nov) and Christmas (all of December) on by date. v1.10 (2026-12-03, PR #10 merged to main ecdf90f at Joey's request) drops the lanterns and lantern greeting from Seollal, adds carved jack-o'-lanterns and Christmas gift boxes that hop and show a random line or wish when tapped, and places fireworks and Santa's sleigh in the current view so they show in close views. v1.9 (2026-12-03, PR #9 merged to main d09395f at Joey's request) makes the East Gate name stone solid so routes and Sol-i walk around it, lists every way to arrive on each route (metro, walk, bus, taxi; bus numbers and stops marked for the admissions team to check), removes Samiljeol, Liberation Day, cherry blossoms and the top holiday badge, and adds Santa's sleigh at Christmas, pumpkins at Halloween and more fireworks. v1.8 (2026-12-03, PR #8 merged to main 1ed612d at Joey's request) drops Buddha's Birthday and National Foundation Day, gives Hangul Day, Chuseok and Halloween a whole-scene mood with their own decorations, replaces the Tour and Arrival-route buttons with two fixed routes in Sol-i's questions (from Daejeon Complex Terminal by bus 102, from Daejeon Station by Line 1) with a slower walk and automatic camera, and improves the phone layout. v1.7 (2026-12-03, PR #7 merged to main 734d1f7 at Joey's request) uncovers the West Campus sports ground (holiday sign replaced by a badge), sets day/night from the visitor's clock with a one-tap toolbar switch, keeps only the holiday choice as a list, keeps the Christmas tree and lights clear of buildings, and makes Sol-i walk with you by default and react when tapped (second tap opens the ask panel). v1.6 (2026-12-03, PR #6 merged to main 75f2271 at Joey's request) adds a scene menu with collapsible lists (view, season, day/night, holiday, effects), more visible holiday decorations, building entrances facing into campus (W3 fixed), a visible West Gate view, and the East Gate marked as the main gate with a 우송대학교 name stone (generic design). v1.5 (2026-12-03, PR #5 merged to main 49bcead at Joey's request) adds Ask Sol-i with keyword answers and green walking directions from your location (walk-with-me mode), night colours that follow the season, and dated holiday scenes (Lunar New Year, Buddha's Birthday, Chuseok, Christmas and more). v1.4 (2026-12-03, PR #4 merged to main 33410cf at Joey's request) adds a resizable desktop layout where the info panel scrolls on its own and the 3D view stays put, language from the browser, and tapping Sol-i tells you which campus and building you are near. v1.3 (2026-12-03, PR #2 merged to main 87a4eb1, on the public URL at Joey's request) builds on v1.2: satellite terrain (Copernicus DEM) with levelled campus platforms, positions of S1–S5 and E6–E11 checked against Kakao Maps, pixel-art Sol-i, liquid-glass UI in Woosong logo colours with the logo, phone layout (bottom sheet, collapsible toolbar, label de-clutter), photos as WebP (page ≈315 KB from ≈850 KB), footer Joey · Personal AI Lab. Build continues after Joey's real-phone review and the admissions team's text check.

## Work log

- 2026-12-04T17:50:00+09:00 | Claude Code | completed | v1.13 第四步：沿用兩條抵達路線（Joey 選擇），松松鏡頭避牆改用新模型實際高度與平面（W7 柱廊、W13 核心），路線文字不變；PR #15 合併上線
- 2026-12-04T17:35:00+09:00 | Claude Code | completed | v1.12 網站接上西校區 21 棟新模型（GLB＋日夜烘焙 lightmap，載入失敗保留 v1）；手機首載 1.31 MB、模擬 4G 純網路 2.43 秒、正式網址桌機 2.97 秒 21/21 載入無錯誤；PR #14 依 Joey 指示合併上線，待實機 fps 與驗收，登記見 docs/WEB_v1.12.md
- 2026-12-04T17:05:00+09:00 | Claude Code | in_progress | 依 Joey 指示合併 PR #12（d64c1b6，W13）與 PR #13（17bf5ef，西校區 20 棟）；待手機實測 4G 與 fps，網站 index.html 尚未接 GLB
- 2026-12-04T16:55:00+09:00 | Claude Code | in_progress | v1.1 第三步：西校區其他 20 棟（W1–W12、W14–W19、03、04）套用 W13 標準（v1.1-<樓號>-01），GLB 12.9–61.2 KB、手機首載每棟 52–141 KB（合計 1.81 MB）、模擬 4G 0.72–0.74 秒，重建後 sha1 一致；不做招牌／樓號字／logo，JCFS 無輪廓先跳過；draft PR #13（疊在 #12 上），待 Joey 確認，登記見 docs/WEST_v1.1-01.md
- 2026-12-04T11:25:00+09:00 | Claude Code | in_progress | v1.1-W13-01 招牌校徽改用官方校徽圖（Joey 指正），重烘後 GLB 40.0 KB、手機首載 106.1 KB、模擬 4G 736 ms，重跑 sha1 一致；PR #12 待 Joey 確認
- 2026-12-04T10:45:00+09:00 | Claude Code | in_progress | v1.1-W13-01：W13 用新流程建模（屋頂招牌依 2019 照片校正、日夜烘焙），GLB 43.8 KB、手機首載 109.6 KB、模擬 4G 731 ms，重跑 sha1 一致；draft PR #12，待實機量測
- 2026-12-03T22:35:00+09:00 | Claude Code | completed | v1.11 南瓜燈閃爍、點南瓜/禮物在畫面正中爆開驚喜再顯示祝福卡、松松提示鈕帶鏡頭飛到南瓜/禮物、萬聖節 10/10–11/1 與聖誕節 12 月整月依日期自動；PR #11 合併上線，Joey 待驗收
- 2026-12-03T22:15:00+09:00 | Claude Code | completed | v1.10 설날 不掛燈籠並刪掉燈籠那句、南瓜燈改雕刻臉且點擊有隨機萬聖節台詞、聖誕禮物盒點擊有隨機祝福、煙花與聖誕雪橇在近距離視角也看得到；PR #10 合併上線，Joey 待驗收
- 2026-12-03T21:50:00+09:00 | Claude Code | completed | v1.9 路線與松松繞開東門校名石、兩條路線列出地鐵/步行/公車/計程車到校方式（公車號與站名待招生團隊核對）、刪三一節/光復節/櫻花季與上方節日標籤、聖誕老人雪橇、萬聖節南瓜、煙花加倍；PR #9 合併上線，Joey 待驗收
- 2026-12-03T21:30:00+09:00 | Claude Code | completed | v1.8 刪佛誕節/開天節、韓文日/中秋/萬聖節整體氛圍與裝飾、取消導覽與報到路線改為問答內兩條固定路線（客運站 102 路、大田站地鐵）且鏡頭自動跟隨放慢、手機介面優化；PR #8 合併上線，Joey 待驗收，客運站路線公車號與站名待招生團隊核對
- 2026-12-03T19:10:00+09:00 | Claude Code | completed | v1.7 運動場不再被節日招牌蓋住、晝夜依時間自動並可一鍵切換、只有節日用折疊列表、聖誕樹與燈串避開建築、松松預設陪我走且點擊有互動；PR #7 合併上線，Joey 待驗收
- 2026-12-03T16:40:00+09:00 | Claude Code | completed | v1.6 場景折疊選單（視角/季節/晝夜/節日/效果）、節日裝飾加強、各棟大門朝校內（W3 修正）、西門視角不再被擋、東門標為正門並加校名石；PR #6 合併上線，Joey 待驗收
- 2026-12-03T16:12:00+09:00 | Claude Code | completed | v1.5 問松松（關鍵字問答、步行導航、陪我走）、夜景依季節、依日期的節日場景；PR #5 合併上線，Joey 待驗收
- 2026-12-03T15:55:00+09:00 | Claude Code | completed | v1.4 桌機排版可拖曳調寬、資訊欄獨立捲動、語言依瀏覽器、點松松依定位說出所在校區與最近建築；PR #4 合併上線，Joey 待驗收
- 2026-12-03T15:45:00+09:00 | Claude Code | completed | v1.3 真實地形、Kakao 校正位置、像素風 Sol-i、又松三色液態玻璃介面與手機版、照片拆 WebP；PR #2 合併上線，Joey 待實機驗收，招生團隊待核對譯名
- 2026-11-16T20:25:00+09:00 | Claude | in_progress | v1.2: Sol-i clearance and camera collision, gait animation, night glow, west gate vehicle entrance, W3 door, effects switch.
- 2026-11-16T20:20:00+09:00 | Claude | in_progress | Registered in MC; v1.1 awaiting Joey's review.
- 2026-11-16T20:00:00+09:00 | Claude | in_progress | v1.1: W13 sign corrected from official photo, night lighting fixed, facade styles, Sol-i view in tour and route.
- 2026-11-16T19:10:00+09:00 | Claude | in_progress | v1 frozen by Joey as first version; GitHub repo, public URL and Notion record created.

## Registration source

Repository: JoeyAJ/woosong-3d-campus
Branch: main
Verified document baseline: 58948a6e197d3a7e326dca368baf526683b37184
Entry: HANDOFF.md
Entry SHA256: 5a9bb34cea1504935260c5153a12b184d9607a10110fd263d0d11a661f474f26
Approval: owner-chat-20261116

The baseline is a documentation receipt; registration does not activate source-read/report-write scopes. The repository is public because GitHub Pages serves the public URL from it; it holds no private data.
