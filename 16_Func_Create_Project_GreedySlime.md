### 使用 Loki 上傳無標籤文本資料，依據語意計算並生成分群模型。

> 本說明將會先後分別介紹如何以 `Loki 網頁界面` 與 `LokiTool API` 建立模型。[點擊這裡直接跳至 LokiTool API 說明](#使用-lokitool-api-建立-greedyslime-分類模型)。

## 目錄：
[1. 背景介紹](#背景介紹)

[2. 使用場景示範](#使用場景示範)

## 背景介紹

若您僅擁有未經分類的資料集，GreedySlime 可以幫您整理資料，依照文本內容做分群。輸入新文本時，此模型可判斷該文本所屬群組，並生成該群之大綱。

### 在 Loki 網頁界面建立 GreedySlime 分類模型

#### 建立專案
在您登入 [Loki](https://api.droidtown.co/loki/) 之後，首先輸入您的專案名稱，並點選`建立專案`按鈕：

![建立 Loki 專案](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Kumoko/Kumoko_GreedySlime_01.png?raw=true)

點選後會開啟選擇專案的界面，請依照下圖的指示操作：

![選擇專案內容](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/GreedySlime/GreedySlime_01.png?raw=true)

完成之後，您就可以在下面的專案列表內找到剛剛建立的專案了，點選專案名稱即可進入該專案頁面。

#### 上傳資料

在專案頁面的最上方即為 `上傳資料` 的區域：
![GreedySlime 上傳資料](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/GreedySlime/GreedySlime_02.png?raw=true)

> [!TIP]
> 
> 您需要使用提供的格式範本準備您的資料：
> - title: 文本顯示標題
> - content: 文本內容
> - keyword(可留空，但不可省略此欄位): 一些相對重要的詞彙，若文本內有出現這些詞彙，則在計算時會加權處理

點選 `瀏覽` 按鈕或將資料拖曳至 `上傳資料` 區域，彼時會出現資料確認的界面。

> [!TIP]
> 
> 準備好資料後，您可以依據您資料集的文本類型選擇對應的 `分句方法`：
> - 口語主題分句：口語化的資料，如會議記錄、講稿。
> - 書面文本分句：紙本文件格式，如合約條款、判決書。
>
> 選擇符合您資料內容的 `分句方法` 可以顯著提昇模型效果。

確認您的資料無誤後按下 `上傳` 即可。

資料成功上傳後，會顯示在下面的列表中。

#### 部屬模型
上傳資料後，按下右側的 `部屬模型`，Loki GreedySlime 便會根據您的資料開始建立分類模型。此時 GreedySlime 會開啟勿擾模式，將專案上鎖，待分析完成後您才可以重新進入。

![GreedySlime 分析中](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/GreedySlime/GreedySlime_03.png?raw=true)

若您在模型建置完成後有新的資料要上傳，則在上傳完成後再點選一次 `部屬模型`，即可依照專案內的資料重新分析。

> [!IMPORTANT]
> 
> 每次分析完畢後，GreedySlime 會自動生成一個附屬的 `句型分析模型` 專案。數學計算題如果沒有過程，老師依然不會給分，所以請 **不要** 刪除該專案，否則會影響到您模型的效果。

#### 測試工具
在模型建立完後，您就可以透過 `測試工具` 使用剛建立好的模型，判斷新資料屬於哪一個分類。

> [!TIP]
> 
> - content: 欲判斷分類的測試文本內容（內容與建模資料集格式越接近，效果越好！）
> - keyword(非必填): 模型須注意的特殊詞彙（同上傳資料的 `keyword`）
> - count(1~5): 輸出幾個最接近的分類數目，預設為 1（即只輸出最接近的那個分類）
> - feature: 可調整加權的資料屬性，在您勾選後，模型會自動加重這些屬性的權重，以作為判斷分類時的依據。屬性的內容請參照 [Articut POS 說明文件](https://api.droidtown.co/document/#Pos)。

> [!IMPORTANT]
>
> 在使用測試工具時，每次測試完的段落，其結果會被 GreedySlime 被記錄下來。若想重新測試此段落，請稍微修改裡面的內容。只移除句尾的標點符號也行得通唷！

#### 設定生成模型
在使用 GreedySlime 測試工具時，時常會遇到分群內容過長，無法一眼了解內容資訊。您可以設定生成模型，生成每個文本在對應類別內的摘要，方便閱讀與理解每個分群的內容。

點擊左側的 `設定生成模型`，應該會跳出如下圖的視窗： 

![NeuroKumoko 設定生成模型](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Kumoko/Kumoko_GreedySlime_05.png?raw=true)

以在 `生成模型` 欄位選擇 `OpenAI ChatGPT` 為例，填入使用 chatGPT 所需的內容，後，按下 `儲存設定`，即可在使用 `測試工具` 時自動生成測試內容摘要。

> [!IMPORTANT]
> 
> 請務必詳細閱讀並勾選我們的 `免責聲明`！ 

使用生成模型，能讓您更快速的擷取重點。

### 使用 LokiTool API 建立 GreedySlime 分類模型

#### 建立專案
```python
from requests import post
from pprint import pprint

url = "https://api.droidtown.co/Loki/Call/"  #線上版 URL
#url = "https://nlu.droidtown.co/Loki/Call/"  #英文版線上 URL
payload = {
    #"username" : "", # 這裡填入您在 https://api.droidtown.co 使用的帳號 email。     Docker 版不需要此參數！
    "func": "create_project",
    "data": {
        "name": "MeetingLog", # 這裡填入您想要在 Loki 上建立的專案名稱
        "type": "greedy_slime" # 代表要建立分群模型
    }
}

response = post(url, json=payload).json()
pprint(response)
```

成功建立專案時，您應該會得到以下的 response：

```python
    {
        "status": true,
        "msg": "Success!",
        #"loki_key" : "" # 每個專案會有一個其專屬的專案金鑰(loki_key)。     Docker 版不會回傳此參數！
    }
```

#### 新增文件
```python
from requests import post
from pprint import pprint

#url = "https://api.droidtown.co/Loki/Call/"  #線上版 URL
#url = "https://nlu.droidtown.co/Loki/Call/"  #英文版線上 URL
url = "http://LokiTool_URL/loki/call/" #LokiCall Docker 版請自訂 URL
payload = {
    "username" : "", # 這裡填入您在 https://api.droidtown.co 使用的帳號 email。     Docker 版不需要此參數！
    "loki_key" : "", # 這裡填入您在 https://api.droidtown.co 登入後取得的 loki_key。 Docker 版不需要此參數！
    "func": "insert_document",
    "data": {
        "document": [
            {
                "title": "範例標題1",
                "content": "範例內文1",
                "keyword": ["keyword1"] # 可留空，但不可省略
            },
            {
                "title": "範例標題2",
                "content": "範例內文2",
                "keyword": ["keyword2"] # 可留空，但不可省略
            },
            {
                "title": "範例標題3",
                "content": "範例內文3",
                "keyword": ["keyword3", "keyword4"] # 可留空，但不可省略
            }
        ]
    }
}

response = post(url, json=payload).json()
pprint(response)
```

輸出結果如下

```json
{
    "status": true,
    "msg": "Success!",
    "result_list": []
}
```

#### 部屬模型
```python
from requests import post
from pprint import pprint

#url = "https://api.droidtown.co/Loki/Call/"  #線上版 URL
#url = "https://nlu.droidtown.co/Loki/Call/"  #英文版線上 URL
url = "http://LokiTool_URL/loki/call/" #LokiCall Docker 版請自訂 URL
payload = {
    "username" : "", # 這裡填入您在 https://api.droidtown.co 使用的帳號 email。     Docker 版不需要此參數！
    "loki_key" : "", # 這裡填入您在 https://api.droidtown.co 登入後取得的 loki_key。 Docker 版不需要此參數！
    "func": "deploy_model",
    "data": {}
}

response = post(url, json=payload).json()
pprint(response)
```

輸出結果如下：

```json
{
    "msg": "Success!",
    "status": true
}
```

#### 檢查模型部屬狀態

```python
from requests import post
from pprint import pprint

#url = "https://api.droidtown.co/Loki/Call/"  #線上版 URL
#url = "https://nlu.droidtown.co/Loki/Call/"  #英文版線上 URL
url = "http://LokiTool_URL/loki/call/" #LokiCall Docker 版請自訂 URL
payload = {
    "username" : "", # 這裡填入您在 https://api.droidtown.co 使用的帳號 email。     Docker 版不需要此參數！
    "loki_key" : "", # 這裡填入您在 https://api.droidtown.co 登入後取得的 loki_key。 Docker 版不需要此參數！
    "func": "check_model",
    "data": {}
}

response = post(url, json=payload).json()
pprint(response)
```

輸出結果如下：

##### 模型分析中
```json
{
    "msg": "Model is deploying...",
    "progress_status": "processing",
    "status": true
}
```
##### 分析完成
```json
{
    "msg": "Success!",
    "progress_status": "completed",
    "status": true
}
```

#### 獲取模型詳細資訊
```python
from requests import post
from pprint import pprint

url = "https://api.droidtown.co/Loki/Call/"  #線上版 URL
#url = "https://nlu.droidtown.co/Loki/Call/"  #英文版線上 URL
#url = "http://LokiTool_URL/loki/call/" #LokiCall Docker 版請自訂 URL
payload = {
    "username" : "", # 這裡填入您在 https://api.droidtown.co 使用的帳號 email。     Docker 版不需要此參數！
    "loki_key": "", # 這裡填入您在 https://api.droidtown.co 登入後取得的 loki_key。     Docker 版不需要此參數！
    #"project": "MeetingLog", # 這裡填入您想要查詢的 project name。     線上版不需要此參數！
    "func": "get_info",
    "data": {}
}

response = post(url, json=payload).json()
pprint(response)
```


輸出結果如下

```json
{
    "msg": "Success!",
    "result": {
        "cluster": {
            "cluster_1": {
                "key_info": [
                    "關鍵詞1",
                    "關鍵詞2",
                ],
                "source": [
                    "段落1",
                    "段落2"
                ],
            "document_count": 2,
            "project_name": "MeetingLog"
            }
        }
    },
    "status": true
}
```

## 使用場景示範

假設您今天是一位輿情分析師，現在想要分析國會的會議記錄，但是由於會議記錄字數冗長、內容繁雜，加上記錄中存在許多口語助詞，使您看得眼花撩亂，不知從何開始整理。

我們的 GreedySlime 可以幫您解決這個問題！

> [!NOTE]
> 
> GreedySlime 為 `文本分群` 模型，可以將 `未帶有標籤` 的資料自動分段，並把文本意義相近的段落聚攏成一個群(cluster)。

欲使用 GreedySlime 前，您需要先在 Loki 內 [建立一個文本分群專案](#建立專案)。

建立專案好了之後，您只需要將國會會議記錄準備成下列的格式即可（[下載範例資料](https://github.com/Droidtown/LokiTool_Doc/blob/main/exampleFile/test_GreedySlime.json)）：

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

[上傳資料](#上傳資料) 至 Loki，並選擇適合的 `分句方法`。以 `國會委員會議紀錄` 為例，選擇 `口語主題分句` 的效果較佳。準備完成之後，便可以開始 [部屬模型](#部屬模型) 了。

經過一段時間的分析後，可以看到 GreedySlime 已經自動幫我們將這兩份會議記錄分成 44 個群組了！

![GreedySlime 分析中](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/GreedySlime/GreedySlime_04.png?raw=true)


現在有一段新的會議紀錄，我們將其輸入 [測試工具](#測試工具) 中([查看測試資料](https://github.com/Droidtown/LokiTool_Doc/blob/main/demoFile/test_GreedySlime.txt))：
> 建議四的處理說明：1、本院前於103年建置立法院開放資料服務平臺，當時提供原始檔案類、議事類、委員類、會議類、質詢類與其他類等6大類，共35項開放資料集，後調整為34項資料集。為提升系統使用效益與服務量能，本院分別於34個資料集內，新增API程式，讓民眾可自行輸入參數條件，以獲取所需之資料範圍與格式。另外，額外提供預算中心研究成果、法制局研究成果、法律提案、委員發言之API。本院於110年新增「機關權威檔」、「法名稱權威檔」、「同義詞權威檔」等3個資料集及其API程式；另於112年新增「委員會公聽會報告資訊」、「院會表決資料」及「三讀通過條文＆附帶決議資訊」等3個資料集，後續亦將提供其API程式。3、目前網站總計是提供40項的資料集以及41項的API程式。以上說明。\n主席：好，謝謝。大家有沒有什麼補充意見，或是有一些詢問？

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