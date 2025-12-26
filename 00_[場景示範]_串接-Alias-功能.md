### Loki API 支援 Alias 功能，讓您可以替換輸入至 LLM 的文字為相同意義的別名，保護使用者資料隱私。

Loki 的 Alias 功能可以透過 API 獨立使用，但因為其運作原理和語言的句法 (syntax) 有關，因此仍然需要建立 Loki 專案以便在內部調用 Articut/Loki 的句法分析功能。獨立使用 Alias 的功能，需要三～四個步驟：

1. 先建立一個 Loki 專案及 basic 意圖
2. 選擇好生成模型
3. 在該專案裡更新 Alias 設定
    該功能的核心是保護機密。當導入了生成模型，可能會有將資料不小心透露給生成模型的狀況發生，Loki 從根本杜絕了這個隱憂，因為在把資料送給生成模型前，Loki 已經將機密詞彙代換掉，待生成模型送回所生成的答案後，Loki 才會把機密詞彙再換回去。
   - `詞彙`：設定好別名後，原生詞彙都會被換成別名。
   - `regex`：設定好別名後，原生 regex 都會被換成別名。
   - `台灣身分證號`：所有符合身分證字號的格式，都會被代換成 `A123456789`
   - `姓名(三字)`：所有三字人名，都會被代換成 `梅友仁`
   - `台灣地址`：所有台灣地址，都會被代換成 `台北市重慶南路一段`
   - `台灣道路`：所有台灣道路，都會被代換成 `台灣大道`
   - `網址`：所有網址，都會被代換成 `www.example.com`
   - `金額`：所有金額，都會被代換成 `100美金`
3. (Optional) 取得套用 Alias 後的文字預覽
4. 套用 Alias 的設定並和 LLM 互動


以下會使用 API 跟 Loki 詳述程式步驟：

### 步驟一：建立專案、意圖

```python3
from requests import post
from pprint import pprint

url = "https://api.droidtown.co/Loki/Call/"  #線上版 URL
#url = "http://LokiTool_URL/loki/call/"          #LokiCall Docker 版請自訂 URL
payload = {
    #"username" : "", # 這裡填入您在 https://api.droidtown.co 使用的帳號 email。     Docker 版不需要此參數！
    #"loki_key" : "", # 這裡填入您在 https://api.droidtown.co 登入後取得的 loki_key。 Docker 版不需要此參數！
    "project": "Weather", #專案名稱 (線上版請先在 Loki 的設定網頁裡建立一個 Project 以便取得它的專案金鑰 (loki_key))
    "intent": "AskWeather", #意圖名稱
    "func": "create_intent",
    "data": {
        "type": "basic" #意圖類別
    }
}
response = post(url, json=payload).json()
```

#### 也可以使用 Loki 介面操作

幫專案取個名字吧。
![建立專案](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Alias_Update/AliasUpdate_03_projectBuild.png)


### 步驟二：設定生成模型
```python3
from requests import post
from pprint import pprint

url = "https://api.droidtown.co/Loki/Call/"  #線上版 URL
#url = "https://nlu.droidtown.co/Loki/Call/"  #英文版線上 URL
payload = {
    "username": "", # 這裡填入您在 https://api.droidtown.co 使用的帳號 email。
    "loki_key": "", # 這裡填入您在 https://api.droidtown.co 登入後取得的 loki_key。
    "func": "set_llm",
    "data": {
        "llm": "OpenAI ChatGPT", # OpenAI ChatGPT / Azure ChatGPT / 留空
        "model": "gpt-3.5-turbo-16k", # ChatGPT Model
        "api_key": "", # ChatGPT Key
        "endpoint": "", # Only for Azure ChatGPT
    }
}

response = post(url, json=payload).json()
pprint(response)
```
#### 也可以使用 LoKi 介面操作
1. 點選`[設定生成模型]`
![設定生成模型](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Alias_Update/AliasUpdate_03_modelSet.png)

2. 選取要使用的 LLM (生成模型)
![設定生成模型細節](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Alias_Update/AliasUpdate_03_detailModelSet.png)

> [!NOTE]
> 
> 這邊有更詳細的版本，[點我](https://github.com/Droidtown/LokiTool_Doc/wiki/09_Func_Set_LLM)。

### 步驟三：在該專案裡更新 Alias 設定

```python3
payload = {
    "project": "Weather",     #延續前述專案名稱
    "intent": "AskWeather",   #延續前述意圖名稱
    "func": "update_alias",   #指定功能為 "update_alias"
    "data": {
        "alias": {            #Prompt 別名
            "text": {           #詞彙替換：將「中央氣象局、氣象局」都換為「預言家」
                "預言家": ["中央氣象局", "氣象局"]
            },
            "regex": {        #Regex 替換：將任何九碼數字，都換為 "0912345678"
                "0912345678": ["09[0-9]{8}|\+886[0-9]{9}"]
            },
            "ner": {          #NER 替換：True/False 啟動/關閉
                "id": True,        #"id": 將「中華民國身份證 (一個英文+九個數字)代換」
                "person": True,    #"person": 將「中文三字人名及部份四字及二字人名代換」
                "address": False,  #"address": 將「台灣地址字串代換」
                "route": False,    #"route": 將「台灣街道名稱代換」
                "url": False       #"url":將「URL 代換」
            }
        }
    }
}
response = post(url, json=payload).json()

```

#### 也可以使用 LoKi 介面操作
1. 進到專案中，點選`[Prompt別名設定]`
![設定alias](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Alias_Update/AliasUpdate_04_promptSet.png)

2. 選取想要遮蔽的隱私資訊（也可以自訂 Regular expression）
![設定alias細節](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Alias_Update/AliasUpdate_04_detailPromptSet.png)


### 步驟四(Optional)：取得套用 Alias 後的文字預覽

```python3
payload = {
    "project": "Weather",     #延續前述專案名稱
    "intent": "AskWeather",   #延續前述意圖名稱
    "func": "preview_alias",  #指定功能為 "preview_alias"
    "data": {                 
        "messages": [         #ChatGPT prompt：輸入要被 Alias 代換處理的內容文字
            {"role": "assistant", "content": "中央氣象局丁小雨：「今天下午梅雨季鋒面報到，氣象局發出超大豪雨特報。」"},
            {"role": "user", "content": "你是一個傲嬌的天氣助理，依上文，請問氣象局助理今天下午會不會下雨？"}
        ]
    }
}
response = post(url, json=payload).json()
#預覽 Alias 代換的結果
pprint(response)
```

### 步驟五、套用 Alias 的設定並和 LLM 互動
```python3
payload = {
    "project": "Weather",	#延續前述專案名稱
    "intent": "AskWeather",	#延續前述意圖名稱
    "func": "run_alias",        #指定功能為 "run_alias"
    "data": {
        "messages": [	        #ChatGPT prompt：輸入要被 Alias 代換處理的內容文字
            {"role": "assistant", "content": "中央氣象局丁小雨：「今天下午梅雨季鋒面報到，氣象局發出超大豪雨特報。」"},
            {"role": "user", "content": "你是一個傲嬌的天氣助理，依上文，請問氣象局助理今天下午會不會下雨？"}
        ]
    }
}
#不再預覽，直接進行 Alias 代換處理後，送出到 LLM 取得回覆結果。
response = post(url, json=payload).json()
pprint(response)

```

藉由串接 4 組 Loki API，即可直接調用 Loki Alias 的代換功能。