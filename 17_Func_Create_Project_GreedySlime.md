### 使用 Loki 上傳無標籤文本資料，依據語意計算並生成分群模型。

## 目錄：
[1. 在 Loki 網頁界面建立 GreedySlime 分類模型](#在-loki-網頁界面建立-greedyslime-分類模型)

[2. 使用 LokiTool API 建立 GreedySlime 分類模型](#使用-lokitool-api-建立-greedyslime-分類模型)

### 在 Loki 網頁界面建立 GreedySlime 分類模型

1. 建立專案
    在您登入 [Loki](https://api.droidtown.co/loki/) 之後，首先輸入您的專案名稱，並點選 `建立專案` 按鈕：

    ![建立 Loki 專案](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Kumoko/Kumoko_GreedySlime_01.png?raw=true)

    點選後會開啟選擇專案的界面，請依照下圖的指示操作：

    ![選擇專案內容](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/GreedySlime/GreedySlime_01.png?raw=true)

    完成之後，您就可以在下面的專案列表內找到剛剛建立的專案了，點選專案名稱即可進入該專案頁面。

2. 上傳資料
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

3. 部署模型
    上傳資料後，按下右側的 `部署模型`，Loki GreedySlime 便會根據您的資料開始建立分類模型。此時 GreedySlime 會開啟勿擾模式，將專案上鎖，待分析完成後您才可以重新進入。

    ![GreedySlime 分析中](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/GreedySlime/GreedySlime_03.png?raw=true)

    若您在模型建置完成後有新的資料要上傳，則在上傳完成後再點選一次 `部署模型`，即可依照專案內的資料重新分析。

> [!IMPORTANT]
> 
> 每次分析完畢後，GreedySlime 會自動生成一個附屬的 `句型分析模型` 專案。數學計算題如果沒有過程，老師依然不會給分，所以請 **不要** 刪除該專案，否則會影響到您模型的效果。

4. 測試工具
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
在使用 GreedySlime 測試工具時，時常會遇到分群內容過長，無法一眼了解內容資訊。您可以設定生成模型，讓 LLM 助你一臂之力，生成每個文本在對應類別內的摘要，方便閱讀與理解每個分群的內容。

點擊左側的 `設定生成模型`，應該會跳出如下圖的視窗： 

![NeuroKumoko 設定生成模型](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Kumoko/Kumoko_GreedySlime_05.png?raw=true)

以在 `生成模型` 欄位選擇 `OpenAI ChatGPT` 為例，填入使用 chatGPT 所需的內容，後，按下 `儲存設定`，即可在使用 `測試工具` 時自動生成測試內容摘要。

> [!IMPORTANT]
> 
> 請務必詳細閱讀並勾選我們的 `免責聲明`！ 

使用生成模型，能讓您更快速的擷取重點。

### 使用 LokiTool API 建立 GreedySlime 分類模型

1. 建立專案
```python
from requests import post
from pprint import pprint

url = "https://api.droidtown.co/Loki/Call/"  #線上版 URL
#url = "https://nlu.droidtown.co/Loki/Call/"  #英文版線上 URL
payload = {
    #"username " : " ", # 這裡填入您在 https://api.droidtown.co 使用的帳號 email。     Docker 版不需要此參數！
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
    #"project ": " MeetingLog ", # 這裡填入您想要查詢的 project name。     線上版不需要此參數！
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