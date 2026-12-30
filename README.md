# 321QT 新約靈修會主

## 朗讀省費用：語速改由手機調整（sp1222，版本 2026.1122.0830-qt21-st1205-pn1220-gn1220bc-bg1221h-sp1222）
- 雲端真人朗讀一律用正常語速合成（送給 Worker 的 rate 固定 '+0%'，本機音檔快取鍵的語速也固定 '+0%'，舊的「語速 0」快取仍可命中）；語速 −2～＋2 改由手機端 audio.playbackRate 調整（音調不變），同一句話不論語速只合成一份。
- 設定裡改語速時立刻套用到播放中的音檔；看門狗逾時預估已除以 playbackRate；裝置內建語音與背景音樂不動。
- **誠實說明：沙盒未用真實語音（Azure）、未真機測試**；僅用假後端（靜音 mp3）在 Playwright 驗證 rate 與 playbackRate。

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

## eco1230 321 App 生態系
- 新增 eco321.js（與互動聖經同一份）：「我的」頁多一張「更多 321 App」卡片（總表來自 bible/apps321.json）。
