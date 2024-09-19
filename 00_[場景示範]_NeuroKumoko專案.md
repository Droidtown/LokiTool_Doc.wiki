### 使用場景示範

假設您是一位資深的人事經理，正值求職旺季的現在，公司又收到了一大批來應徵的履歷。由於公司招募的職位形形色色，縱使您深耕產業許久，閱人無數，也需要耗費大量的時間，先將這些履歷依照應徵的職缺一一分類。

> NeuroKumoko：這時候就輪到我出場了！

> [!NOTE]
> 
> NeuroKumoko 作為一個 `文本分類` 模型，擅長處理的是 `帶有人工標籤` 的資料。已經過分類的求職自傳就是帶有標籤(職業類別)的文本資料。

要使用 NeuroKumoko，您需要先在 Loki 內 [建立一個文本分類專案](#建立專案)。

作為資深 HR，想要將每一份履歷依照「職業類別」分類，那您可以準備如以下的資料（[下載範例資料](https://github.com/Droidtown/LokiTool_Doc/blob/main/demoFile/demo_NeuroKumoko.json)）：
```python
[
    {
        "label": "RD工程師", # 要分類的「職業類別」
        "title": "員工1", # 應徵者姓名
        "content": "我的名子是員工1，畢業於中央大...", # 履歷內容
        "keyword": ["工程師","開發"] # 自由填入與「RD 工程師」相關的詞彙
    },
    {
        "label": "RD工程師", # 要分類的「職業類別」
        "title": "員工2", # 應徵者姓名
        "content": "本人家住台中出生於台北縣我於民...", # 履歷內容
        "keyword": ["工程師","開發"] # 自由填入與「RD 工程師」相關的詞彙
    },
    {
        "label": "行銷專員", # 要分類的「職業類別」
        "title": "員工3", # 應徵者姓名
        "content": "在四年多步伐快速的公關經驗中，...", # 履歷內容
        "keyword": ["公關", "行銷"] # 自由填入與「行銷專員」相關的詞彙
    },
    ...
]
```

將以上的 [資料上傳](#上傳資料) 至模型中，並 [部署模型](#部署模型)。

NeuroKumoko 會開始分析，基於這份範例資料建立一個 `工作職類` 的分類模型。這個模型可以將輸入的自傳依照 `RD工程師` 與 `行銷專員` 兩種職類標籤做分類。

現在我們有一句新的職類描述([查看測試資料](https://github.com/Droidtown/LokiTool_Doc/blob/main/demoFile/test_NeuroKumoko.txt))：
> 2008/07 起 任職為台達電子 軟韌體主任工程師

則我們可以在 [測試工具](#測試工具) 內直接輸入這句文本，判斷其分類：

![NeuroKumoko 測試工具](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Kumoko/Kumoko_06.png?raw=true)

可以看到模型判斷此段工作敘述最接近於 `RD工程師`，相對於另一個標籤 `行銷專員` 來說，此分類結果是準確的。

若您想要模型進一步的給出判斷依據、關鍵詞彙等資訊，您可以在模型內 [設定生成模型](#設定生成模型)。

設定好生成模型後重新執行測試工具，會得到以下的結果：

![NeuroKumoko 測試工具](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Kumoko/Kumoko_07.png?raw=true)