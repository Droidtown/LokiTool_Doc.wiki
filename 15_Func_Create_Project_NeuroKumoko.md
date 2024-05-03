### 使用 Loki NeuroKumoko 上傳已設立標籤的文本資料，建立分類模型。

> 本說明將會先後分別介紹如何以 `Loki 網頁界面` 與 `LokiTool API` 建立模型。[點擊這裡直接跳至 LokiTool API 說明](#使用-lokitool-api-建立-neurokomoko-分類模型)。

## 目錄：
[1. 背景介紹](#背景介紹)

[2. 使用場景示範](#使用場景示範)

## 背景介紹

在建立一套分類模型的過程中，「資料」是其中最為重要的一環。好的資料不僅能讓您在建立模型時事半功倍，也能保證模型的輸出表現。

若您擁有已標記完成的資料集，NeuroKumoko 可以依照您給定的標籤建立資料模型。當輸入新文本時，此模型可判斷該文本所屬標籤，並生成該分類的大綱。

### 在 Loki 網頁界面建立 NeuroKumoko 分類模型

#### 建立專案
在您登入 [Loki](https://api.droidtown.co/loki/) 之後，首先輸入您的專案名稱，並點選`建立專案`按鈕：

![建立 Loki 專案](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Kumoko/Kumoko_GreedySlime_01.png?raw=true)

點選後會開啟選擇專案的界面，請依照下圖的指示操作：

![選擇專案內容](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Kumoko/Kumoko_02.png?raw=true)

完成之後，您就可以在下面的專案列表內找到剛建立的專案了，點選專案名稱即可進入該專案頁面。

#### 上傳資料

在專案頁面的最上方即為 `上傳資料` 的區域：
![NeuroKumoko 上傳資料](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Kumoko/Kumoko_03.png?raw=true)

> [!TIP]
> 
> 使用提供的格式範本準備您的資料：
> - label: 自訂分類標籤，該文本對應的分類
> - title: 文本顯示標題
> - content: 文本內容
> - keyword(可留空，但不可省略此欄位): 一些相對重要的詞彙，若文本內有出現這些詞彙，則在計算時會加權處理

準備好資料後，點選 `瀏覽` 按鈕或將資料拖曳至 `上傳資料` 區域，彼時會出現資料確認的界面，確認您的資料無誤後按下 `上傳` 即可。

資料成功上傳後，會顯示在下面的列表中。

#### 部屬模型
上傳資料後，按下右側的 `部屬模型`，NeruoKumoko 便會開始建立分類模型。此時 NeuroKumoko 會開啟勿擾模式，將專案上鎖，待分析完成後您才可以重新進入。

![NeuroKumoko 分析中](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Kumoko/Kumoko_04.png?raw=true)

只須一杯咖啡的時間，NeuroKumoko 就可以將模型建置完成，省去您親自閱讀每篇求職自傳的時間！

若您在模型建置完成後有新的資料要上傳，則在上傳完成後再點選一次 `部屬模型`，即可依照專案內的資料重新分析。

> [!IMPORTANT]
> 
> 每次分析完畢後，NeuroKumoko 會自動生成一個附屬的 `句型分析模型` 專案。數學計算題如果沒有過程，老師依然不會給分，所以請 **不要** 刪除該專案，否則會影響到您模型的效果。

#### 測試工具
在模型建立完後，您就可以透過 `測試工具` 使用剛建立好的模型，判斷新的資料屬於哪一個分類。

> [!TIP]
> 
> - content: 欲判斷分類的測試文本內容（內容與建模資料集格式越接近，效果越好！）
> - keyword(非必填): 模型須注意的特殊詞彙（同上傳資料的 `keyword`）
> - count(1~5): 輸出幾個最接近的分類數目，預設為 1（即只輸出最接近的那個分類）
> - feature: 可調整加權的資料屬性，在您勾選後，模型會自動加重這些屬性的權重，以作為判斷分類時的依據。屬性的內容請參照 [Articut POS 說明文件](https://api.droidtown.co/document/#Pos)。

> [!IMPORTANT]
>
> 在使用測試工具時，每次測試完的段落，其結果會被 NeuroKumoko 被記錄下來。若想重新測試此段落，請稍微修改裡面的內容。只移除句尾的標點符號也行得通唷！

### 設定生成模型
在使用測試工具時，除了判斷一段文本所屬的分類，您也可以設定生成模型，讀取輸入文本的內容並生成對應類別的摘要。

點擊左側的 `設定生成模型`，應該會跳出如下圖的視窗： 

![NeuroKumoko 設定生成模型](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Kumoko/Kumoko_GreedySlime_05.png?raw=true)

以在 `生成模型` 欄位選擇 `OpenAI ChatGPT` 為例，填入使用 chatGPT 所需的內容，後，按下 `儲存設定`，即可在使用 `測試工具` 時自動生成測試內容摘要。

> [!IMPORTANT]
> 
> 請務必詳細閱讀並勾選我們的 `免責聲明`！ 

設定好生成模型後，即可在判斷分類時請生成模型生成摘要。

### 使用 LokiTool API 建立 NeuroKumoko 分類模型

下列詳述使用 LokiTool API 操作 NeuroKumoko 分類模型。

#### 建立 NeuroKumoko (文本分類) 專案
```python
from requests import post
from pprint import pprint

url = "https://api.droidtown.co/Loki/Call/"  #線上版 URL
#url = "https://nlu.droidtown.co/Loki/Call/"  #英文版線上 URL
payload = {
    #"username" : "", # 這裡填入您在 https://api.droidtown.co 使用的帳號 email。     Docker 版不需要此參數！
    "func": "create_project",
    "data": {
        "name": "CV_classification", # 這裡填入您想要在 Loki 上建立的專案名稱
        "type": "neuro_kumoko" # 代表要建立分類模型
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
                "label": "標籤1",
                "title": "範例標題1",
                "content": "範例內文1",
                "keyword": ["keyword1"] # 可留空，但不可省略
            },
            {
                "label": "標籤1",
                "title": "範例標題2",
                "content": "範例內文2",
                "keyword": ["keyword2"] # 可留空，但不可省略
            },
            {
                "label": "標籤2",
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
    #"project": "CV_classification", # 這裡填入您想要查詢的 project name。     線上版不需要此參數！
    "func": "get_info",
    "data": {}
}

response = post(url, json=payload).json()
pprint(response)
```

輸出結果如下

```json
{
    "status": true,
    "msg": "Success!",
    "result": {
        "project_name": "CV_classification",
        "label": {
            "類別1": [
                {
                    "title": "資料1",
                    "content": "資料內容1"
                },
                {
                    "title": "資料2",
                    "content": "資料內容2"
                },
                {
                    "title": "資料3",
                    "content": "資料內容3"
                }
            ],
            "類別2": [
                {
                    "title": "資料4",
                    "content": "資料內容4"
                },
                {
                    "title": "資料5",
                    "content": "資料內容5"
                }
            ]
        },
        "document_count": 5
    }
}
```

## 使用場景示範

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
        "keyword": ["工程師","開發"] # 自由填入與「RD工程師」相關的詞彙
    },
    {
        "label": "RD工程師", # 要分類的「職業類別」
        "title": "員工2", # 應徵者姓名
        "content": "本人家住台中出生於台北縣我於民...", # 履歷內容
        "keyword": ["工程師","開發"] # 自由填入與「RD工程師」相關的詞彙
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

將以上的 [資料上傳](#上傳資料) 至模型中，並 [部屬模型](#部屬模型)。

NeuroKumoko 會開始分析，基於這份範例資料建立一個 `工作職類` 的分類模型。這個模型可以將輸入的自傳依照 `RD工程師` 與 `行銷專員` 兩種職類標籤做分類。

現在我們有一句新的職類描述([查看測試資料](https://github.com/Droidtown/LokiTool_Doc/blob/main/demoFile/test_NeuroKumoko.txt))：
> 2008/07起 任職為台達電子 軟韌體主任工程師

則我們可以在 [測試工具](#測試工具) 內直接輸入這句文本，判斷其分類：

![NeuroKumoko 測試工具](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Kumoko/Kumoko_06.png?raw=true)

可以看到模型判斷此段工作敘述最接近於 `RD工程師`，相對於另一個標籤 `行銷專員` 來說，此分類結果是準確的。

若您想要模型進一步的給出判斷依據、關鍵詞彙等資訊，您可以在模型內 [設定生成模型](#設定生成模型)。

設定好生成模型後重新執行測試工具，會得到以下的結果：

![NeuroKumoko 測試工具](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Kumoko/Kumoko_07.png?raw=true)
