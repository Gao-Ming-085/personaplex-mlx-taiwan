# PersonaPlex (即時中英越翻譯與防斷線加強版)

這是一個基於 Kyutai Moshi 架構與 NVIDIA PersonaPlex 的修改分支，主要加強了網頁版的對話體驗，適合用來練習英文口說與對話！

## ✨ 新增功能 (Features Added)
1. **即時三語對照翻譯面板 (Tri-lingual Translation Overlay)**: 
   加入可拖曳的懸浮翻譯視窗，即時將 AI 的英文回覆翻譯為「繁體中文」與「越南文」。
2. **使用者語音辨識與翻譯 (User Speech Transcription)**:
   直接整合瀏覽器內建 Web Speech API，不只會顯示 AI 說的句子，連「你對麥克風說的英文」也會即時打字並翻譯在畫面上，能幫助確認 AI 是否正確聽懂發音！ *(對話會清楚標註 `[You]:` 與 `[AI]:` 方便區別)*
3. **優化底層運算阻塞 (Asyncio Starvation Fix)**:
   修復了因為 Mac 本機執行大模型時，導致網路封包非同步塞車的底層問題，徹底避免「AI 突然假死、靜音無回應」的狀況。
4. **突破 1.5 分鐘聊天限制 (Extended Session Limit)**:
   針對原廠預設的 `4000 steps` (導致約 1 分 40 秒後會穩定強迫斷線當機) 上限，已大幅放寬至 `72000 steps`！現在可以與 AI 暢聊超過 1.5 小時不斷線。

## 🚀 執行方法 (Quick Start)

請先確保安裝了所有原本的核心套件以及額外新增的翻譯套件：
```bash
pip install -r requirements.txt
```

執行伺服器時，請務必加上 `--static dist_local` 以載入修改後的客製化網頁介面：
```bash
python -m personaplex_mlx.local_web -q 4 --voice NATF2 --static dist_local
```

接著開啟瀏覽器前往 `http://localhost:8998`，點擊 Connect，並同意麥克風授權，即可享受極低延遲的即時語音對話！
