## Regex 學習

### Articut

Articut 是 Droidtown 專為中文語言處理所建立的斷詞系統。透過「語法規則」，只用結構解決中文斷詞問題。
在斷詞的過程中，推理詞性標記（POS）和命名實體（NER）。

想要更了解 Articut，[傳送門](https://api.droidtown.co/document/#Articut_1)在此！

之所以要在此提及 Articut，原因是 Articut 會將句子中的斷詞結果加上`POS`的tag，了解`POS`結構後，會更有利於後續理解 Loki Advanced。

那麼，什麼是`POS`呢？

這邊有一句話：「你心之所向，即為我劍之所指。」
Articut在做的事情，就是：
1. 將這句話根據語法規則斷詞，變成`你/心/之/所/向/，/即/為/我/劍/之/所/指/。`
2. 加上`POS`後，變成了
```markdown
   <ENTITY_pronoun>你</ENTITY_pronoun>
   <ENTITY_nouny>心</ENTITY_nouny>
   <FUNC_inner>之</FUNC_inner>
   <ENTITY_nounHead>所</ENTITY_nounHead>
   <FUNC_inner>向</FUNC_inner>"
    "，"
   <FUNC_inner>即</FUNC_inner>
   <AUX>為</AUX>
   <ENTITY_pronoun>我</ENTITY_pronoun>
   <ENTITY_nouny>劍</ENTITY_nouny>
   <FUNC_inner>之</FUNC_inner>
   <FUNC_inner>所</FUNC_inner>
   <ACTION_verb>指</ACTION_verb>
    "。"
```
3. 後續目前按下不提

總而言之，`POS`將句子中的元素加上了專屬標記。

### Loki按鈕：`任意xx`是什麼？

<!-- 解釋tag -->
<!-- 解釋使用場景 -->
<!-- 不要扯到上手指南 -->

####  1. 任意字詞 `[^<]+`
在這一個結構中，可以匹配一個字到無限個字。像是舉`一百泰銖可以兌換台幣多少`這個例子的話。
這個句子如果寫成 Regex 會是下表左欄；而如果我們想擴充句子的可能性，像是讓`一百美金可以兌換台幣多少`也對到我們設計的`一百泰銖可以兌換台幣多少`句型，就可以讓**一百泰銖**的位置用`[^<]+`代替，如下表右欄。

|原文 regex 調整前|原文 regex 調整後|
|:-:|:-:|
|<KNOWLEDGE_currency>**一百泰銖**</KNOWLEDGE_currency>|<KNOWLEDGE_currency>**[^<]+**</KNOWLEDGE_currency>|
|(<MODAL>[\^<]+</MODAL>)?|(<MODAL>[^<]+</MODAL>)?|
|<(ACTION_verb\|VerbP)>兌換</(ACTION_verb\|VerbP)>|<(ACTION_verb\|VerbP)>兌換</(ACTION_verb\VerbP)>|
|<(UserDefined\|ENTITY_(nounHead\|nouny\|noun\|oov))>台幣</(UserDefined\|ENTITY_(nounHead\|nouny\|noun\|oov))>|<(UserDefined\|ENTITY_(nounHead\|nouny\|noun\|oov))>台幣</(UserDefined\|ENTITY_(nounHead\|nouny\|noun\|oov))>|
|<CLAUSE_HowQ>多少</CLAUSE_HowQ>|<CLAUSE_HowQ>[^<]+</CLAUSE_HowQ>|

如此，只要是`xx可以兌換台幣多少`，都可以對到`一百泰銖可以兌換台幣多少`這個句子結構中了。
（當然了，這邊的xx需要符合`<KNOWLEDGE_currency>`這個tag。）

#### 2. 任意結構 `(.+)?`
在這個結構中，表示任意結構都能匹配，包含空結構。
在理解這個結構時，使用者可以對照前述`任意字詞`的範例思考，進而發現兩者使用的不同。
在`任意字詞`的最後我們提到了...

> ......
> 如此，只要是`xx可以兌換台幣多少`，都可以對到`一百泰銖可以兌換台幣多少`這個句子結構中了。
> （當然了，這邊的xx需要符合`<KNOWLEDGE_currency>`這個tag。）

`任意結構`可以解除`任意字詞`**必須符合某個tag**的限制，像是如果我們希望`泰迪熊可以兌換台幣多少`也能對到`一百泰銖可以兌換台幣多少`，那就將`一百泰銖`的部分整個用`(.+)?`代換，如下表。

|原文 regex 調整前|原文 regex 調整後|
|:-:|:-:|
|<KNOWLEDGE_currency>**一百泰銖**</KNOWLEDGE_currency>|(.+)?|
|(<MODAL>[\^<]+</MODAL>)?|(<MODAL>[^<]+</MODAL>)?|
|<(ACTION_verb\|VerbP)>兌換</(ACTION_verb\|VerbP)>|<(ACTION_verb\|VerbP)>兌換</(ACTION_verb\VerbP)>|
|<(UserDefined\|ENTITY_(nounHead\|nouny\|noun\|oov))>台幣</(UserDefined\|ENTITY_(nounHead\|nouny\|noun\|oov))>|<(UserDefined\|ENTITY_(nounHead\|nouny\|noun\|oov))>台幣</(UserDefined\|ENTITY_(nounHead\|nouny\|noun\|oov))>|
|<CLAUSE_HowQ>[^<+</CLAUSE_HowQ>|<CLAUSE_HowQ>[^<]+</CLAUSE_HowQ>|

#### 3. 任意時間 `(<TIME_(holiday|justtime|day|week|month|season|year|decade)>[^<]+</TIME_(holiday|justtime|day|week|month|season|year|decade)>){1,10}`
在 Articut 斷詞中，時間有分成很多類型([一個傳送門飄過](https://api.droidtown.co/document/#Pos_4))，這樣的好處在`Loki`使用上會慢慢浮現，因為可以進一步操作！
講起來可能很難想像，我想直接看例子就能理解了：

|原句子|加上POS|
|:-:|:-:|
|下午|(<TIME_(holiday|justtime|day|week|month|season|year|decade)>[^<]+</TIME_(holiday|justtime|day|week|month|season|year|decade)>){1,10}|
|要|<(ACTION_verb|VerbP)>要</(ACTION_verb|VerbP)>|
|出門|<(ACTION_verb|VerbP)>出門</(ACTION_verb|VerbP)>|
|去|<(ACTION_verb|VerbP)>去</(ACTION_verb|VerbP)>|
|買|<(ACTION_verb|VerbP)>買</(ACTION_verb|VerbP)>|
|三點十五分|(<TIME_(holiday|justtime|day|week|month|season|year|decade)>[^<]+</TIME_(holiday|justtime|day|week|month|season|year|decade)>){1,10}|
|的|(<FUNC_in(ner|ter)>[^<]+</FUNC_in(ner|ter)>)?|
|車票|<(UserDefined|ENTITY_(nounHead|nouny|noun|oov))>車票</(UserDefined|ENTITY_(nounHead|nouny|noun|oov))>|

在這個"下午要出門去買三點十五分的車票"的句子中，出現了兩個「時間」。
這兩個時間被上的tag都是`任意時間`也就是`(<TIME_(holiday|justtime|day|week|month|season|year|decade)>[^<]+</TIME_(holiday|justtime|day|week|month|season|year|decade)>){1,10}`。
這是因為，`Loki`希望能盡量吃到所有可能的句子，但這也有個隱憂：「明年要出門去買三點十五分的車票」也會被這個句型網羅。
如果使用者不希望這種不合理的句子出現，可以自行修訂 tag ，像是只留下justtime和day，如下：`(<TIME_(justtime|day>[^<]+</TIME_(justtime|day)>){1,10}`

#### 4. 任意功能詞 `(<FUNC_in(ner|ter)>[^<]+</FUNC_in(ner|ter)>)`
關於功能詞是什麼，[芝麻開門](https://api.droidtown.co/document/#Pos_5)！

> 功能詞指的是中文詞彙中沒有實際意義的詞，且無法獨立成句。例如：介詞、連接詞、助詞…等。

在`Loki`，我們提供了`內向功能詞<FUNC_inner>`和`外向功能詞<FUNC_inter>`。
- 內向功能詞的完整語意可在本句以內滿足，像是`的`
- 外向功能詞的完整語意需在本句以外滿足，像是`然而`

例句：`大姊的項鍊很美，二姊的手環很美，然而那些都不是我的東西。`

內向功能詞所在的句子，句子以內的資訊已足以呈現出意義，像是：`大姊的項鍊很美`、`二姊的手環很美`。
可是，外向功能詞所在的句子，**無法單獨**呈現出意義，像是`然而那些都不是我的東西`如果單獨出現，會讓人感覺前後是否少了些什麼，語意上不完整，而這就是前述所說「外向功能詞的完整語意需在本句以外滿足」。

#### 5. 任意範圍 `<RANGE_(locality|period)>[^<]+</RANGE_(locality|period)>`
<!-- 看前後 -->

這邊的範圍指的是地名範圍和時間範圍，[傳送門在此](https://api.droidtown.co/document/#Pos_8)

首先，「地名範圍」的部分是指某個東西「之前」、「旁邊」、「上面」、「左邊」這類的詞
像是，`我在火車站前等你`這句話，在`Loki`中就會被斷成：
```markdown
<ENTITY_pronoun>我</ENTITY_pronoun>
<FUNC_inner>在</FUNC_inner>
<ENTITY_nouny>火車站</ENTITY_nouny>
<RANGE_locality>前</RANGE_locality>
<ACTION_verb>等</ACTION_verb>
<ENTITY_pronoun>你</ENTITY_pronoun>
```
在這個例子中，**前**就屬於<RANGE_locality>，專指「火車站」這個地方的**前**面。

再來，「時間範圍」的部分也是同個思路。
例句：`我預計會在8點到9點之間回到家`，在`Loki`中就會被斷成：
```markdown
<ENTITY_pronoun>我</ENTITY_pronoun>
<ENTITY_noun>預計會</ENTITY_noun>
<FUNC_inner>在</FUNC_inner>
<TIME_justtime>8點</TIME_justtime>
<AUX>到</AUX>
<TIME_justtime>9點</TIME_justtime>
<RANGE_period>之間</RANGE_period>
<ACTION_verb>回到</ACTION_verb>
<ENTITY_noun>家</ENTITY_noun>
```
在這句子中，**之間**就屬於<RANGE_period>，專指「8點到9點」這個時間段**之間**。

#### 6. 任意名詞 `<(UserDefined|ENTITY_(noun(Head|y)?|oov))>[^<]+</(UserDefined|ENTITY_(noun(Head|y)?|oov))>`

對 Articut 而言，名詞會被分成不同類別，具體類別可以參考[這邊](https://api.droidtown.co/document/#Pos_2)。
了解這些類別後，進而控制該位置能允許的類別。
若該位置能擺放<ENTITY_nounHead>和 UserDefined，那麼，就將`任意名詞`生成的 tag 從
`<(UserDefined|ENTITY_(noun(Head|y)?|oov))>[^<]+</(UserDefined|ENTITY_(noun(Head|y)?|oov))>`
調整成`<(UserDefined|ENTITY_nounHead)>[^<]+</(UserDefined|ENTITY_nounHead)>`
就能完成需求了。

#### 7. 任意修飾詞 `(<(MODIFIER|ModifierP)>[^<]+</(MODIFIER|ModifierP)>)?`

修飾詞用來修飾句子，讓句子所要表達的意思變得豐富、完整。關於修飾詞，請看[這邊](https://api.droidtown.co/document/#Pos_5)。
- **MODIFIER**指的是形容詞和副詞
- **ModifierP**則代表形容詞或副詞詞組。由一個「形容詞/副詞」加上一「…地」組成。像是：`<ModifierP>明顯地</ModifierP>`

#### 8. AI推薦動詞
<!-- 全選、全不選 -->
在設定好 Advanced Intent 後，會需要對生成的 Regex 做修改，使得該「句型」可以收集到的「句子」作一定程度的延伸。
看看例子吧~

![ai推薦動詞](https://github.com/Droidtown/LokiTool_Doc/blob/main/media/Regex/ai_recommend.gif)

可以在 gif 中觀察到：
輸入「一百日幣可以退換台幣多少」後，所生成的 Regex 中有`兌換`這個動詞，這時候按下`AI 推薦動詞`後，就可以得到跟`兌換`相似的其他動詞組合可做為參考。
接著，經過自身評估後，可將這些動詞組合填入`兌換`的位置。

這邊要注意的是：
原本的`兌換`沒有被括號括起，而如果要新增多個動詞的話，需要寫成 gif 中所看到的形式：`(兌換|xx|xx|xx)`，才是合法的喔。