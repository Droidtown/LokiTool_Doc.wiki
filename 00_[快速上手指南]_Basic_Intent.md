### 登入 Loki ###

在 [https://api.droidtown.co/loki/](https://api.droidtown.co/loki/) 登入開始使用 `Loki`。

### 建立專案 ###

輸入專案名稱 (僅接受英文 \[a-z, A-Z\]、數字 \[0-9\] 和底線 \[_\])，點擊 `[建立專案]`。

![專案名稱](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Manual/Loki_img01.png)


### 建立基本意圖 ###

1. 進入 `[專案]` 後點擊 `[建立基本意圖]`。

   ![建立意圖](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Manual/Loki_img02.png)

2. 輸入意圖名稱 (僅接受英文 \[a-z, A-Z\]、數字 \[0-9\] 和底線 \[_\])，點擊 `[建立意圖]`。

   ![意圖名稱](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Manual/Loki_img03.png)

3. 若有 `自定義詞彙`，可以自行新增；若無，則進入下一步。自定義詞彙中的 key 和 value 都會被拿來做為「自定詞彙」使用。比如說，當您要新增虛擬貨幣名稱做為「自定詞彙」時，我們建議可以採用這種方式使用：

```
key: "_crypto_coin"
value: ["狗狗幣", "Q幣", "以太幣"]
```

這樣的好處是因為 key 也會被拿來當做自訂詞彙，所以我們就特別用一個「不太可能會出現」的詞彙來做 key (也就是 `_crypto_coin`) 這麼一來，就能同時保有字典型式儲存的靈活性，也能知道「"狗狗幣", "Q 幣", "以太幣"」指的是同一個東西。稍後如果 intent 的程式碼中需要和資料庫做查詢連結時，比較容易正規化。

**`SELECT _crypto_coin FROM ...`**
	![自定義詞彙](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Manual/Loki_img04.png)

4. 輸入意圖文句後點擊 `[單句分析]`，建議一次一句，若有標點符號，系統會自動忽略。可大量輸入完再點擊 `[全句分析]`。

  ![文本分析](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Manual/Loki_img05.png)

5. 勾選意圖所需 `[參數]` (通常是會變動的值或詞彙，電腦需要計算的實體)。

  Loki 提供兩種方法勾選意圖參數：  

  **Graph 勾選 `[參數]`**  

  ![Graph 意圖參數](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Manual/Loki_img06-1.gif)

  **直接勾選 `[參數]`**  

  ![意圖參數](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Manual/Loki_img06.png)

  **PS. 若需要大量勾選相同參數名稱，請點選頁面右側 `<` 開啟 `參數勾選工具`**  

  ![意圖參數工具-2](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Manual/Loki_img06-2.gif)

6. 輸入版本號，點擊 `[佈署模型]`。

  ![佈署模型](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Manual/Loki_img07.png)

7. 輸入文句點擊 `[意圖分析]`，測試意圖文句，確認是否有偵測到第 4 步所勾選的 `意圖` 與 `參數`。

  ![測試意圖](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Manual/Loki_img08.png)

8. 重複 4 至 6 步驟，直到全部訓練的文句皆可偵測其 `意圖`。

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
[Exchange] 我想換美金100元 ===> [我]想要[美金][100元]
{}
'test02:'
[Exchange] 我想換日幣1000元 ===> [我]想要[美金][100元]
{}
'test03:'
{}
```

test01 跟 test02 都有對到我們建的 intent 中的句子；但 test03 則跟我們建的 intent 沒有關係，自然也不會對上符合的句子。

13. 那麼我們要取出句子的什麼資訊以做利用呢？

在這個專案中，處理的句子大致包含三個資訊：`金額`、`幣種`、`人`，我就分別用`amount`、`target`、`who`去代表。

14. 現在既然找到句子了，也明白句子中有什麼資訊是我們要取得的，就該思考如何讓程式獲得句子中的資訊了。

首先請稍微改寫第11點的範例程式，在`project.py`加入 refDICT，並將其送入`FinModel.askLoki`，如下。
```python
from pprint import pprint

from FinanceModel import main as FinModel

if __name__ == "__main__":
    refDICT: dict = {
        "who": [],
        "target": [],
        "amount": []
    }
    pprint("test01:")
    resultDICT: dict = FinModel.askLoki("我想換美金100元", refDICT= refDICT)
    pprint(resultDICT)

    pprint("test02:")
    resultDICT: dict = FinModel.askLoki("我想換日幣1000元", refDICT= refDICT)
    pprint(resultDICT)

    pprint("test03:")
    resultDICT: dict = FinModel.askLoki("我想吃敘敘苑", refDICT= refDICT)
    pprint(resultDICT)
```

接著，請進到 `FinanceModel(專案名稱)` / `intent` / `Loki_Exchange(意圖名稱).py`，這邊就是處理句子邏輯的地方，尤其在`getResult`中你可以看到很多這種結構：
```python
if utterance == "[我]想要[美金][100元]":
        if CHATBOT:
            replySTR = getReply(utterance, args)
            if replySTR:
                resultDICT["response"] = replySTR
                resultDICT["source"] = "reply"
        else:
            # write your code here
            # resultDICT[key].append(value)
            pass
```
有寫著`# write your code here`的地方就是要寫邏輯的地方了。

你可能已經迫不及待了(並沒有)，不過先不要急著開始寫程式，先讓我介紹完`args`這個 list。

在`if utterance == "[100元][美金][可以]兌換[台幣]多少":`這個結構中，可以觀察出有些詞是被`[]`括起來的，這些被括起來的玩意兒被按照順序存在 args 中。也就是說`args[0]`指的是`100元`；`args[1]`指的是`美金`；`args[3]`指的是台幣。

結合完所有東西，填滿留空的 code block 後，會是這樣子的：
```python
if utterance == "[我]想要[美金][100元]":
        if CHATBOT:
            replySTR = getReply(utterance, args)
            if replySTR:
                resultDICT["response"] = replySTR
                resultDICT["source"] = "reply"
        else:
            # write your code here
            # resultDICT[key].append(value)
            resultDICT["who"].append(args[0])
            resultDICT["target"].append(args[1])
            resultDICT["amount"].append(args[2])

            pass
```

15. 執行`project.py`後，可以看到......
```
'test01:'
[Exchange] 我想換美金100元 ===> [我]想要[美金][100元]
{'amount': ['100元'], 'target': ['美金'], 'who': ['我']}
'test02:'
[Exchange] 我想換日幣1000元 ===> [我]想要[美金][100元]
{'amount': ['1000元'], 'target': ['日幣'], 'who': ['我']}
'test03:'
{'amount': [], 'target': [], 'who': []}
```
test01 和 test02 都有好好地抓到我們要的資訊，而 test03 則是老樣子，並不屬於應該處理的句子範圍，所以完全是空的。

16.  至此，您已對建立 `基本意圖` 的使用有一定程度的掌握了，祝您順利。