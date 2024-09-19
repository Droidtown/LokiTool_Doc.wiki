### 使用 Loki NeuroKumoko 上傳已設立標籤的文本資料，建立分類模型。

## 目錄
[1. 在 Loki 網頁界面建立 NeuroKumoko 分類模型](#在-loki-網頁界面建立-neurokumoko-分類模型)

[2. 使用 Lokitool API 建立 NeuroKumoko 分類模型](#使用-lokitool-api-建立-neurokumoko-分類模型)

### 在 Loki 網頁界面建立 NeuroKumoko 分類模型

1. 建立專案
    在您登入 [Loki](https://api.droidtown.co/loki/) 之後，首先輸入您的專案名稱，並點選 `建立專案` 按鈕：

    ![建立 Loki 專案](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Kumoko/Kumoko_GreedySlime_01.png?raw=true)

    點選後會開啟選擇專案的界面，請依照下圖的指示操作：

    ![選擇專案內容](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Kumoko/Kumoko_02.png?raw=true)

    完成之後，您就可以在下面的專案列表內找到剛建立的專案了，點選專案名稱即可進入該專案頁面。

2. 上傳資料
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

3. 部署模型
    上傳資料後，按下右側的 `部署模型`，NeruoKumoko 便會開始建立分類模型。此時 NeuroKumoko 會開啟勿擾模式，將專案上鎖，待分析完成後您才可以重新進入。

    ![NeuroKumoko 分析中](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Kumoko/Kumoko_04.png?raw=true)

    只須一杯咖啡的時間，NeuroKumoko 就可以將模型建置完成，省去您親自閱讀每篇求職自傳的時間！
    若您在模型建置完成後有新的資料要上傳，則在上傳完成後再點選一次 `部署模型`，即可依照專案內的資料重新分析。

> [!IMPORTANT]
> 
> 每次分析完畢後，NeuroKumoko 會自動生成一個附屬的 `句型分析模型` 專案。數學計算題如果沒有過程，老師依然不會給分，所以請 **不要** 刪除該專案，否則會影響到您模型的效果。

4. 測試工具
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

#### 設定生成模型
如果有需要生成摘要，在使用測試工具時，除了判斷一段文本所屬的分類，您可以設定生成模型，讀取輸入文本的內容並生成對應類別的摘要。

點擊左側的 `設定生成模型`，應該會跳出如下圖的視窗： 

![NeuroKumoko 設定生成模型](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Kumoko/Kumoko_GreedySlime_05.png?raw=true)

以在 `生成模型` 欄位選擇 `OpenAI ChatGPT` 為例，填入使用 chatGPT 所需的內容，後，按下 `儲存設定`，即可在使用 `測試工具` 時自動生成測試內容摘要。

> [!IMPORTANT]
> 
> 請務必詳細閱讀並勾選我們的 `免責聲明`！ 

設定好生成模型後，即可在判斷分類時請生成模型生成摘要。

### 使用 LokiTool API 建立 NeuroKumoko 分類模型

下列詳述使用 LokiTool API 操作 NeuroKumoko 分類模型。

1. 建立 NeuroKumoko (文本分類) 專案
```python
from requests import post
from pprint import pprint

url = "https://api.droidtown.co/Loki/Call/"  #線上版 URL
#url = "https://nlu.droidtown.co/Loki/Call/"  #英文版線上 URL
payload = {
    #"username " : " ", # 這裡填入您在 https://api.droidtown.co 使用的帳號 email。     Docker 版不需要此參數！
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
        #"loki_key " : " " # 每個專案會有一個其專屬的專案金鑰(loki_key)。     Docker 版不會回傳此參數！
    }
```

2. 新增文件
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


3. 部署模型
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

4. 檢查模型部署狀態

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

5. 獲取模型詳細資訊
```python
from requests import post
from pprint import pprint

url = "https://api.droidtown.co/Loki/Call/"  #線上版 URL
#url = "https://nlu.droidtown.co/Loki/Call/"  #英文版線上 URL
#url = "http://LokiTool_URL/loki/call/" #LokiCall Docker 版請自訂 URL
payload = {
    "username" : "", # 這裡填入您在 https://api.droidtown.co 使用的帳號 email。     Docker 版不需要此參數！
    "loki_key": "", # 這裡填入您在 https://api.droidtown.co 登入後取得的 loki_key。     Docker 版不需要此參數！
    #"project ": " CV_classification ", # 這裡填入您想要查詢的 project name。     線上版不需要此參數！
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