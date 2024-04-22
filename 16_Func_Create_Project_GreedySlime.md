### 使用 Loki 上傳未分群文本資料，依據語意計算並生成分群模型。

若您僅擁有未經分類的資料集，GreedySlime 可以幫您整理資料，依照文本內容做分群。輸入新文本時，此模型可判斷該文本所屬群組，並生成該群之大綱。

以下分別介紹如何以 `Loki 線上版` 與 `LokiTool API` 建立 模型：


## 在線上版 Loki 建立 GreedySlime 分類模型

### 建立專案
在您登入 [Loki](https://api.droidtown.co/loki/) 之後，首先輸入您的專案名稱，並點選`建立專案`按鈕：

![建立 Loki 專案](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Kumoko/Kumoko_01.png?raw=true)

點選後會開啟選擇專案的界面，請依照下圖的指示操作：

![選擇專案內容](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Kumoko/Kumoko_07.png?raw=true)

完成之後，您就可以在下面的專案列表內找到剛剛建立的專案了，點選專案名稱即可進入該專案頁面。

### 上傳資料

在專案頁面的最上方即為 `上傳資料` 的區域：
![GreedySlime 上傳資料](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Kumoko/Kumoko_08.png?raw=true)

您需要使用提供的格式範本準備您的資料：
- title: 文本顯示標題
- content: 文本內容
- keyword: 一些相對重要的詞彙，若文本內有出現這些詞彙，則在計算時會加權處理

準備好資料後，您可以依據您資料集的文本類型選擇對應的 `分句方法`：
- 口語主題分句：口語化的資料，如會議記錄、講稿。
- 書面文本分句：紙本文件格式，如合約條款、判決書。

完成後，點選 `瀏覽` 按鈕或將資料拖曳至 `上傳資料` 區域，彼時會出現資料確認的界面，確認您的資料無誤後按下 `上傳` 即可。

資料成功上傳後，會顯示在下面的列表中。

### 部屬模型
上傳資料後，按下右側的 `部屬模型`，Loki GreedySlime 便會根據您的資料開始建立分類模型。此時將無法進入專案界面，須待專案分析完成方可重新進入。

![GreedySlime 分析中](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Kumoko/Kumoko_09.png?raw=true)

若您已建立完模型，但是有新的資料要上傳，則在上傳完成後再點選一次 `部屬模型`，即可依照專案內的資料重新分析。

p.s. 每次分析完畢後，GreedySlime 會自動生成一個附屬的 `句型分析模型` 專案，請 **不要** 刪除該專案，否則會影響到您模型的效果。

### 測試工具
在模型建立完後，您就可以透過 `測試工具` 使用剛建立好的模型，判斷新資料屬於哪一個分類。

![GreedySlime 測試工具](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Kumoko/Kumoko_05.png?raw=true)

- content: 欲判斷分類的測試文本內容
- keyword: 模型須注意的特殊詞彙（同上傳資料的 `keyword`）
- count(1~5): 輸出幾個最接近的分類數目，預設為 1（即只輸出最接近的那個分類）
- feature: 可調整加權的資料屬性，在您勾選後，模型會自動加重這些屬性的權重，以作為判斷分類時的依據。屬性的內容請參照 [Articut Pos 說明文件](https://api.droidtown.co/document/#Pos)。

### 設定生成模型
在使用測試工具時，除了判斷一段文本所屬的分類，您也可以設定生成模型，讀取輸入文本的內容並生成該文本在對應類別內的摘要。

點擊左側的 `設定生成模型`，應該會跳出如下圖的視窗： 

![NeuroKumoko 設定生成模型](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Kumoko/Kumoko_06.png?raw=true)

以在 `生成模型` 欄位選擇 `OpenAI ChatGPT` 為例，您需填入要使用該生成模型所需的內容，詳細閱讀並勾選 `免責聲明` 後，按下 `儲存設定`，即可在使用 `測試工具` 時自動生成測試內容摘要。

## 使用 LokiTool API 建立 GreedySlime 分類模型

```python
from requests import post
from pprint import pprint

url = "https://api.droidtown.co/Loki/Call/"  #線上版 URL
#url = "https://nlu.droidtown.co/Loki/Call/"  #英文版線上 URL
payload = {
    #"username" : "", # 這裡填入您在 https://api.droidtown.co 使用的帳號 email。     Docker 版不需要此參數！
    "func": "create_project",
    "data": {
        "name": "Weather", # 這裡填入您想要在 Loki 上建立的專案名稱
        "type": "greedy_slime" # 代表要建立分群模型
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
        #"loki_key" : "" # 每個專案會有一個其專屬的專案金鑰(loki_key)。     Docker 版不會回傳此參數！
    }
```

更多 API 操作請洽以下的連結：
- [新增文件](https://github.com/Droidtown/LokiTool_Doc/blob/main/LokiCall/Func_Insert_Document.md)
- [部屬 分類/分群 模型](https://github.com/Droidtown/LokiTool_Doc/blob/main/LokiCall/Func_Deploy_Model.md)
- [檢查模型部屬狀態](https://github.com/Droidtown/LokiTool_Doc/blob/main/LokiCall/Func_Check_Model.md)