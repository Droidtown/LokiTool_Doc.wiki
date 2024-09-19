### 使用 LokiTool API，檢查該意圖內是否已經存在相似的句型，以避免重複輸入文句，徒增模型的大小。

以下列的句子為例：
> 今天天氣如何？
> 下午會不會下雨？

以下詳述在將其建至專案 `(Weather)` 的意圖 `(AskWeather)` 前，先使用此功能檢查是否意圖 `(AskWeather)` 內已經有相似的句型：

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
    "intent": "AskWeather", #意圖名稱
    "func": "match_utterance",
    "data": {
        "utterance": [ #比對的句子
            "今天天氣如何？",
            "下午會不會下雨？"
        ]
    }
}

response = post(url, json=payload).json()
pprint(response)
```

比對完成時，您應該會得到以下的 response：

```json
{
    "status": true,
    "msg": "Success!",
    "result_list": [
    	{"status": true, "msg": "Pattern same as [今天][天氣]如何？."},
    	{"status": true, "msg": "Pattern same as [下午]會不[會]下雨？."}
    ]
}
```

藉由串接上述的 Loki API，即可比對 Loki 的專案 `(Weather)` 的意圖 `(AskWeather)` 內是否有與 `今天天氣如何？` 和 `下午會不會下雨？` 相似的句型。