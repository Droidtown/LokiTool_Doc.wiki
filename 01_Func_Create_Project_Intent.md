### 執行 NLP 任務時，在不同的知識背景或是應用情境下，即使是相同的語料，也有可能代表截然不同的意義。

我們以下列的句子作為範例：
> 衣服能穿多少就穿多少。

假設今天小明在兩個不同的日子都講了這句話，它們分別是：
- 艷陽高照的暑假
- 寒風刺骨的寒假

在暑假的時候，這句話的意思應該是：`衣服盡量穿少一點` <br>
而寒假的情況中，則是：`把能穿的衣服都穿起來`

由此可見，我們需要根據不同的天氣，分別建立兩個不同的專案 `(Summer, Winter)` 來處理小明的案例。

### 在使用 Loki 時，我們建議您根據適用情境，分別建立對應的專案。透過使用 LokiTool API，您可以直接在 Loki 中新增 \[意圖/句型分析\] 專案。

以下僅詳述在 Loki 中建立一個專案 `(Weather)` 的「程式」步驟：
<br>(網頁版說明請查看 [Loki 快速上手指南](https://api.droidtown.co/document/#Loki_2))


## 線上 API

```python
from requests import post
from pprint import pprint

url = "https://api.droidtown.co/Loki/Call/"  #線上版 URL
#url = "https://nlu.droidtown.co/Loki/Call/"  #英文版線上 URL
payload = {
    #"username " : " ", # 這裡填入您在 https://api.droidtown.co 使用的帳號 email。     Docker 版不需要此參數！
    "func": "create_project",
    "data": {
        "name": "Weather", # 這裡填入您想要在 Loki 上建立的專案名稱
        #"type ": " intent " # 可省略
    }
}

response = post(url, json=payload).json()
pprint(response)
```

成功建立專案時，您應該會得到以下的 response：

```python
    {
        "status": true,
        "msg": "Success!",
        #"loki_key " : " " # 每個專案會有一個其專屬的專案金鑰(loki_key)。     Docker 版不會回傳此參數！
    }
```


## Docker

```python
from requests import post
from pprint import pprint

url = "http://LokiTool_URL/loki/call/" #LokiCall Docker 版請自訂 URL
payload = {
    "func": "create_project",
    "project": "Weather", # 這裡填入您想要在 Loki 上建立的專案名稱(僅接受英文 [a-z, A-Z]、數字 [0-9] 和底線 [_])
    "data": {
        "language": "zh-tw", # 可省略 ["zh-tw", "taigi"]
        #"type ": " intent " # 可省略
        #"version ": " latest " # 可省略
    }
}

response = post(url, json=payload).json()
pprint(response)
```

成功建立專案時，您應該會得到以下的 response：

```json
{
  "status": true,
  "msg": "Success!"
}
```

藉由串接上述的 Loki API，即可在 Loki 中建立一個名為 `Weather` 的專案。