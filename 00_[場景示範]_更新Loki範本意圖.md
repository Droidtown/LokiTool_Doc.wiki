
下面是一個下載下來 `Loki 專案` 資料夾格式範例

```md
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

1. 如果要**更新意圖**，需要先在 Loki 介面更新完 Loki 範本後點擊 `[佈署模型]`，伺服器才會進行修改。

  ![佈署模型](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Manual/Loki_img10.png)

2. 接著回到 Loki 首頁，點擊 `[下載範本]` 後選擇程式語言 (如：Python) 開始下載。

   ![下載範本](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Manual/Loki_img17.png)

   解壓縮 .zip 檔案。

3. 在這份新的檔案中，我們只需要 `intent`資料夾的部分，建議先將該資料夾換一個名字（這邊我改成`newIntent`），然後將`newIntent`資料夾丟到原有專案的`intent`資料夾下方。

4. 到`lib`目錄下，執行指令`python3 Updater.py {新的專案 intent 目錄}`

在這邊的範例情況下就是寫成：`python3 Updater.py ../intent/newIntent`

5. 更新完成，可以移除`newIntent`資料夾了。
