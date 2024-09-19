### 使用  LokiTool API，清空意圖內所有別名。

以下詳述清除專案 `(Weather)` 內意圖 `(AskWeather)` 的所有 Prompt 別名設定。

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
    "func": "reset_alias",
    "data": {}
}

response = post(url, json=payload).json()
pprint(response)
```

成功清除一個意圖內的所有別名設定時，您應該會得到以下的 response：

```json
{
    "status": true,
    "msg": "Success!"
}
```
