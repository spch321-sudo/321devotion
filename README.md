# 321QT 新約靈修會主

## 小智回答改為邊寫邊顯示（串流）（st1205，版本 2026.1122.0830-qt21-st1205-pn1220）
- 小智對話回答（提問、追問、快問、字義、換對象／長度重答、被截斷時的「接著寫完」）改為第一個字一到就顯示，之後邊收邊長出來；Worker 回 JSON（舊 Worker、自備金鑰）時自動退回一次顯示。
- 讀經樂出題、祝福、美圖文案等一次性 JSON 呼叫維持原樣。
- 沙盒以假後端（SSE／JSON／被截斷）測試；未真機測試：iOS、LINE／內嵌瀏覽器、真實 Worker 串流。

321 PWA built from the 靈修會主 lessons (馬太福音、馬可福音、路加福音、約翰福音、使徒行傳; 795 lessons).
Languages: 繁體 / 简体 / English (English lesson text is being translated in batches; `pend:1` marks untranslated lessons).

- `data/{zh,zs,en}-NN.json` 50 lessons per file, `data/idx-*.json` indexes
- `tools/lessons_zh.json` Chinese source of truth; `tools/pending_en.json` lessons awaiting English translation
- `tools/make_data.py` regenerates data from `lessons_zh.json`

Pages: https://spch321-sudo.github.io/321devotion/
