# delegate：選模型的紀錄

改名冊時才讀。主代理平常不讀這份。

## 怎麼選
- 訂閱 Claude、GPT、Gemini，不付 API 費，所以成本看的是額度，不是價格。
- 推理強度先看 [FM-DCC](https://yuanaruru.com/Frontier-Model-Doh-Choo-choo/) 的 Quality vs. Cost：每升一級強度，分數增加的幅度相對於成本增加的幅度（斜率）是否還陡。這張圖只平均三個來源的分數，所以最後還要逐項比較更多 benchmark。
- FM-DCC 量不到的角色，依模型家族的強項或開發者社群的實際經驗來選。

## 各列的理由（2026-12-29）
- **Opus 5.6 high**：在 Quality vs. Cost 上，low、medium、high 的分數幾乎一樣，但逐項比較時，high 的 Terminal-Bench-Science 高出很多（71.9 對 medium 62.4），所以用 high。
- **Sonnet 5.6 high**：升到 high 前的斜率都還陡，再升 xHigh 只多 0.9 分。寫程式分數接近 Opus（Frontier Code 2.0 49.5 對 55.7），成本約 Opus 的六成五。
- **Fable 5.2 medium**：知識量大（AA-Omniscience 全場最高），適合卡住時找新解法，也適合當 advisor。升到 high 斜率明顯變平。
- **Sol 6.2 medium**：在 Quality vs. Cost 上 medium 效率最高（low 升 medium 多 14 分，再升 high 只多 2.5 分）。負責審程式碼是依社群的實際經驗。
- **Astra 6.3 medium**：負責從零做到完、3D、程式遷移，FM-DCC 上這幾項 Astra 最高，但只測了 max 強度。
- **Neon medium**：依斜率應該用 high，因為 AGY 額度比較不夠才用 medium。主要當 advisor 用，效能優化是依社群的實際經驗。之後若三個 AGY 帳號加起來額度夠用，可以考慮改成 high。
- **Helium medium**：Gemini 家族擅長多模態，負責看影音、圖片和 PDF。FM-DCC 沒有影音的測驗。

## 結構決定（2026-12-29）
- 三個 harness 原本各有一套 skill，現在合成一份，Claude、Codex、Gemini 共用。怎麼派由 T3 Code 決定，這份 skill 只決定派不派、派給誰。
- advisor 和額度不再由使用者自己叫：設計前自動問另外兩家的 advisor；額度用完先換同一家的其他帳號，再換別家。
- 驗收只留一條：主代理說「做好了」之前要先自己確認。每次委派存下的任務說明、輸出和 outcomes 紀錄都拿掉了。
- 舊版保存在 lite-claude、lite-codex、lite-agy 三個 subagent-delegation repo。使用者確認新版沒問題後，舊版會搬進這個 repo 歸檔。
