### Loki 支援使用 ChatGPT API，利用 Prompt 結合 Alias 替換別名後，將問題送入 ChatGpt 得到回覆。

1. 進入想要套用生成模型的專案，點選上方左側的`設定生成模型`
    ![設定生成模型](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Prompt_Update/PromptUpdate_01.png?raw=true)

2. 填入您向 Open AI 申請的 API KEY，然後按下`儲存設定`

    ![API_KEY](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Prompt_Update/PromptUpdate_02.png?raw=true)

3. 進入一個意圖，在最下方即可看到 ChatGPT Prompt 的相關設定：
    - `System`：填入 Assistant 的角色定位
    - `Assistant`：填入要補充給 Assitant 的資訊(額外說明和要求)
    - `User`：填入要問 Assitant 的問題
    
    ![ChatGPT Prompt](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Prompt_Update/PromptUpdate_03.png?raw=true)

依照格式填寫完之後，就可以在 Loki 裡面使用 ChatGpt API，快速生成相似文本內容及自動生成回覆。

### 使用 LokiTool API，迅速設定 ChatGpt Prompt 內容，使用生成模型。

更新以下的 ChatGPT Prompt 設定至專案`(Weather)`內的意圖`(AskWeather)`。

- Assistast 設定為 `{{NAME}}的定義為{{DATA}}`。
- User 設定為`請依上文擬定5句回覆「{{UTTERANCE}}」的句子`。

```python
from requests import post
from pprint import pprint

#url = "https://api.droidtown.co/Loki/Call/"  #線上版 URL
url = "http://LokiTool_URL/loki/call/" #LokiCall Docker 版請自訂 URL
payload = {
    #"username" : "", # 這裡填入您在 https://api.droidtown.co 使用的帳號 email。     Docker 版不需要此參數！
    #"loki_key" : "", # 這裡填入您在 https://api.droidtown.co 登入後取得的 loki_key。 Docker 版不需要此參數！
    "project": "Weather", #專案名稱
    "intent": "AskWeather", #意圖名稱
    "func": "update_prompt",
    "data": {
        "prompt": { #ChatGPT Prompt
            "assistant": "{{NAME}}的定義為{{DATA}}",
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
