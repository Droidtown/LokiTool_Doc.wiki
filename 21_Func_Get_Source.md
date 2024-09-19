### 使用  LokiTool API，取得 GreedySlime 模型內各文本的來源出處

> 適用於 `GreedySlime(文本分群)` 模型。

在使用 Loki 的 GreedySlime 專案，將來源文本做分群後，即可得到一個擁有許多群組的模型。
每個群組中的文本都是由您輸入的資料中產生的，並且我們都可以找到其來源！

### 在 Loki 網頁界面找到文本來源

在您登入 [Loki](https://api.droidtown.co/loki/) 之後，選擇您要的 GreedySlime 專案進入。

進入專案後，點選任一一個分群，即可看到每篇文本的右方有一個綠色的 `Get Source` 按鈕：

![Get Source 按鈕](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Get_Source/GetSource_01.png?raw=true)

點選後即可查看其在哪篇文本的哪一段位置：

![找到文本位置](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Get_Source/GetSource_02.png?raw=true)


### 在 Loki Tool API 找到文本來源

以下詳述在專案 `(Weather)` 內設定生成模型的程式範例。

```python
from requests import post
from pprint import pprint

#url = "https://api.droidtown.co/Loki/Call/"  #線上版 URL
#url = "https://nlu.droidtown.co/Loki/Call/"  #英文版線上 URL
url = "http://LokiTool_URL/loki/call/" #LokiCall Docker 版請自訂 URL
payload = {
    #"username " : " ", # 這裡填入您在 https://api.droidtown.co 使用的帳號 email。     Docker 版不需要此參數！
    #"loki_key " : " ", # 這裡填入您在 https://api.droidtown.co 登入後取得的 loki_key。 Docker 版不需要此參數！
    "project": "", #專案名稱 (請先在 Loki 的設定網頁裡建立一個 Project 以便取得它的專案金鑰 (loki_key)。   線上版不需要此參數！
    "func": "get_source",
    "data": {
        "source": "" # 這裡填入您想要得到來源出處的對應文本
    }
}

response = post(url, json=payload).json()
pprint(response)
```

成功找到文本來源時，您應該會得到如以下的 response：

> [!NOTE]
>
> response 內 `result` 各欄位說明：
>   - `content`: 整篇來源文本的內容
>   - `end`: 搜尋文本結束的位置(字元數目)
>   - `start`: 搜尋文本開始的位置(字元數目)
>   - `title`: 該來源文本的標題

```json
{
    "status": true,
    "result": {
        "content": "這裡會回覆來源出處整段文本",
        "end": 5290,
        "start": 5280,
        "title": "這裡會回覆該文章標題"
    },
}

```
