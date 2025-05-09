# LokiTool Document
## 歡迎來到 LokiTool Wiki！
LokiTool 為操作 [Loki 網頁介面](https://api.droidtown.co/loki/) 的 API 指令集。所有在 Loki 網頁介面中看到的按鈕，都有相對應的 API 指令可操作。
使用 LokiTool 提供的指令，管理您在 Loki 上的所有專案與意圖，可以快速地新增大量文本與自定義辭典內容至 Loki 中，建立 `意圖/句型分析模型`、`文本[分類/分群]模型`，並再串接各種應用輸出。

## LokiTool 版本
Loki 支援 `網頁介面` 與 `Docker` 兩種使用方法，讓您可以在各種環境下呼叫並執行 LokiTool。

- 網頁界面版
至 [Loki 網頁界面](https://api.droidtown.co/loki/) 建立帳戶後，即可免費使用線上版的 Loki！
- Docker
請參考 Articut Docker 內附的說明。

# LokiTool 使用說明
Loki 為語言導向的詞彙界面，是一套 `自然語言理解(NLU)` 引擎，透過分析句法，將輸入文本依句型分類。

Loki 提供了 `意圖/句型分析` 模型 與 `文本[分類/分群]` 模型，讓您可以依照不同的 NLP 情境，選擇最適合的模型開發和管理。

本說明將會詳細介紹 LokiTool 的各式用法與應用情境。

> 本說明適用於 [Loki 網頁界面](https://api.droidtown.co/loki/) , [英文版 Loki 網頁界面](https://api.droidtown.co/loki/) 和 Articut Docker 所附上的 LokiTool。

> [!NOTE]
>
> 使用 Loki，您可以在使用極少量的資料下，有效處理大量的輸入文本，針對不同句型調整開發，並搭配生成式 AI 完善輸出。

## 一、 意圖/句型分析模型

執行 NLP 任務時，在不同的知識背景或是應用情境下，即使是相同的語料，也有可能代表截然不同的意義。每一個獨立的 `句型`，在不同的情境上所表達的意思也會大相逕庭。

Loki 提供了 `意圖/句型分析模型`，對於不同的使用情境建立一個專門的專案，處理其中會出現的所有句型 。

### 基本功能
要建立一個 Loki 的 `意圖/句型分析模型`，請參考以下的步驟，並點擊標題獲得更詳細的說明：
- 創建一個專案([01_Func_Create_Project_Intent](https://github.com/Droidtown/LokiTool_Doc/wiki/01_Func_Create_Project_Intent))：
    針對您這次的 NLP 任務建立一個專案，方便區分與管理。
- 創建意圖([02_Func_Create_Intent](https://github.com/Droidtown/LokiTool_Doc/wiki/02_Func_Create_Intent))：
    將這次任務內出現的句型做劃分，依照目標分別建立意圖。
- 輸入句型([03_Func_Insert_Utterance](https://github.com/Droidtown/LokiTool_Doc/wiki/03_Func_Insert_Utterance))：
    把句型建立至模型中，處理各式各樣可能的輸入。
- 更新自定義辭典([04_Func_Update_Userdefined](https://github.com/Droidtown/LokiTool_Doc/wiki/04_Func_Update_Userdefined))：
    把句型建立至模型中，處理各式各樣可能的輸入。


以下的說明可以讓您檢查、調整或刪除 `意圖/句型分析模型` 的內容：
- 獲取專案資訊([05_Func_Get_Info](https://github.com/Droidtown/LokiTool_Doc/wiki/05_Func_Get_Info))：
    獲得一個專案內所有意圖中的句型。
- 獲取句型([06_Func_Get_Utterance](https://github.com/Droidtown/LokiTool_Doc/wiki/06_Func_Get_Utterance))：
    獲得專案內一個指定意圖中的句型。
- 檢查句型([07_Func_Match_Utterance](https://github.com/Droidtown/LokiTool_Doc/wiki/07_Func_Match_Utterance))：
    獲得一個專案內所有意圖中的句型。
- 清空自定義辭典([08_Func_Reset_Userdefined](https://github.com/Droidtown/LokiTool_Doc/wiki/08_Func_Reset_Userdefined))：
    清空一個專案內的所有自定義辭典。

### 進階功能
#### 1. 加入生成模型 - 加入 LLM

##### a. 基本意圖：
在使用 Loki 內的 `意圖/句型分析模型`中的 `基本意圖` 時，可以加入LLM（設定生成模型），藉此有一些功能能使用。

- 針對每個句型生成同義句：幫助使用者生成同物句。
  - 每個句子右邊都有「生成同義句」按鈕
    ![生成同義句-1](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Set_LLM/SetLLM_06.png?raw=true)
  - LLM 將根據句子內容生成同義句
    ![生成同義句-2](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Set_LLM/SetLLM_07.png?raw=true)
  - 新生出來的句子左方，會標記自己是第 X 句所生出來的
    ![生成同義句-3](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Set_LLM/SetLLM_08.png?raw=true)

> [!NOTE]
>
> 生成同義句功能沒有 API 介面

- 針對每個句型生成特定的回覆格式，自定義輸出。
  - [場景示範](https://github.com/Droidtown/LokiTool_Doc/wiki/00_%5B%E5%A0%B4%E6%99%AF%E7%A4%BA%E7%AF%84%5D_%E4%BD%BF%E7%94%A8%E7%94%9F%E6%88%90%E6%A8%A1%E5%9E%8B)
  - API串接：
    - 設定生成模型([09_Func_Set_LLM](https://github.com/Droidtown/LokiTool_Doc/wiki/09_Func_Set_LLM))：選擇欲使用之生成模型。
    - 導入補充內容([10_Func_Insert_Assistant](https://github.com/Droidtown/LokiTool_Doc/wiki/10_Func_Insert_Assistant))：使用生成模型時，經常會遇到模型不理解專業知識的問題，而導入額外的補充內容可以增加回覆的正確性。
    - 更新 `Prompt`([11_Func_Update_Prompt](https://github.com/Droidtown/LokiTool_Doc/wiki/11_Func_Update_Prompt))：進一步設定 `Prompt`，搭配 Assistant 提昇模型表現。

- Alias 替換別名功能：在使用生成模型時，往往需要將一些真實資料帶入至模型中，以確保模型的產出無誤。但是 **將資料輸入至 AI 模型** 有導致個資外洩的風險！使用我們「Alias 替換別名」功能將能免於這項侵害。
  - [場景範例](https://github.com/Droidtown/LokiTool_Doc/wiki/00_%5B%E5%A0%B4%E6%99%AF%E7%A4%BA%E7%AF%84%5D_%E4%B8%B2%E6%8E%A5-Alias-%E5%8A%9F%E8%83%BD)
  - API 串接：
    - 更新別名設定([12_Func_Update_Alias](https://github.com/Droidtown/LokiTool_Doc/wiki/12_Func_Update_Alias))：設定一個專案內欲取代的別名。
    - 預覽別名效果([13_Func_Preview_Alias](https://github.com/Droidtown/LokiTool_Doc/wiki/13_Func_Preview_Alias))：預覽一個專案內已經套用的別名設定。
    - 使用別名生成回覆([14_Func_Run_Alias](https://github.com/Droidtown/LokiTool_Doc/wiki/14_Func_Run_Alias))：使用別名，將資料輸入至生成模型並得到回覆。
    - 清空別名([15_Func_Reset_Alias](https://github.com/Droidtown/LokiTool_Doc/wiki/15_Func_Reset_Alias))：清空一個專案內所有別名設定。

##### b. 進階意圖

目前暫時沒有設計搭配生成模型的進階意圖功能

#### 2. 長名詞自動偵測
- 使用 Loki `意圖/句型分析模型` 時，時常會需要使用到自定義辭典，根據情況建立特定的辭典庫。但有一些較為專業性，或是特有名稱等長詞彙，這類名詞通常無法被總結出一個很好的規律，抑或是變化眾多。這時您便可以使用我們的 `長名詞自動偵測` 功能，自動偵測長名詞並建置自定義辭典中，減少模型出錯與人工校對的成本。
- 長名詞自動偵測的 [範例](https://github.com/Droidtown/LokiTool_Doc/wiki/00_%5B%E5%A0%B4%E6%99%AF%E7%A4%BA%E7%AF%84%5D_%E9%95%B7%E5%90%8D%E8%A9%9E%E8%87%AA%E5%8B%95%E5%81%B5%E6%B8%AC)

### 額外資源
- [匯入Loki意圖](https://github.com/Droidtown/LokiTool_Doc/wiki/00_%5B%E5%A0%B4%E6%99%AF%E7%A4%BA%E7%AF%84%5D_%E5%8C%AF%E5%85%A5Loki%E6%84%8F%E5%9C%96)：意圖整合必備知識
- [更新Loki範本意圖](https://github.com/Droidtown/LokiTool_Doc/wiki/00_%5B%E5%A0%B4%E6%99%AF%E7%A4%BA%E7%AF%84%5D_%E6%9B%B4%E6%96%B0Loki%E7%AF%84%E6%9C%AC%E6%84%8F%E5%9C%96)：更新 Loki 專案必備知識

- 關於基本意圖(basic_intent)和進階意圖(advanced_intent)的一系列教學指南
  - [00_[快速上手指南]_Basic_Intent](https://github.com/Droidtown/LokiTool_Doc/wiki/00_%5B%E5%BF%AB%E9%80%9F%E4%B8%8A%E6%89%8B%E6%8C%87%E5%8D%97%5D_Basic_Intent)
  - [00_[快速上手指南]_Advanced_Intent](https://github.com/Droidtown/LokiTool_Doc/wiki/00_%5B%E5%BF%AB%E9%80%9F%E4%B8%8A%E6%89%8B%E6%8C%87%E5%8D%97%5D_Advanced_Intent)
- 使用進階意圖(advanced_intent)可能會需要的資源
  - [00_[學習資源]_Regex](https://github.com/Droidtown/LokiTool_Doc/wiki/00_%5B%E5%AD%B8%E7%BF%92%E8%B3%87%E6%BA%90%5D_Regex)


## 二、 文本 \[分類/分群\] 模型

在工程上，一批資料在被使用前，必定要經過前處理，整理出每筆資料的屬性，建立分類後才能進一步的做使用。由人工來處理資料，標準不僅會因人而異，也必須要耗費大量的時間和資源。
Loki 可以分析文本的內容，依其類別自動進行 [**分類(有人工標籤)**] 或 [**分群(無人工標籤)**] 的處理，即 `NeuroKumoko(文本分類)` 以及 `GreedySlime(文本分群)` 等模型產生平台，具「出處回溯」的功能，可提高 AI 的可信任度！
**另外，在設定 LLM 以後，針對每一類或每一群，還可分別產生摘要。**

### 1. NeuroKumoko(文本分類)
在建立一套分類模型的過程中，「資料」是其中最為重要的一環。好的資料不僅能讓您在建立模型時事半功倍，也能保證模型的輸出表現。
若您擁有已標記完成的資料集，NeuroKumoko 可以依照您給定的標籤建立資料模型。當輸入新文本時，此模型可判斷該文本所屬標籤，並生成該分類的大綱。

- `NeuroKumoko` 專案 [範例](https://github.com/Droidtown/LokiTool_Doc/wiki/00_%5B%E5%A0%B4%E6%99%AF%E7%A4%BA%E7%AF%84%5D_NeuroKumoko%E5%B0%88%E6%A1%88)

`NeuroKumoko` 以「有標籤的文本」為基底，輸入已標記好標籤的資料集建立一個 `文本分類` 模型，讓您可以依自定義的標籤，判斷新文本語意最接近的分類。
- 建立一個文本分類專案([16_Func_Create_Project_NeuroKumoko](https://github.com/Droidtown/LokiTool_Doc/wiki/16_Func_Create_Project_NeuroKumoko))：
    針對您的文本分類任務建立一個專案，方便區分與管理。
- 上傳所需文本([18_Func_Insert_Document](https://github.com/Droidtown/LokiTool_Doc/wiki/18_Func_Insert_Document))：
    上傳您文本分類任務的文本。
- 部署文本分類模型([19_Func_Deploy_Model](https://github.com/Droidtown/LokiTool_Doc/wiki/19_Func_Deploy_Model))：
    部署模型並分類文本。
- 取得文本分類模型部署狀態([20_Func_Check_Model](https://github.com/Droidtown/LokiTool_Doc/wiki/20_Func_Check_Model))：
    取得文本分類模型部署狀態 `分析中`/`分析完成` 。

如果您想讓 LLM 助您一臂之力，產生文章摘要，您可以額外設定：
- 設定生成模型([09_Func_Set_LLM](https://github.com/Droidtown/LokiTool_Doc/wiki/09_Func_Set_LLM))：
    選擇欲使用之生成模型。

### 2. GreedySlime(文本分群)
若您僅擁有未經分類的資料集，GreedySlime 可以幫您整理資料，依照文本內容做分群。

- `GreedySlime` 專案 [範例](https://github.com/Droidtown/LokiTool_Doc/wiki/00_%5B%E5%A0%B4%E6%99%AF%E7%A4%BA%E7%AF%84%5D_GreedySlime%E5%B0%88%E6%A1%88)

`GreedySlime` 以「無標籤的段落」為單位，使用我們的獨家演算法，幫您計算資料集內各句的語意，依據結果將文本自動分段，並將主題意義相近的文本聚攏為一群 (cluster)。輸入新文本時，此模型可判斷該文本所屬群組，並生成該群之大綱。

- 建立一個文本分群專案([17_Func_Create_Project_GreedySlime](https://github.com/Droidtown/LokiTool_Doc/wiki/17_Func_Create_Project_GreedySlime))：
    針對您的文本分群任務建立一個專案，方便區分與管理。
- 上傳所需文本([18_Func_Insert_Document](https://github.com/Droidtown/LokiTool_Doc/wiki/18_Func_Insert_Document))：
    上傳您文本分群任務的文本
- 部署文本分群模型([19_Func_Deploy_Model](https://github.com/Droidtown/LokiTool_Doc/wiki/19_Func_Deploy_Model))：
    部署模型並分群文本。
- 取得文本分群模型部署狀態([20_Func_Check_Model](https://github.com/Droidtown/LokiTool_Doc/wiki/20_Func_Check_Model))：
    取得文本分群模型部署狀態 `分析中`/`分析完成` 。
- 取得文本的來源([21_Func_Get_Source](https://github.com/Droidtown/LokiTool_Doc/wiki/21_Func_Get_Source))：取得 GreedySlime 模型內各文本的來源出處

如果您想讓 LLM 助您一臂之力，產生文章摘要，您可以額外設定：
- 設定生成模型([09_Func_Set_LLM](https://github.com/Droidtown/LokiTool_Doc/wiki/09_Func_Set_LLM))：
    選擇欲使用之生成模型。

### 優勢：高準確率與穩定輸出的新選擇
我們的模型支援「以文搜文」：輸入一段與模型資料集相似的內容，以上兩個模型都可以幫您找到內容最相關的幾段文本，保證模型句句屬實，口說有憑。

相較於使用一般的 AI 分類模型，我們提供的解法在保證準確率的同時，還擁有以下的優點：
- 相對極少量的訓練資料
- 輸出結果穩定
- 提供自訂關鍵詞輸入，提高特定文字的權重
- 可依據文字的 `POS/NER標記` 調整分類關聯性

![Loki 優點](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Kumoko/Kumoko_0.png?raw=true)

