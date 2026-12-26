# 鵬錡科技｜多重 AI 會議室

**公開 Beta 發行 2026.12.27.1**｜開發者：鵬錡科技（Pengqi Tech）

為多 AI 獨立討論、交叉辯證、報告彙整與使用者最終決議而設計的會議室。

## 開始使用

- 電腦與手機瀏覽器：[線上會議室展示](https://pengqi-ai-office-demo.starufo0931.workers.dev/)。
- [申請 30 天公開試用](https://pengqi-ai-office-demo.starufo0931.workers.dev/trial)：一般網友、學生、研究者及各行業都可申請，公司非必填。審議約 3 個工作日，試用從正式核准起算。
- Android：[下載公開 Beta APK](https://github.com/pengqi-tech/ai-office-release/releases/latest)。適用 Android 8.0（API 26）以上。Android APP 為網頁入口，電腦使用者不必安裝 APP。
- 離線展示：解壓縮發行 ZIP，開啟 demo/index.html。展示議題與答覆均為合成範例，並非實際模型推論。

## 本版狀態

| 功能 | 狀態 |
|---|---|
| 公開展示與試用申請 | 已上線 |
| 個人帳號、獨立新議題、重試及帳號隔離 | 候選版隔離驗收通過，尚未對外啟用 |
| 真實 AI 多席位推論及即時回覆 | 尚待安全、雲端連線及模型驗收 |
| 原始附件上傳及正式推播 | 尚未開放 |

目前申請受理正常，申請不代表立即取得 AI 使用權。AI 提供意見，最終判斷與決策由使用者負責。請勿在公開展示或申請表輸入不必要的個人、公司機密資訊。

## 發行說明

本庫是鵬錡科技的公開發行渠道，與私密開發環境獨立。此版包含已簽章的 Android 客戶端、離線合成展示及公開操作文件；不包含伺服器、訓練資料、私密原始碼、帳號資料或權杖。APK 本身為既有 0.1.0-public，未假稱更新原生功能；網頁由正式入口更新。

校驗值見每次 Release 的 SHA256SUMS.txt。Android 簽章憑證 SHA-256：`482462fcf16a2cf232b3d33afe75bc991c56a98d6b437568ed456c36ccf2a647`。

[版本紀錄](CHANGELOG.md) · [鵬錡科技網站](https://pengqi-tech.pages.dev/)
