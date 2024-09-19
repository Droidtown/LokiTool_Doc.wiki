1. 進入 `[專案]` 後點擊 `[建立進階意圖]`。

  ![建立意圖](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Manual/Loki_img_advanced01.png)

2. 輸入意圖名稱 (僅接受英文 \[a-z, A-Z\]、數字 \[0-9\] 和底線 \[_\])，點擊 `[建立意圖]`。

  ![意圖名稱](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Manual/Loki_img_advanced02.png)

3. 若有 `自定義詞彙`，可以自行新增；若無，則進入下一步。

  ![自定義詞彙](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Manual/Loki_img04.png)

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
8. 回到 Loki 首頁，點擊 `[下載範本]` 後選擇程式語言 (如：Python) 開始下載。

![下載範本](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Manual/Loki_img17.png)

解壓縮 .zip 檔案。檔案目錄結構如下：
```
.
├── `專案名稱`.py
├── __init__.py
├── account.info
└── intent
    ├── Loki_`Exchange`.py
    ├── USER_DEFINED.json
    ├── Updater.py
    └── __init__.py

1 directory, 7 files
```
9. 確認 `account.info` 檔案，是否正確填上 `USERNAME (使用者帳號)` 和 `LOKI_KEY (專案金鑰)`。

    ![Loki_參數](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Manual/Loki_parameters.png)

10. 進到 `專案名稱.py`，可以看到許多已編寫好的程式，您只需要關注：。  

  - `execLoki`，因為 `execLoki` 已經把東西都包好了，這部分會在步驟 11 作介紹。
  - `testLoki` 和 `testIntent` 這兩支函式是測試用途，這部分會在步驟 12 作介紹。
  - `main block` 這部分會在步驟 13 做介紹。

11. 在 `execLoki` 中，input 和 output 分別是：

```markdown
input
        content       STR / STR[]    要執行 loki 分析的內容 (可以是字串或字串列表)
        filterLIST    STR[]          指定要比對的意圖 (空列表代表不指定)
        splitLIST     STR[]          指定要斷句的符號 (空列表代表不指定)
                                     * 如果一句 content 內包含同一意圖的多個 utterance，請使用 splitLIST 切割 content
        refDICT       DICT           幫助建立resultDICT的key

output
        resultDICT    DICT           合併 runLoki() 的結果
```

具體如何使用將留到後面介紹 main 時介紹。

12.  在 `testLoki` 和 `testIntent` 在不同專案會有不同的內容，目的是測試所設定的意圖在 Loki 中是否正常運作。方式是將意圖裡設定的意圖文句送入 Loki，檢查是否進入對應的意圖文句中。
```python
def testLoki(inputLIST, filterLIST):
    INPUT_LIMIT = 20
    for i in range(0, math.ceil(len(inputLIST) / INPUT_LIMIT)):
        resultDICT = runLoki(inputLIST[i*INPUT_LIMIT:(i+1)*INPUT_LIMIT], filterLIST)

    if "msg" in resultDICT:
        print(resultDICT["msg"])

def testIntent():
    # Exchange
    print("[TEST] Exchange")
    inputLIST = ['一百美元可以兌換台幣多少']
    testLoki(inputLIST, ['Exchange'])
    print("")
```

在步驟 4 中我們只設定了一句意圖文句，即 `一百美元可以兌換台幣多少`，所以 `testIntent` 中的 `inputLIST` 中只有這一句。

13. 接著我們進到 main block 中，一開始跑了 `testIntent`，我們如果直接執行這支 `專案名稱.py`，可以看到以下截圖：
    ![Advanced_test](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Manual/Loki_img_advanced13.png)
    可以看到每個測試的句子都有正確進到所屬的意圖文句中。
    繼續看後面的程式：
    ![mainBlock](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Manual/Loki_img_basic14-3.png)

- `filterLIST`、`splitLIST` 和 `refDICT` 是 `execLoki` **可能** 會用到的參數：
  - `filterLIST` **指定要比對的意圖**。可以是空的，寫成 `filterLIST = []`；也可以直接指定意圖，在這個例子中就會寫成 `filterLIST = ['Exchange']` 的形式。
  - `splitLIST` **指定要斷句的符號**。因為有些句子可能會很長，長到包含多個意圖，如果不斷句的話，只會對到最適合的一個意圖；但如果可以善用 `splitLIST`，就能做到將長句子斷開，進而讓短句子們各自對到適合的意圖。另外，您可能會注意到一個特別的小東西："\u3000"，它是全型空白。
  - `refDict` **幫助建立 resultDICT 的 key**。像是寫成：
```python
    refDICT = { # value 必須為 list
        #"key ": []
        "amount" : [],
        "source" : [],
        "target" : []
    }
```

- 隨後是 `execLoki` 的參數使用實作，您會看到天氣類型的句子作為舉例。
  - 第 13 行和第 17 行的差別為 **資料型別** 的不同。同樣的長句子，第 13 行是用字串儲存，而第 17 行是將句子分開，由字串列表的方式儲存。
  - 第 13 行和第 15 行的差別為 **是否使用 splitLIST**。第 13 行並未使用，第 15 行有使用。

總之，不同參數使用方式會導致 Loki 處理的結果不同。

14. 在 `intent/Loki_Intent.py` 檔案，開始編譯意圖語意的計算方法。

    ![start](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Manual/Loki_img_advanced14.png)

#### 釐清：進階意圖的使用，和基本意圖不太一樣。

您可以參考基本意圖的第 15 點，或者參看下方的程式碼。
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
  - 我們在步驟 4 時，有為每個句子設定相對應的 Regex，請將這份 Regex 複製待用。

    ![regex](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Manual/Loki_img_advanced04_finished.png)

  - 請使用 Regex 比對網頁，例如：[pythex](https://pythex.org/)，將適才所複製的 Regex 貼上 `Your regular expression` 和 `Your test string`

    ![regex_copy](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Manual/Loki_img_advanced14_copy.png)
    
  - 修改 `Your test string`，找到符合該結構的例句，使用者在這邊使用的範例為 `50泰銖可以兌換美金多少`

    ![regex_edit](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Manual/Loki_img_advanced14_edit.png)

  - 利用這個例句和該網站右下角的顯示資訊，可以知道 `50泰銖` 存在第一項、`美金` 存在第八項，也就是說 `args[0]` 存有 `50泰銖`、`args[7]` 存有 `美金`。

  - 有了這些資訊之後，再寫個小工具把 `50泰銖` 分開，就算是處理好這些資訊。

  15. 至此，您對進階意圖的使用已有基礎概念，下方程式碼為範例程式和結果。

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
    resultDICT = execLoki("50泰銖可以兌換美金多少", filterLIST=filterLIST, refDICT=refDICT)          

    pprint(resultDICT)
```

`[輸出結果]`：

  ![result](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Manual/Loki_img_advanced15.png)
