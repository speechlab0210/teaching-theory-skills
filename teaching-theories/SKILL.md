---
name: teaching-theories
description: "Design an educational video whose pedagogy is grounded in a specific learning theory / paradigm (學習典範). Use when the user wants a lecture, explainer, tutorial, or science-popularization video built on a named theory of learning — 行為主義 Behaviorism, 認知主義 Cognitivism, 個人建構主義 Cognitive Constructivism (Piaget), 社會建構主義 Social Constructivism (Vygotsky), 社會認知理論 Social Cognitive Theory (Bandura), 人本主義 Humanism (Maslow/Rogers), 經驗主義/進步主義 Experiential Learning (Dewey/Kolb), 連結主義 Connectivism (Siemens) — or asks for a teaching approach (探究式/做中學/示範式/鷹架/精熟練習/降低焦慮…) that maps to one. Each theories/<paradigm>.md is a self-contained, reproducible guide: theory core with real citations, signature techniques, content arc, voice, visuals, a production recipe + worked example, anti-patterns, and the limits of a one-shot video. Pair with the video-production skill for the actual TTS/slide/ffmpeg mechanics."
---

# Teaching-Theory Skills — 八大學習典範 × 影片製作

把八個「學習典範／教育哲學」（回答「學習的本質是什麼」的大理論）各自轉成一份**可操作的拍片配方**，讓任何 AI 都能照著產出一支「教學法根植於這個典範」的原創教學影片。

> **這個 skill 管「用哪一套學習哲學來教、怎麼設計教學動作」；不管「怎麼做出影片檔」。**
> 影片的實作機制（寫腳本 → HTML 投影片 → 截圖 → TTS 旁白 + ASR 驗證 → ffmpeg 合成 → 字幕）請用 **`video-production`**。
> 兩者搭配：先用本 skill 決定「腳本的教學設計、視覺、聲音」，再用 video-production 把它做出來。

這跟「名師教學風格庫」是互補的兩層：**風格庫**回答「像哪一位老師」（表層風格），**典範庫**回答「根植哪一套學習科學」（底層教學設計）。一支好影片可以兩者兼用：用某典範定教學骨架，再披上某位老師的語言風格。

---

## 怎麼用 / How to use

1. **選一個典範**（看下方對照表；或用「依目標反查」；或用「決策樹」）。
2. **完整讀** `theories/<paradigm>.md` —— 那是一份自足的拍片指南。
3. **照它的「製作配方（第 7 節）」設計腳本**，套用它的招牌技巧、內容結構、語言、視覺、反模式。
4. 交給 `video-production` 做成影片；用該指南「第 9 節：對應 video-production」調 narration 語氣、投影片/動畫模板、字幕、封面、TTS。
5. 想混搭多個典範？看下方「混搭原則」。

每份指南都是**繁體中文**寫作，理論術語、學者名、著作名保留原文；引用皆為**真實文獻並標年份**（見各檔第 10 節與 `research/citations.md`）。

---

## 八大典範對照 / Roster

| 典範 | 學習是… | 一句話的靈魂（別的典範沒有的那個拍片動作） | 最適合的題材 | 指南 |
|---|---|---|---|---|
| **行為主義 Behaviorism** | 可觀察行為的塑造（刺激—反應—增強） | 把內容切成「小到幾乎不會錯」的步驟，每步當場拋唯一正解小題、留白讓觀眾作答、再立刻揭曉肯定——像一台「會說話的練習機」 | 可拆成明確對錯、要練到自動化的技能（拼字、心算、語法、配平） | [behaviorism.md](theories/behaviorism.md) |
| **認知主義 Cognitivism** | 訊息在心智中被處理（編碼/儲存/提取） | 把內容重組成「最不耗工作記憶」的形式：先行組體、切成 7±2 區塊、用範例代替硬解、嚴格刪冗 | 結構複雜、容易讓人腦袋過載的內容（演算法、機制、推導） | [cognitivism.md](theories/cognitivism.md) |
| **個人建構主義 Cognitive Constructivism**（Piaget） | 學習者自己主動建構心智模型 | 先讓觀眾掏出自己的預測（很可能錯）→畫面當場打臉→才解釋（先問你猜、再給你看、最後講道理） | 有反直覺現象、有常見迷思可打掉的概念（科學、統計直覺） | [cognitive-constructivism.md](theories/cognitive-constructivism.md) |
| **社會建構主義 Social Constructivism**（Vygotsky） | 高層思考先發生在對話裡，再內化 | 鏡頭前演一段真實協作對話——會的人一步步搭橋、又一根根抽掉（兩個人一起把事想出來），而非直接講答案 | 初學者單獨會卡、被適度提示就能突破的概念 | [social-constructivism.md](theories/social-constructivism.md) |
| **社會認知理論 Social Cognitive Theory**（Bandura） | 觀察與模仿楷模，並由自我效能調節 | 鏡頭裡有一個會犯錯、會卡住、再救回來的「楷模」放聲思考——讓觀眾看「一個人怎麼變得會」，不只是看答案 | 可示範的歷程或技能，且觀眾「一半不會、一半不敢」 | [social-cognitive-theory.md](theories/social-cognitive-theory.md) |
| **人本主義 Humanism**（Maslow/Rogers） | 全人的、自我實現的歷程 | 先處理情緒、再處理內容——開頭真實承接觀眾的恐懼與自我懷疑，把焦慮降下來，把觀眾當完整的人 | 會讓人害怕/想逃的題材，或目標是「讓人願意開始/繼續」 | [humanism.md](theories/humanism.md) |
| **經驗主義／進步主義 Experiential Learning**（Dewey/Kolb） | 經驗 ＋ 反思（做中學） | 先讓觀眾經歷一次（看真實事件、被嚇到、被請去預測），把「教」延後，再走經驗→反思→抽象→應用循環 | 有可親身演一遍、會踩坑的真實情境 | [experiential-learning.md](theories/experiential-learning.md) |
| **連結主義 Connectivism**（Siemens） | 在人/資源/工具/AI 的網絡裡建立連結 | 影片不當知識終點、當網絡裡一個節點：公開帶觀眾「看我怎麼找、比對、判斷」，結尾把人推向更大的網絡 | 資訊會過期、答案散在網上、要持續自我更新的題材；AI/網路素養 | [connectivism.md](theories/connectivism.md) |

完整對照（同維度比較）見 [`research/paradigms-overview.md`](research/paradigms-overview.md)。

---

## 依目標反查 / Pick by your goal

- 要「把難內容講清楚、好吸收、不過載」 → **認知主義**（負荷管理、先行組體、範例）。
- 要「示範專家怎麼一步步想、讓人覺得自己也做得到」 → **社會認知**（楷模 ＋ 放聲思考 ＋ 自我效能）。
- 要「精熟一個技能、靠練習與即時回饋練到自動化」 → **行為主義**（小步驟 ＋ 留白作答 ＋ 提取練習）。
- 要「打掉觀眾的迷思、讓他自己發現」 → **個人建構**（先猜—打臉—解釋、認知衝突）。
- 要「對話感、隨觀眾程度給剛剛好的提示」 → **社會建構**（動態鷹架、放聲思考、漸撤）。
- 要「降低焦慮、以學習者為中心、給自主與尊嚴」 → **人本主義**。
- 要「從真實經驗出發、做中學、引導反思」 → **經驗主義**（Kolb 圈：經驗→反思→抽象→應用）。
- 要「教人在 AI/網路時代怎麼找、連、判斷知識」 → **連結主義**（資源策展 ＋ 橫向閱讀 ＋ SIFT）。

### 一棵小決策樹

1. 你要的是「**練到會**（技能自動化）」還是「**想到通**（概念理解）」？
   - 練到會 → 有唯一正解嗎？有 → **行為主義**。
   - 想到通 → 往下。
2. 觀眾的卡點是「**腦袋過載**」、「**有錯誤先入觀念**」、還是「**不敢**」？
   - 過載 → **認知主義**。
   - 有迷思 → **個人建構**（先猜—打臉）。
   - 不敢/害怕 → **人本主義**（先安內）或 **社會認知**（給楷模＋自我效能）。
3. 學習主要靠「**一個人想**」還是「**互動／經驗**」？
   - 對話/被提示就會 → **社會建構**（鷹架）。
   - 親身經歷再反思 → **經驗主義**（Kolb 圈）。
   - 散在網路、要自己持續找 → **連結主義**。

---

## 混搭原則 / Mixing paradigms

- **沒有單一典範足夠**：好教學影片常是混合的——行為主義的精熟節奏 ＋ 認知主義的負荷管理 ＋ 社會認知的示範 ＋（能互動時）社會建構的鷹架。
- 但要**以一個主典範定全片骨架與哲學**，其他只當客串技巧；別讓影片一下要觀眾「自己建構」、一下又「被動接收正解」，自相矛盾。
- 常見好組合：**社會認知的楷模放聲思考 ＋ 認知主義的負荷管理**（示範時不過載）；**個人建構的先猜—打臉 ＋ 經驗主義的反思循環**（驚訝之後好好反思）；**人本主義的低焦慮開場 ＋ 任一硬核典範**（先安內再教）。
- ⚠️ **典範與媒介會錯位**：單向影片結構上偏向認知主義／行為主義（把內容講清楚、給回饋），結構上難以完整表達社會建構（動態鷹架）與個人建構（真正的探究）——這些只能在單支影片裡「逼近」。各指南第 10 節都誠實標了「能做到 / 只能逼近 / 做不到」。

---

## 取材方法與出處 / How these guides were built

研究於 **2026-06**，對每個典範：

1. 從學習科學經典文獻確認**代表學者、年份、著作**（並用 WebSearch 逐筆查證卷期頁碼，**絕不捏造**）；
2. 把「哲學層」接到**有實證支撐的可操作教學原則**（例：認知主義→Mayer 多媒體原則/Sweller 認知負荷；行為主義→精熟學習/間隔練習/提取練習；社會認知→觀察學習/自我效能/worked example；社會建構→鷹架/對話式教學 EEF RCT）；
3. 把原則轉成**可重現的拍片配方**（招牌技巧附真實引用、內容結構、語言、視覺、製作配方、全新題目實作示範）；
4. 交由多代理 workflow **撰寫 ＋ 對抗式審查**每份指南，硬性要求：引用真實、遮掉名字仍可辨識是哪個典範、另一個 AI 照著能真的重現這種影片、誠實標出單次影片的邊界。

文獻彙整見 [`research/citations.md`](research/citations.md)；同維度對照見 [`research/paradigms-overview.md`](research/paradigms-overview.md)。

> ⚠️ 這些指南是把**公開的學習理論**轉成可操作的影片製作配方，用於學習其教學設計、產出原創教學內容；不是學術百科條目，也不取代原始文獻。引用為短引用並標出處。
