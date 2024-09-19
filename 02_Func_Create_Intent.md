### 使用 Loki 時，您可以在同一個專案下建立各種 `意圖`，以方便偵測語料，管理這份專案。

舉例來說，我們可以對天氣 `(Weather)` 採取以下幾個動作：
- 詢問今天整體天氣 `(AskWeather)`
- 詢問今天氣溫 `(AskTemperture)`
- 詢問今天降雨機率 `(AskRainfall)`
- ...

在 Loki 中，我們便可以依照這種分類方式，在專案 `Weather` 下新增如 `AskWeather`, `AskTemperture` 等意圖，將欲處理的句型依照種類來區分。

### 使用 LokiTool API，您可以直接新增 `意圖` 至 Loki 的專案中。

以下詳述在專案 `(Weather)` 中建立一個 `基本` 意圖 `(AskWeather)` 的程式步驟：

```python
from requests import post
from pprint import pprint

#url = "https://api.droidtown.co/Loki/Call/"  #線上版 URL
#url = "https://nlu.droidtown.co/Loki/Call/"  #英文版線上 URL
url = "http://LokiTool_URL/loki/call/" #LokiCall Docker 版請自訂 URL
payload = {
    #"username " : " ", # 這裡填入您在 https://api.droidtown.co 使用的帳號 email。     Docker 版不需要此參數！
    #"loki_key " : " ", # 這裡填入您在 https://api.droidtown.co 登入後取得的 loki_key。 Docker 版不需要此參數！
    "project": "Weather", #專案名稱 (請先在 Loki 的設定網頁裡建立一個 Project 以便取得它的專案金鑰 (loki_key)
    "intent": "AskWeather", #意圖名稱
    "func": "create_intent",
    "data": {
        "type": "basic" #意圖類別
    }
}

response = post(url, json=payload).json()
pprint(response)
```

成功建立意圖時，您應該會得到以下的 response：

```json
{
    "status": true,
    "msg": "Success!"
}
```

藉由串接上述的 Loki API，即可在 Loki 的專案 `(Weather)` 中建立一個名為 `AskWeather` 的意圖。