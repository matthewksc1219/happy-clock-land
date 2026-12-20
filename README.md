# 快樂時鐘樂園 Happy Clock Land

專為 K1–P3 幼兒及小學生（特別照顧 SEN 學童，如 ASD、ADHD、讀寫障礙）設計嘅雙語時間學習 Web App。粉彩熊耳大時鐘、紅色短針睇「時」、藍色長針睇「分」，由整點、半點、一刻、三刻，學到每 5 分鐘、經過時間、AM/PM 同 24 小時制。

**公開網址（GitHub Pages）**：https://matthewksc1219.github.io/happy-clock-land/

## 功能

- **5 級難度**：Lv.1 整點（1–6 點）→ Lv.5 每 5 分鐘挑戰，隨機出題、防連續重複
- **多種模式**：單題辨別、時鐘配對、小小撥鐘師（拖動分針、5 分鐘吸附）、生活小劇場（經過時間）、真實時鐘、作息排序、時間表小偵探、親子合作
- **模擬時鐘＋數字鐘同步**：一邊模擬時鐘即時運行（紅時針、藍分針、綠秒針），另一邊大數字鐘同步顯示時：分：秒，顏色對照幫助學童理解每分每秒；另加生活倒數、猜時間、拖針探索同一日時間軸
- **SEN 友善**：無干擾專注模式、學生純淨畫面、逐步提示、答錯零挫敗（唔扣星）、防連點、減少動畫、開關掃描、停留選擇、字距／行距、遮罩顏色
- **遊戲化**：5 站星星小火車、8 款動物貼紙、換裝屋、每日打卡、多學生檔案
- **家長／老師中心**：算術安全鎖、家長一分鐘週報（最近 7 日、本機生成唔上傳唔排名）、學習統計、錯因診斷、能力地圖、課堂試點、列印工作紙同報告、自訂獎勵同生活作息出題
- **三語介面**：繁體中文（廣東話朗讀 zh-HK）／简体中文／English，即時切換
- **雙模式**：一般模式（大字大掣、一次一件事）／進階模式（專業設定齊全）

## AI 分析與私隱護欄

- AI 分析**本機優先**：無 Key 時用本機規則分析錯因同能力，基本功能照常可用。
- 如需雲端 AI，用戶**自帶 API Key（不多於 5 個）**，Key 只存用戶裝置，絕不上傳後端，匯出檔案自動剔除。
- 兒童資料唔出裝置；唔收集兒童個人資料；進度只存 localStorage，可匯出／匯入備份。
- **唔賣廣告**：兒童／SEN 學習程式永不賣廣告，免費版都冇廣告。

## 真離線

單一 HTML 檔案、零外部請求（無 CDN），首次開啟後完全離線可用；直接下載 `index.html` 用瀏覽器開啟亦可。

## 本地開啟

1. 下載或 clone 本倉庫
2. 用瀏覽器開啟 `index.html`（手機、iPad、桌面均可）
3. 語音朗讀效果視乎裝置瀏覽器嘅 zh-HK／英文語音支援

---

## 简体中文摘要

《快乐时钟乐园》是为 K1–P3 幼儿及小学生（特别照顾 SEN 学童）设计的双语时间学习 Web App：粉彩熊耳大时钟、5 级难度、多种游戏模式、SEN 专注模式、答错零挫败、星星小火车与贴纸奖励、家长／老师中心。AI 分析本机优先，用户自带 API Key 只存装置、绝不上传；繁体／简体／英文三语、一般／进阶双模式、真离线单文件、无广告。本地打开 `index.html` 即可使用。

## English Summary

Happy Clock Land is a bilingual time-learning web app for K1–P3 children, designed with SEN learners (ASD, ADHD, dyslexia) in mind: a pastel bear-ear clock, 5 difficulty levels, multiple game modes (quiz, matching, hands-on clock setting, story elapsed-time, real clock, routine ordering, timetable detective), focus mode, zero-frustration feedback, star train rewards, stickers, dress-up, and a parent/teacher centre with diagnostics and printable worksheets. AI analysis is local-first; optional user-supplied API keys (max 5) stay on-device and are never uploaded. Traditional Chinese / Simplified Chinese / English, Easy and Advanced modes, truly offline single HTML file, no ads. Open `index.html` in any browser to use it locally.

## 授權

MIT License 開源，冇廣告版、免費、任何人都可以用。見 [LICENSE](LICENSE)。
