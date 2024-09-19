### 在使用生成模型時，經常會遇到模型不理解專業知識，而導致輸出內容錯誤，造成使用者的誤解。

舉例來說，若是向天氣相關的 assistant 詢問 `今天晚上會下雨嗎？`，可能會得到以下的回答：

> 晚上會有一場大雨。

> 晚上會有一場超大豪雨。

實際上，氣象署對於降雨有著明確的標準，依據降雨量將雨勢分為 `大雨`，`豪雨`，`大豪雨`，以及 `超大豪雨` 等階級。但是 assistant 並不一定知道這份標準，給出的回覆有可能使用了錯誤的字詞，讓使用者誤會降雨規模。

### 在使用 Assitant 時，導入額外的補充內容可以增加回覆的正確性。

1. 在專案裡進入任何一個有使用 Assistant 功能的 [**意圖**] 中，點選最下方的 `Assistant 內容管理`
    ![Assistant 內容管理](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Assistant_Insert/AssistantInsert_01.png?raw=true)

2. 在跳出來的視窗中點選 `新增內容`
    ![Assistant 新增內容](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Assistant_Insert/AssistantInsert_02.png?raw=true)

3. 取好對應的 `KEY`，將想補充的內容輸入至 `VALUE` 欄位中，完成後按下 `儲存內容`
    ![輸入欲加至 Assistant 的內容](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Assistant_Insert/AssistantInsert_03.png?raw=true)

如此一來，便可以將知識導入 Assistant，提昇回覆的正確性。

### 使用 LokiTool API，您可以快速新增大量的自定義 Assitant 內容至 Loki 中。

以下詳述在專案 `(Weather)` 內意圖 `(AskWeather)` 新增大量的 Assistant 內容。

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
    "func": "insert_assistant",
    "data": {
        "assistant": [ #Assistant 內容
            {"title": "大雨",
             "content": {
                "NAME": "大雨",
                "DESC": "24 小時累積雨量達 80 毫米以上，或時雨量達 40 毫米以上之降雨現象。"}},
            {"title": "豪雨", 
             "content": {
                "NAME": "豪雨",
                "DESC": "24 小時累積雨量達 200 毫米以上，或 3 小時累積雨量達 100 毫米以上之降雨現象。"}},
            {"title": "大豪雨", 
             "content": {
                "NAME": "大豪雨",
                "DESC": "24 小時累積雨量達 350 毫米以上，或 3 小時累積雨量達 200 毫米以上之降雨現象。"}},
            {"title": "超大豪雨", 
             "content": {
                "NAME": "超大豪雨",
                "DESC": "24 小時累積雨量達 500 毫米以上之降雨現象。"}}
        ]
    }
}

response = post(url, json=payload).json()
pprint(response)
```

成功將額外資訊輸入至專案 `Weather` 中意圖 `AskWeather` 的 Assistant 時，您應該會得到以下的 response：

```json
{
    "status": true,
    "msg": "Success!"
}
```