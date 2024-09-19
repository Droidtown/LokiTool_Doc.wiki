### 在處理特定的 NLP 任務時，時常會有一些語意相似的詞彙，因為使用字詞或是口語習慣的不同，而被斷詞系統切的過於破碎，導致分類和語意判斷上的困難。

已知模型中含有下列的句型：

![晚上會有一場大雨](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/UserDefined_Update/UDupdate_01.png?raw=true)

現在有幾句與上面的例句相似的內容需要處理：

> 晚上會有一場豪雨

> 晚上會有一場大豪雨

> 晚上會有一場超大豪雨

與模型中的句型比對，除了第一句內容正確之外，另外兩句都對不上。利用 Loki 的測試工具，得到測試句型的結構如下：

![晚上會有一場豪雨](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/UserDefined_Update/UDupdate_02.png?raw=true)

![晚上會有一場大豪雨](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/UserDefined_Update/UDupdate_03.png?raw=true)

![晚上會有一場超大豪雨](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/UserDefined_Update/UDupdate_04.png?raw=true)

在上述的例句中，`大雨`、`豪雨`、`大豪雨`、`超大豪雨` 等詞彙都是用來形容雨勢很大。但是因為用語的不同，這些相同意思的句子會被拆分成好幾種不同的句型，而導致分類太過瑣碎。

### 使用 Loki 提供的 `自定義辭典` 功能，將所有意義相近的詞彙都視為 `自定義詞彙`，方便統一使用。

首先，將 `大雨`、`豪雨`、`大豪雨`、`超大豪雨` 加入自定義辭典中：

![「大雨」相同詞彙加入自定義辭典](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/UserDefined_Update/UDupdate_05.png?raw=true)

重新分析句型後，剛剛錯誤的兩個例句在 Loki 中的句型分析如下：

![晚上會有一場大豪雨](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/UserDefined_Update/UDupdate_06.png?raw=true)

![晚上會有一場超大豪雨](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/UserDefined_Update/UDupdate_07.png?raw=true)

如此一來，只要使用 `晚上會有一場大雨` 這個句型就能對應到上述的所有語料了。

### 運用 `自定義辭典` 的功能，讓模型能夠識別具有相同意義的詞彙。使用 LokiTool API，您可以在專案中新增自定義辭典，將意義相近的詞彙統一整理。

更新以下的自定義辭典至專案 `(Weather)` 內的意圖 `(AskWeather)`。

- 中央氣象局、氣象局。
- 大雨、豪雨、大豪雨、超大豪雨。

```python
from requests import post
from pprint import pprint

#url = "https://api.droidtown.co/Loki/Call/"  #線上版 URL
#url = "https://nlu.droidtown.co/Loki/Call/"  #英文版線上 URL
url = "http://LokiTool_URL/loki/call/" #LokiCall Docker 版請自訂 URL
payload = {
    #"username " : " ", # 這裡填入您在 https://api.droidtown.co 使用的帳號 email。     Docker 版不需要此參數！
    #"loki_key " : " ", # 這裡填入您在 https://api.droidtown.co 登入後取得的 loki_key。 Docker 版不需要此參數！
    "project": "Weather", #專案名稱
    "func": "update_userdefined",
    "data": {
        "user_defined": { #自定義辭典
            "中央氣象局": ["氣象局"],
            "大雨": ["豪雨", "大豪雨", "超大豪雨"]
        }
    }
}

response = post(url, json=payload).json()
pprint(response)
```

輸出結果如下

```json
{
    "status": true,
    "msg": "Success!"
}
```
