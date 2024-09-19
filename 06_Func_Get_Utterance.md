### 使用 LokiTool API，您可以快速獲得特定意圖中的所有句子。

以下詳述獲取專案 `(Weather)` 內意圖 `(AskWeather)` 的所有句子。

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
    "func": "get_utterance"
}

response = post(url, json=payload).json()
pprint(response)
```

成功獲得一個意圖內的所有文句時，您應該會得到以下的 response：

```json
{
    "status": true,
    "msg": "Success!",
    "result_list": [
    	"下午會不會下雨？",
    	"今天天氣如何？"
    ]
}
```

藉由串接上述的 Loki API，即可獲得 Loki 的專案 `(Weather)` 的意圖 `(AskWeather)` 內建立的所有句型。