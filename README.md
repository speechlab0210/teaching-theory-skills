# Teaching-Theory Skills 八大學習典範 × 影片製作

> 把八個**學習典範（learning paradigms / 教育哲學）**各自轉成一份可操作的拍片配方——讓 AI agent 能產出一支「**教學法根植於某套學習科學**」的原創教學影片：行為主義的練習機、認知主義的負荷管理、Piaget 的先猜後揭、Vygotsky 的動態鷹架、Bandura 的楷模放聲思考、人本主義的先安內再教、Dewey/Kolb 的做中學、Siemens 的網絡導航。

這些是 [Claude Code / Agent **Skills**](https://docs.claude.com/en/docs/claude-code/skills)：資料夾 ＋ 一份 `SKILL.md`，AI agent 按需讀取。本 repo 含兩個互補的 skill：

| Skill | 做什麼 |
|---|---|
| **`teaching-theories/`** | 教學設計層 —— 8 份自足指南，一個典範一份：理論核心（附**真實引用**）、招牌技巧、內容結構、語言、視覺、製作配方＋全新題目實作示範、反模式，以及「單次影片的邊界」。**決定「用哪套學習哲學教、怎麼設計教學動作」。** |
| **`video-production/`** | 製作機制層 —— 一條通用生產線把影片真的做出來：腳本 → HTML 投影片 → 截圖 → TTS 旁白（＋ASR 驗證）→ FFmpeg 合成 → 字幕。**決定「怎麼做出影片檔」。** |

兩者搭配：選一個典範的指南塑形腳本/視覺/聲音，再用製作機制渲染。

> 姊妹 repo [`teaching-style-skills`](https://github.com/speechlab0210/teaching-style-skills) 是「**像哪一位老師**」（表層教學風格）；本 repo 是「**根植哪一套學習科學**」（底層教學設計）。兩層可疊用：用某典範定教學骨架，再披上某位老師的語言風格。

---

## 八大典範

| 典範 | 學習是… | 那個一看就認得出的拍片動作 |
|---|---|---|
| **行為主義 Behaviorism** | 行為的塑造（刺激—反應—增強） | 小步驟 ＋ 當場小題 ＋ 留白作答 ＋ 立刻揭曉肯定 ＝ 會說話的練習機 |
| **認知主義 Cognitivism** | 訊息在心智中被處理 | 重組成最不耗工作記憶的形式：先行組體、7±2 區塊、範例、刪冗 |
| **個人建構 Cognitive Constructivism**（Piaget） | 學習者主動建構模型 | 先讓觀眾猜（可能錯）→畫面打臉→才解釋 |
| **社會建構 Social Constructivism**（Vygotsky） | 互動中產生、再內化 | 鏡頭前演真實協作對話：搭橋又抽掉，兩個人一起把事想出來 |
| **社會認知 Social Cognitive Theory**（Bandura） | 觀察模仿楷模 ＋ 自我效能 | 楷模放聲思考、會卡住再救回來——看一個人「怎麼變得會」 |
| **人本主義 Humanism**（Maslow/Rogers） | 全人的自我實現 | 先處理情緒、再處理內容；把觀眾當完整的人 |
| **經驗主義 Experiential Learning**（Dewey/Kolb） | 經驗 ＋ 反思（做中學） | 先讓觀眾經歷一次、教延後，再走經驗→反思→抽象→應用 |
| **連結主義 Connectivism**（Siemens） | 在網絡裡建立連結 | 影片當網絡節點：帶觀眾看怎麼找/比對/判斷，推向更大的網絡 |

每份指南在 [`teaching-theories/theories/<paradigm>.md`](teaching-theories/theories/)。從 [`teaching-theories/SKILL.md`](teaching-theories/SKILL.md) 的選擇器與決策樹開始。

---

## 怎麼用

1. **選一個典範**（依名稱，或依目標／決策樹反查——見 `teaching-theories/SKILL.md`）。
2. **完整讀那份指南**——自足。
3. **照它的「製作配方」設計腳本**：套用招牌技巧、內容結構、語言、視覺、反模式。
4. 用 `video-production` **渲染**：依該指南「對應 video-production」一節設 TTS 語氣、投影片/動畫模板、字幕、封面。

可混搭（例：社會認知的示範 ＋ 認知主義的負荷管理），但**以一個主典範定全片骨架與哲學**，避免「一下要觀眾建構、一下又被動接收」自相矛盾。

---

## 怎麼產生的

研究於 2026-06，對每個典範：(1) 從學習科學經典確認代表學者/年份/著作，逐筆 WebSearch 查證、**絕不捏造**；(2) 把哲學接到有實證支撐的可操作教學原則（Mayer 多媒體原則、Sweller 認知負荷、精熟學習、提取練習、自我效能、鷹架/對話式教學 EEF RCT…）；(3) 轉成可重現的拍片配方；(4) 多代理 workflow **撰寫＋對抗式審查**，要求引用真實、遮名可辨識、可被另一個 AI 重現、誠實標出單次影片邊界。

- 文獻彙整：[`teaching-theories/research/citations.md`](teaching-theories/research/citations.md)
- 同維度對照：[`teaching-theories/research/paradigms-overview.md`](teaching-theories/research/paradigms-overview.md)
- 取材方法：[`teaching-theories/research/README.md`](teaching-theories/research/README.md)

> ⚠️ 這些指南是把**公開的學習理論**轉成可操作的影片製作配方，目的是學習其教學設計、產出原創教學內容；不是學術百科，也不取代原始文獻。引用為短引用並標出處。

## License

MIT — 見 [LICENSE](LICENSE)。
