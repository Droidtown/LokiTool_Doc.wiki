### 在您建立的意圖中輸入符合內容的文句，讓 Loki 幫您自動偵測相似語料。

假設今天您想處理有關 `天氣` 方面的語句，而語料庫中存在下列三個句子：
> 今天天氣如何？

> 你吃飽了嗎？

> 下午會不會下雨？ 

第一句和第三句的內容都是在 `詢問天氣`，因此我們可以將它們都歸類在天氣 `(Weather)` 專案中的同一個意圖 `(AskWeather)` 之下。

### 使用 LokiTool API，您可以新增大量的文句至特定意圖中。

以下詳述在專案 `(Weather)` 的意圖 `(AskWeather)` 中，新增句型的程式步驟：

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
    "func": "insert_utterance",
    "data": {
        "utterance": [ #新增的句子
            "今天天氣如何？",
            "下午會不會下雨？"
        ]
    }
}

response = post(url, json=payload).json()
pprint(response)
```

成功輸入文句時，您應該會得到以下的 response：

```json
{
    "status": true,
    "msg": "Success!",
    "result_list": [
    	{"status": true, "msg": "Success!"}, // 每句會有一個 result
    	{"status": true, "msg": "Success!"}
    ]
}
```

藉由串接上述的 Loki API，即可在 Loki 的專案 `(Weather)` 中的意圖 `(AskWeather)` 內新增 `今天天氣如何？` 與 `下午會不會下雨？` 的句型。

**建議將相同意義的文句放在同一個意圖下，以便分類語料、管理意圖。**


### 善用 `勾選詞性` 的功能，讓您建立模型時事半功倍：

若是有人想向您詢問今日天氣，他/她可能會用下列的問法：
- 今天天氣如何？
- 今天氣象如何？
- 今天氣候如何？

由於這三個問句的句法結構相同，所以您其實不需要將這三句語料都建入意圖 `(AskWeather)` 中，而是可以採用下列的方式：

1. [Articut](https://api.droidtown.co/) 判斷句型

    上述三個問句在我們的 [Articut 斷詞系統](https://api.droidtown.co/) 中皆可以大致被分成三個部份：
    - 時間 `(TIME_day)`：今天
    - 名詞 `(ENTITY_noun)`：天氣
    - 子句 `(CLAUSE_WhatQ)`：如何

    ![Articut 斷詞結果](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Utterance_Insert/UtteranceInsert_01.png?raw=true)
    
2. 比對句型

    在這些句型中，`天氣` 可以被替換成 `氣象` 或 `氣候` 這兩個近義詞。比對上面的斷詞結果，這邊的詞性為名詞 `(ENTITY_noun)`，因此在這個句型中，詞性為 `ENTITY_noun` 的位置是可以被取代的。
    
    在 Loki 的界面上，我們會將可取代的詞性位置以勾選 ✅ 表示：
    ![勾選可取代詞性](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Utterance_Insert/UtteranceInsert_02.png?raw=true)

    您可以在我們的 [說明文件](https://api.droidtown.co/document/#Pos) 中找到更詳細的詞性標記 `(POS)` 相關說明。

3. 將句型建立至意圖中
    以下詳述在專案 `(Weather)` 的意圖 `(AskWeather)` 中，新增句型並將詞性為名詞 `(ENTITY_noun)` 的位置勾選的程式步驟：

    ```python
    from requests import post
    from pprint import pprint

    #url = "https://api.droidtown.co/Loki/Call/"  #線上版 URL
    url = "http://LokiTool_URL/loki/call/" #LokiCall Docker 版請自訂 URL
    payload = {
        #"username " : " ", # 這裡填入您在 https://api.droidtown.co 使用的帳號 email。     Docker 版不需要此參數！
        #"loki_key " : " ", # 這裡填入您在 https://api.droidtown.co 登入後取得的 loki_key。 Docker 版不需要此參數！
        "project": "Weather", #專案名稱
        "intent": "AskWeather", #意圖名稱
        "func": "insert_utterance",
        "data": {
            "utterance": [ #新增的句子
                "今天天氣如何？"
            ],
            "checked_list": [ #勾選的詞性
                "ENTITY_noun", #包含所有名詞
                #"UserDefined ", 
                #"ENTITY_num ",
                #"DegreeP ",
                #"MODIFIER_color ",
                #"LOCATION ",
                #"KNOWLEDGE_addTW ",
                #"KNOWLEDGE_routeTW ",
                #"KNOWLEDGE_lawTW ",
                #"KNOWLEDGE_url ",
                #"KNOWLEDGE_place ",
                #"KNOWLEDGE_wikiData ",
                #"KNOWLEDGE_currency "
            ]
        }
    }

    response = post(url, json=payload).json()
    pprint(response)
    ```

    成功輸入文句時，您應該會得到以下的 response：

    ```json
    {
        "status": true,
        "msg": "Success!",
        "result_list": [
            {"status": true, "msg": "Success!"} // 每句會有一個 result
        ]
    }
    ```

藉由串接上述的 Loki API，即可在 Loki 的專案 `(Weather)` 中的意圖 `(AskWeather)` 內新增 `今天天氣如何？` 的句型，並將詞性為 `ENTITY_noun` 的位置全部勾選。