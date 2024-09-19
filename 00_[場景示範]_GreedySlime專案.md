## 使用場景示範

假設您今天是一位輿情分析師，現在想要分析國會的會議記錄，但是由於會議記錄字數冗長、內容繁雜，加上記錄中存在許多口語助詞，使您看得眼花撩亂，不知從何開始整理。

我們的 GreedySlime 可以幫您解決這個問題！

> [!NOTE]
> 
> GreedySlime 為 `文本分群` 模型，可以將 `未帶有標籤` 的資料自動分段，並把文本意義相近的段落聚攏成一個群(cluster)。

欲使用 GreedySlime 前，您需要先在 Loki 內 [建立一個文本分群專案](#建立專案)。

建立專案好了之後，您只需要將國會會議記錄準備成下列的格式即可（[下載範例資料](https://github.com/Droidtown/LokiTool_Doc/blob/main/demoFile/demo_GreedySlime.json)）：

```python
[
    {
        "title": "﻿國會委員會第21次委員會議紀錄.",
        "content": "時　　間　中華民國112年11月9日（星期四）...",
        "keyword": []
    },
    {
        "title": "開放國會委員會第20次委員會議紀錄.",
        "content": "時　　間　中華民國112年8月17日（星期四）...",
        "keyword": []
    }
]
```

[上傳資料](#上傳資料) 至 Loki，並選擇適合的 `分句方法`。以 `國會委員會議紀錄` 為例，選擇 `口語主題分句` 的效果較佳。準備完成之後，便可以開始 [部署模型](#部署模型) 了。

經過一段時間的分析後，可以看到 GreedySlime 已經自動幫我們將這兩份會議記錄分成 44 個群組了！

![GreedySlime 分析中](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/GreedySlime/GreedySlime_04.png?raw=true)


現在有一段新的會議紀錄，我們將其輸入 [測試工具](#測試工具) 中([查看測試資料](https://github.com/Droidtown/LokiTool_Doc/blob/main/demoFile/test_GreedySlime.txt))：
> 建議四的處理說明：1、本院前於 103 年建置立法院開放資料服務平臺，當時提供原始檔案類、議事類、委員類、會議類、質詢類與其他類等 6 大類，共 35 項開放資料集，後調整為 34 項資料集。為提升系統使用效益與服務量能，本院分別於 34 個資料集內，新增 API 程式，讓民眾可自行輸入參數條件，以獲取所需之資料範圍與格式。另外，額外提供預算中心研究成果、法制局研究成果、法律提案、委員發言之 API。本院於 110 年新增「機關權威檔」、「法名稱權威檔」、「同義詞權威檔」等 3 個資料集及其 API 程式；另於 112 年新增「委員會公聽會報告資訊」、「院會表決資料」及「三讀通過條文 ＆ 附帶決議資訊」等 3 個資料集，後續亦將提供其 API 程式。3、目前網站總計是提供 40 項的資料集以及 41 項的 API 程式。以上說明。\n 主席：好，謝謝。大家有沒有什麼補充意見，或是有一些詢問？

![GreedySlime 測試工具](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/GreedySlime/GreedySlime_05.png?raw=true)

GreedySlime 判斷此段紀錄與剛剛分出的第 43 群最為相似。我們再來看看第 43 群的內容：

![GreedySlime cluster_43](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/GreedySlime/GreedySlime_06.png?raw=true)

由於內容太長了，所以我們並不能一眼就馬上看出這些內容之間的關聯性。這時候，就該請出我們的 [生成模型](#設定生成模型) 功能了！

設定完生成模型後，我們再重新看一次第 43 群的內容：

![NeuroKumoko cluster_43_2](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/GreedySlime/GreedySlime_07.png?raw=true)

可以看見紅框框內出現了這個分群的摘要與重點資訊！這樣您就不用再逐字閱讀群組內的每一個條目了。

接著我們重新執行測試工具，會得到以下的結果：
![GreedySlime 測試工具](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/GreedySlime/GreedySlime_08.png?raw=true)

如此一來，便可以一眼看出此分群的大綱與重點。