### 使用 LokiTool API，迅速設定 ChatGpt Prompt 內容，搭配 Assistant 提昇模型表現。

已知 Assistant 內有下列設定：
```json
[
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
```

更新以下的 ChatGPT Prompt 設定至專案`(Weather)`內的意圖`(AskWeather)`。

- Assistant 設定為`{{NAME}}的定義為{{DESC}}`。
- User 設定為`請依上文擬定5句回覆「{{UTTERANCE}}」的句子`。

```python
from requests import post
from pprint import pprint

#url = "https://api.droidtown.co/Loki/Call/"  #線上版 URL
#url = "https://nlu.droidtown.co/Loki/Call/"  #英文版線上 URL
url = "http://LokiTool_URL/loki/call/" #LokiCall Docker 版請自訂 URL
payload = {
    #"username" : "", # 這裡填入您在 https://api.droidtown.co 使用的帳號 email。     Docker 版不需要此參數！
    #"loki_key" : "", # 這裡填入您在 https://api.droidtown.co 登入後取得的 loki_key。 Docker 版不需要此參數！
    "project": "Weather", #專案名稱
    "intent": "AskWeather", #意圖名稱
    "func": "update_prompt",
    "data": {
        "prompt": { #ChatGPT Prompt
            "assistant": "{{NAME}}的定義為{{DESC}}",
            "user": "請依上文擬定5句回覆「{{UTTERANCE}}」的句子。"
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
