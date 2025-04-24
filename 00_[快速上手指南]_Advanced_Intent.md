1. 進入 `[專案]` 後點擊 `[建立進階意圖]`。

  ![建立意圖](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Manual/Loki_img_advanced01.png)

2. 輸入意圖名稱 (僅接受英文 \[a-z, A-Z\]、數字 \[0-9\] 和底線 \[_\])，點擊 `[建立意圖]`。

  ![意圖名稱](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Manual/Loki_img_advanced02.png)

3. 若有 `自定義詞彙`，可以自行新增；若無，則進入下一步。自定義詞彙中的 key 和 value 都會被拿來做為「自定詞彙」使用。比如說，當您要新增虛擬貨幣名稱做為「自定詞彙」時，我們建議可以採用這種方式使用：

```
key: "_crypto_coin"
value: ["狗狗幣", "Q幣", "以太幣"]
```

  ![自定義詞彙](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Manual/Loki_img04.png)

這樣的好處是因為 key 也會被拿來當做自訂詞彙，所以我們就特別用一個「不太可能會出現」的詞彙來做 key (也就是 `_coinType_`) 這麼一來，就能同時保有字典型式儲存的靈活性，也能知道「"狗狗幣", "Q 幣", "以太幣"」指的是同一個東西。稍後如果 intent 的程式碼中需要和資料庫做查詢連結時，比較容易正規化。

4. 輸入意圖文句後點擊 `[分析]` ，系統會賦予預設的正規表達式 (Regex)，根據需求自行調整，最後點擊 `[檢驗]` 驗證正規表達式 (Regex) 是否適用於意圖文句。

  範例如下：

   - 使用者輸入的「一百美元可以兌換台幣多少」的句子，點選 `[分析]` 鈕後出現了相對應的正規表達式(Regex)
    ![原始範例](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Manual/Loki_img09.png)
   - 接下來，使用者希望可以抓出在這個句子結構中的「一百美元」、「台幣」，以便在後續寫程式的時候加以利用。
     - 抓「一百美元」：將 `一百美元` 的部分替換成 `任意字詞`，在 Regex 中以 `[^<]+` 表示，並加上 `()` 成為 `([^<]+)` 待後續講解。
      ![抓錢](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Manual/Loki_img_advanced04_100$.gif)
     - 抓「台幣」：將 `台幣` 的部分替換成 `任意字詞`，在 Regex 中以 `[^<]+` 表示，並加上 `()` 成為 `([^<]+)` 待後續講解。
      ![抓幣種](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Manual/Loki_img_advanced04_coin.gif)
   - 然後，使用者希望可以擴建這個句子結構，因為在使用這個句子結構時，動詞不一定會使用 `兌換`，可能還會出現 `換`、`兌現`、`折兌`、`換錢`、`收兌`、`換領`、`兌領` 這些動詞。
      實作上：將 `兌換` 的部分用 `()` 框起，並將可能的動詞們填入 `()` 中，中間使用 `|` 隔開。
        ![換動詞](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Manual/Loki_img_advanced04_verb.gif)
   - 最後，點擊 `[檢驗]` 驗證正規表達式是否匹配原句，若右上方出現 `比對成功`，那就沒問題囉！
        ![換動詞](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Manual/Loki_img_advanced04_finished.png)
       **關於 Regex，若想進一步學習或者發現自己有不足之處，可以跟著 [Regex 教學資源](https://github.com/Droidtown/LokiTool_Doc/wiki/00_%5B%E5%AD%B8%E7%BF%92%E8%B3%87%E6%BA%90%5D_Regex) 學習。**

5. 輸入版本號，點擊 `[佈署模型]`。

  ![佈署模型](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Manual/Loki_img10.png)
6. 輸入文句點擊 `[意圖分析]`，測試意圖文句，確認是否有偵測到 `意圖`。

  ![測試意圖](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Manual/Loki_img_advanced06.png)

7. 重複 4 至 5 步驟，直到全部訓練的文句皆可偵測其 `意圖`。
9. 回到 Loki 首頁，點擊 `[下載範本]` 後選擇程式語言 (如：Python) 開始下載。

   ![下載範本](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Manual/Loki_img17.png)

   解壓縮 .zip 檔案。
   這邊使用範例專案`FinBot 金融應用機器人`為例，檔案目錄結構如下：
```
.
└── 專案名稱
    ├── ChatbotMakerUI.py
    ├── __init__.py
    ├── account.info
    ├── intent
    │   ├── Loki_exchange.py
    │   ├── USER_DEFINED.json
    │   └── __init__.py
    ├── lib
    │   ├── Account.py
    │   ├── ChatbotMaker.py
    │   ├── LLM.py
    │   ├── Project.py
    │   ├── Updater.py
    │   └── __init__.py
    ├── main.py
    └── requirements.txt
```

10. 現在可以開始撰寫程式了，請在這包資料夾外開一個新的`python檔案`，我這邊取名為`project.py`
```md
.
├── FinanceModel
│   ├── ChatbotMakerUI.py
│   ├── __init__.py
│   ├── __pycache__
│   │   ├── __init__.cpython-39.pyc
│   │   └── main.cpython-39.pyc
│   ├── account.info
│   ├── intent
│   │   ├── Loki_Exchange.py
│   │   ├── USER_DEFINED.json
│   │   ├── __init__.py
│   │   └── __pycache__
│   │       └── Loki_Exchange.cpython-39.pyc
│   ├── lib
│   │   ├── Account.py
│   │   ├── ChatbotMaker.py
│   │   ├── LLM.py
│   │   ├── Project.py
│   │   ├── Updater.py
│   │   ├── __init__.py
│   │   └── __pycache__
│   │       ├── Account.cpython-39.pyc
│   │       ├── ChatbotMaker.cpython-39.pyc
│   │       ├── LLM.cpython-39.pyc
│   │       └── Project.cpython-39.pyc
│   ├── main.py
│   └── requirements.txt
├── **project.py**
```

11. 在`project.py`中直接`from FinanceModel import main`，這將把 Loki 專案納入。

接著可以直接使用`FinModel.askLoki`將句子送入 Loki，寫法如下（一共有三個句子當範例）。

```python
from FinanceModel import main as FinModel

if __name__ == "__main__":
    print("test01:")
    resultDICT: dict = FinModel.askLoki("我想換美金100元")
    print(resultDICT)

    print("test02:")
    resultDICT: dict = FinModel.askLoki("我想換日幣1000元")
    print(resultDICT)

    print("test03:")
    resultDICT: dict = FinModel.askLoki("我想吃敘敘苑")
    print(resultDICT)
```

12. 不過，現在還只是能夠找到這些句子是對到我們建的 Loki 模型中的哪句。也就是說，你現在執行`project.py`的話，能看到的結果會是這樣...

```
'test01:'
[Exchange] 我想換美金100元 ===> 我想要美金100元
{}
'test02:'
[Exchange] 我想換日幣1000元 ===> 我想要美金100元
{}
'test03:'
{}
```

test01 跟 test02 都有對到我們建的 intent 中的句子；但 test03 則跟我們建的 intent 沒有關係，自然也不會對上符合的句子。


13.  在 `intent/Loki_Intent.py` 檔案，開始編譯意圖語意的計算方法。

    ![start](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Manual/Loki_img_advanced14.png)

> [!NOTE]
>
> 釐清：進階意圖的使用，和基本意圖不太一樣。

14. 您可以參考基本意圖的第 15 點，或者參看下方的程式碼。
  ```python
  if utterance == "[100元][美金][可以]兌換[台幣]多少":
        if CHATBOT_MODE:
            resultDICT["response"] = getResponse(utterance, args)
        else:
            # write your code here
            # resultDICT [key].append(value)
            resultDICT["amount"].append(args[0])
            resultDICT["source"].append(args[1])
            resultDICT["target"].append(args[2])
  ```
透過觀察，發現基本意圖中的 utterance ，有些部分是用 `[]` 括起來的，這些被 `[]` 括起來的元素會按照順序存到 `args[]` 之中，可做進一步的利用。而進階意圖中沒有括號，那我們要如何取出我們要使用的元素呢？
  ![start](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Manual/Loki_img_advanced14-1.png)


  15.  至此，您對進階意圖的使用已有基礎概念，下方程式碼為範例程式和結果。

  `[Loki_意圖名稱.py]`：
  ```python
  def getResult(inputSTR, utterance, args, resultDICT, refDICT, pattern=""):
    debugInfo(inputSTR, utterance)
    if utterance == "一百美元可以兌換台幣多少":
        if CHATBOT_MODE:
            resultDICT["response"] = getResponse(utterance, args)
            resultDICT["source"] = "reply"
        else:
            # write your code here
            # resultDICT [key].append(value)
            if "amount" not in resultDICT:
                resultDICT["amount"] = []
            if "source" not in resultDICT:
                resultDICT["source"] = []
            if "target" not in resultDICT:
                resultDICT["target"] = []

            am, cur = extract_currency_info(args[0])
            resultDICT["amount"].append(am)
            resultDICT["source"].append(cur)
            resultDICT["target"].append(args[7])
            pass

    return resultDICT
  ```
> [!NOTE]
>
> 釐清：請不要改動程式碼中比對用的 utterance！
> 像是在這例子中`utterance == "一百美元可以兌換台幣多少"`，只改動句子的內容並不能改變比對的句子！
> 因為 Loki 內的資料存在伺服器中，下載程式碼後，是就當前內容生成對應的程式碼，程式碼的內容連結了伺服器所存專案內部的資訊。說白了，這邊的句子是讓伺服器有資訊比對我們在第4.點所寫的 regular expression 的 key。而改動這邊的句子並不能改變伺服器所存專案的內容，如果要改變伺服器所存專案內容，需要到 Loki 直接更新對應專案，再參考 [更新Loki範本意圖](https://github.com/Droidtown/LokiTool_Doc/wiki/00_%5B%E5%A0%B4%E6%99%AF%E7%A4%BA%E7%AF%84%5D_%E6%9B%B4%E6%96%B0Loki%E7%AF%84%E6%9C%AC%E6%84%8F%E5%9C%96)


`[專案名稱.py]`：
```python
if __name__ == "__main__":
    # 測試其它句子
    filterLIST = []
    splitLIST = ["！", "，", "。", "？", "!", ",", "\n", "；", "\u3000", ";"]
    # 設定參考資料
    refDICT = { # value 必須為 list
        #"key ": []
        "amount" : [],
        "source" : [],
        "target" : []
    }
    resultDICT = FinModel.askLoki("50泰銖可以兌換美金多少", filterLIST=filterLIST, refDICT=refDICT)

    pprint(resultDICT)
```

`[輸出結果]`：

  ![result](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Manual/Loki_img_advanced15.png)
