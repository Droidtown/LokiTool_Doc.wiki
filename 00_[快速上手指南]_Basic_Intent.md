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

   解壓縮 .zip 檔案。檔案目錄結構如下：

   ```
   .  
   ├── 專案名稱.py
   ├── __init__.py
   ├── account.info
   └── intent
       ├── Loki_意圖名稱.py
       ├── USER_DEFINED.json
       ├── Updater.py
       └── __init__.py
   ```

10. 確認 `account.info` 檔案，是否正確填上 `USERNAME (使用者帳號)` 和 `LOKI_KEY (專案金鑰)`。
    ![Loki_參數](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Manual/Loki_parameters.png)


11. 進到 `專案名稱.py`，可以看到許多已編寫好的程式，您只需要關注：。  

  - `execLoki`，因為 `execLoki` 已經把東西都包好了，這部分會在步驟 12 作介紹。
  - `testLoki` 和 `testIntent` 這兩支函式是測試用途，這部分會在步驟 13 作介紹。
  - `main block` 這部分會在步驟 14 做介紹。

12. 在 `execLoki` 中，input 和 output 分別是：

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

13.  在 `testLoki` 和 `testIntent` 中，我們用卓騰專案 `FinBOT 金融應用機器人` 做為舉例。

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
    inputLIST = ['100台幣換美金','我想要100元美金','我想要美金100元','我想買100元美金','我想買美金100元','100美金要台幣多少','100美金要多少台幣','美金100要台幣多少','美金100要多少台幣','100元美金要台幣多少','100元美金要多少台幣','100美金能換多少台幣','美金100元要台幣多少','美金100元要多少台幣','今天美金兌換台幣是多少','100元美金可以兌換台幣多少','100元美金可以兌換多少台幣','美金100元可以兌換台幣多少','美金100元可以兌換多少台幣']
    testLoki(inputLIST, ['Exchange'])
    print("")
```

`testIntent` 的目的是測試所設定的意圖是否正常運作。

14.  接著我們進到 main block 中，同樣地我們用卓騰專案 `FinBOT 金融應用機器人` 做為舉例。

一開始跑了 `testIntent`，我們如果直接執行這支 `專案名稱.py`，可以看到以下截圖：

![testIntent 範例](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Manual/Loki_img_basic14-1.png)

可以看到每個測試的句子都有正確進到所屬的意圖文句中，也印證了第 14 點所說：「`testIntent` 的目的是測試所設定的意圖是否正常運作。」

繼續看後面的程式                        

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

- 了解完 `execLoki` 的使用後，我們試著改寫句子使其符合 `FinBOT 金融應用機器人` 專案，並將結果印出來，看看是否如我們所想，也就是將第 13 行到第 18 行改寫如下：

```python
  resultDICT = execLoki("今天美金兌換台幣是多少？100美金能換多少台幣？", filterLIST=filterLIST, refDICT=refDICT)
  print(resultDICT)
  resultDICT = execLoki("今天美金兌換台幣是多少？100美金能換多少台幣？", filterLIST=filterLIST, splitLIST=splitLIST, refDICT=refDICT)
  print(resultDICT)
  resultDICT = execLoki(["今天美金兌換台幣是多少？", "100美金能換多少台幣？"], filterLIST=filterLIST, refDICT=refDICT)
  print(resultDICT)
```

執行程式後可以得到這樣的結果：

![範例結果](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Manual/Loki_img_basic14-2.png)

可以發現原本很長的句子都能被成功斷句。另外，你可能有注意到每次斷句完成後都有一個 `{}` 出現，這是因為我們還沒寫好 resultDICT，請接著往下閱讀。

15. 在 `intent/Loki_Intent.py` 檔案，開始編譯意圖語意的計算方法。

![意圖範本](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Manual/Loki_img19.png)

這邊同樣使用 `FinBOT 金融應用機器人` 專案，大概可以寫成：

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
            
if utterance == "[今天][美金]兌換[台幣]是多少":
    if CHATBOT_MODE:
        resultDICT["response"] = getResponse(utterance, args)
    else:
        # write your code here
        # resultDICT [key].append(value)
        resultDICT["source"].append(args[1])
        resultDICT["target"].append(args[2])
```

utterance 中的句子，有些部分是用 `[]` 括起來的，這些被 `[]` 括起來的元素會按照順序存到 `args[]` 之中，可傳回 `resultDICT` 做進一步的利用。

16.  最後，執行 `專案名稱.py` 後，可以看到這樣的結果。
     ![抽詞結果](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Manual/Loki_img_basic16.png)

17.  至此，您已對建立 `基本意圖` 的使用有一定程度的掌握了，祝您順利。