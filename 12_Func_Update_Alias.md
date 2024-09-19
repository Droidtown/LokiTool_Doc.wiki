### Loki 可以使用「別名」代替真實資料， 在不曲解文意的前提下將訊息送入生成模型處理。

現今資訊發達，資訊安全的意識也隨之興起，如何保護私人資訊已經成了一大難題。<br>
在某些情境下，需要輸入至大型語言模型中的一段語料內無可避免的會包含一些個人資訊，像是 `姓名`、`居住縣市`、`服務單位` 等等，這些都是需要避免送給生成模型的資料。<br>
像是下面的這段語料：
> 中央氣象局丁小雨：「今天下午梅雨季鋒面報到，氣象局發出超大豪雨特報。」

其中，`中央氣象局` 和 `丁小雨` 都有關個人資訊，因此我們需要在 Loki 裡面設定別名來取代掉這一部份的內容。

1. 在專案裡進入任何一個有使用 Assistant 功能的 [**意圖**] 中，在 `3. 文本內容（一句一列）` 的右邊找到 `Prompt 別名設定` 的按鈕
    ![Prompt 別名設定](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Alias_Update/AliasUpdate_01.png?raw=true)

2. 將欲取代的字詞和對應的別名填入表格中，按下 `儲存` 即可
    ![填入取代詞和對應的別名](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Alias_Update/AliasUpdate_02.png?raw=true)


    目前可使用的別名取代方式包含
    - 自訂詞彙
    - 正規表達式 `(Regex)`
    - 台灣身份證字號
    - 姓名
    - 台灣地址
    - 台灣道路
    - 網址
    - 金額

設定完之後，輸入至生成模型的語料就會變成：
> 預言家梅友仁：「今天下午梅雨季鋒面報到，預言家發出超大豪雨特報。」


### 使用 LokiTool API，快速設定取代字詞和使用別名，保障資料安全隱私。

更新以下的 Prompt 別名設定至專案 `(Weather)` 內的意圖 `(AskWeather)`。

- 將詞彙 `中央氣象局、氣象局 ` 替換為 `預言家`。
- 將符合 Regex `09[0-9]{8}|\+886[0-9]{9}` 替換為 `0912345678`。
- 替換 `中華民國身分證號碼` 及 `姓名 (三字)`。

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
    "func": "update_alias",
    "data": {
        "alias": { #Prompt 別名
            "text": { #詞彙替換
                "預言家": ["中央氣象局", "氣象局"]
            },
            "regex": { #Regex 替換
                "0912345678": ["09[0-9]{8}|\+886[0-9]{9}"]
            },
            "ner": { #NER 替換
                "id": True,
                "person": True,
                "address": False,
                "route": False,
                "url": False
            }
        }
    }
}

response = post(url, json=payload).json()
pprint(response)
```

若是成功設定替換別名，您應該會得到以下的 response：

```json
{
    "status": true,
    "msg": "Success!"
}
```