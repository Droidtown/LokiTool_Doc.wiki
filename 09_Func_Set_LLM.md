### 使用 LokiTool API，設定在專案內要套用的 LLM 相關內容。

若您想在 Loki 專案內設定生成模型，自動套用 LLM 生成回覆，可以使用 Loki 的 `set_llm` 功能來完成。

> [!IMPORTANT]
>
> 使用此功能即代表您已詳閱並同意我們的 **免責聲明**：
>
> 1. 啟用生成式 AI 模型設定 (下稱「生成模型」)，即表示使用者已同意本免責聲明。
> 2. 設定生成模型串接功能後，卓騰語言科技非串接後所生成之內容服務提供者，卓騰語言科技不對所串接之 ChatGPT 或其他生成模型之內容及使用者使用本產品串接其他軟體後因所串接軟體內容修改所生之結果負責。

## 目錄

[1. 在 Loki 網頁界面設定生成模型](#在-loki-網頁界面設定生成模型)

[1.1 線上版](#線上版)

[1.2 Docker 版](#docker版)

[2. 在 Loki tool api 設定生成模型](#在-loki-tool-api-設定生成模型)

[2.1 線上版 API](#線上版-api)

[2.2 Docker 版 API](#docker版-api)

---

### 在 Loki 網頁界面設定生成模型

#### 線上版

1. 在您登入 [Loki](https://api.droidtown.co/loki/) 之後，選擇您要的 Loki 專案進入。

2. 進入專案後，在最上面的功能按鈕列即可找到 `設定生成模型` 的按鈕：

   ![設定生成模型](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Set_LLM/SetLLM_01.png?raw=true)

3. 點選進入後，選擇您要使用的生成模型並填寫對應的欄位，詳閱並勾選我們的 `免責聲明`。完畢後按下 `儲存設定`，即可設定好生成模型：
   - 生成模型：
     - 免費模型
     - OpenAI ChatGPT
     - Azure ChatGPT
     - Google Gemini
     - Antropic Claude
   - 選擇不同模型後，將會需要填入各模型需要的各項資料，如：API Key，請先到各模型官方平台上申請。
   - :white_check_mark: 勾選「我同意免責聲明」
   - :white_check_mark: 打開「Chatbot 模式」
   - 點選「儲存設定」

   ![填寫生成模型內容](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Set_LLM/SetLLM_02.png?raw=true)

#### Docker 版

1. 設定生成模型 prompt 內容
   在我們的 NeuroKumoko 與 GreedySlime 模型專案中，使用生成模型統整各分類的內容是尤為重要的。
   在未設定任何 prompt 時，您會使用我們預設的 prompt 讓生成模型產生回覆：

   ![預設 prompt 回覆](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Set_LLM/SetLLM_03.png?raw=true)

   或者，您也可以額外替生成模型設置 prompt 內容，以便統整各分類的輸出：

   ![設定生成模型 prompt](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Set_LLM/SetLLM_04.png?raw=true)

2. 設置完成後，生成模型的回覆如下：

   ![自訂 prompt 回覆](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Set_LLM/SetLLM_05.png?raw=true)

   您可以在 NeuroKumoko 與 GreedySlime 內自訂 prompt，提高回覆的彈性。

---

### 在 Loki Tool API 設定生成模型

以下詳述在專案 `(Weather)` 內設定生成模型的程式範例。

> [!NOTE]
>
> 若是要將 LLM 設定為 `不使用`，則將 `data` 欄位中的 `llm` 設為 `空字串("")` 即可。

#### 線上版 API

```python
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

成功設定一個專案內的生成模型時，您應該會得到以下的 response：

```json
{
  "status": true,
  "msg": "Success!"
}
```

#### Docker 版 API

對於 `NeuroKumoko(文本分類)` 和 `GreedySlime(文本分群)` 等模型，Docker 版提供自定義 prompt 功能。

詳細說明請參考章節： [設定生成模型 prompt 內容](#設定生成模型-prompt-內容)。

```python
from requests import post
from pprint import pprint

url = "http://LokiTool_URL/loki/call/" #LokiCall Docker 版請自訂 URL

payload = {
    "project": "",
    "func": "set_llm",
    "data": {
        "llm": "OpenAI ChatGPT", # For llm.json
        "prompt": "" # customize prompt only for NeuroKumoko and GreedySlime
    }
}

response = post(url, json=payload).json()
pprint(response)
```

成功設定一個專案內的生成模型時，您應該會得到以下的 response：

```json
{
  "status": true,
  "msg": "Success!"
}
```
