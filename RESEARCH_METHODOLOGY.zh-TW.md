# 研究方法

[English](RESEARCH_METHODOLOGY.md) · [繁體中文](RESEARCH_METHODOLOGY.zh-TW.md)

Development 研究持續迭代：Agent 使用已觀察結果提出假設、改善策略、搜尋參數及評估組合貢獻。探索試次記錄資料曝光、選擇與結果。既有事件研究 Campaign 是研究入口之一，其各階段逐步回答更強的問題。

組合研究方向以共享資金下的邊際貢獻評估策略與元件；實作狀態由私人 repository 記錄。

```mermaid
flowchart TD
    A[Stage 1: 市場事件資訊] --> B[Stage 2: 事件後路徑]
    B --> C[Stage 3: 執行成本]
    C --> D[受限 Stage4A 設計準備]
    D --> E[Human 授權的 Stage 4 Formal]
    E --> F[候選方案凍結與保護性驗證]
```

## 研究規則與權限

**時間點一致的資料：** 策略決策使用模擬決策時點已知的資訊。資料缺口明確記錄。

**探索與確認：** 探索性研究使用已觀察結果並記錄試次。確認性實驗在觀察目標結果前凍結設計與判準；獨立驗證使用未曝光資料。既有 Stage Campaign 保留 preregistration 與 Git Seal 契約。

**量測不等於晉級：** Formal 執行成功，不代表科學決策自動 `ADVANCE`。機械 Criteria 檢查封存標準；研究解讀另須考慮效果、不確定性、選擇偏差、覆蓋範圍與可支持的結論。

**科學審查不產生額外權限：** 對重要的研究設計及解讀，`research-campaign-operator` Skill 要求主要 Research Agent 協調方法與證據兩種 Reviewer 視角。意見可協助改善科學判斷，但不構成獨立的機械 Gate、由 Host 證實的科學認可或 Human 授權。

**研究自主權：** Agent 自主設計、執行及迭代 Development 研究。既有 Stage Campaign 的 Stage 1–3 Formal 與 bounded Stage4A preparation 依 fresh dispatch 執行。Stage 4 Formal、correctness/VOID、已消耗輪次修復、Forecast Evidence 與 Protected Holdout 都由 Human 控制。已使用的留出資料不能回頭調參。

**Terminal 研究紀錄不等於部署：** Campaign 完成後，合法的 Terminal Lineage 清單可封存為 READY，再發布並由 GitHub 工作流程整合到 `main`。READY 與有利的 Development 結果都只屬研究證據來源，不代表策略核准、實際部署或資金使用權限。

Research 與 Trading 保留獨立權限邊界：任何機械通過、Agent 意見或 CI 整合，都不會把研究假說悄悄升級為正式交易策略。
