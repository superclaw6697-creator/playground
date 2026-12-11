# NVIDIA（NVDA）AI 供應鏈政策風險與觀察時間軸

**更新日期**：2026-12-11

> 整合 2026-11-27 的四段研究：NVDA 各區營收、民主黨晶片禁令、東南亞 AI 需求、德州資料中心暫停令，加上當週券商報告與富邦投信黃昭棠的看法。
> 12/09 更新：補 12/06–12/09 新發展（10-Q 寬限期最後一天、台股 12/7 跌 2,077 點、DOJ 起訴 Megaspeed 相關人士、眾院情報委員會 12/10 確認、彭博下修 Neocloud capex、Citi 降目標價、FOMC 與 AVGO 財報同日），新增第 0 節。
> 12/11 更新：補 12/9–12/11 新發展（10-Q 已於美東 12/9 交件、未重編但內控無效＋台灣單一客戶出貨「罰款合理可能且可能重大」、FY27 Q3 分區營收、FOMC 升息、12/10 美股與 12/11 台股大跌、Nscale 停工、黃仁勳 12/10 眾院情報委員會提出「保留所有權」新模式），新增第 0 節，原 12/09 版第 0 節改為 0-1；並查證一篇 Threads 貼文（作者 openbook_song，12/11）對「NV 出租晶片」的分析。
> 標示原則：**【事實】**＝有來源；**【推論】**＝自行判斷或自算，沒有官方數字。

---

## 一句話結論

**12/11 更新：10-Q 如期交件、營收未重編，「逾期申報」這個最壞情境已排除；但風險沒有消失，而是換成三件事：(1) 10-Q 明載台灣單一客戶出貨的出口管制罰款「合理可能且可能重大」、金額無法估計；(2) 國會（情報委員會）對黃仁勳仍不買單；(3) 升息＋Neocloud 融資壓力（Nscale 停工）讓 AI capex 疑慮從「2028」提前到現在。** 黃仁勳 12/10 提出的「對海外區域型雲端保留系統所有權」模式，短期是合規護城河、有助保住海外需求；但若擴大，NVDA 會從輕資產轉向替 Neocloud 扛資產與信用風險——這正是 Nscale 事件後市場最怕的方向（推論）。台股：AI 組裝短線仍受台灣出貨審查與 Neocloud 融資雙重壓力。

**12/09 更新：結論從「政策利空對 2027 營收影響有限、風險在 2028」改成「短線主風險已從政策面轉成公司治理與申報面」。** 美東 12/9 是 10-Q 寬限期最後一天（截至台灣 12/9 上午 EDGAR 仍未見 10-Q），且傳有董事不願倉促交件；能否如期交件、營收是否重分類，會決定 NVDA 與台灣 AI 組裝股短線是止跌還是再一段跌。中長期判斷不變：三項政策利空對 2027 營收影響有限，**2028 資料中心上線與 AI capex 放緩仍是主要風險**（彭博 12/7 把 Neocloud 2027–30 capex 下修約 41%，強化此判斷）。台股方面，**AI 組裝（尤其 Neocloud 曝險高者）短線受 NVDA 台灣出貨重審直接衝擊**，電力、散熱仍是較早反映上線時程的族群。

（12/06 版原結論：三項政策利空對 2027 年營收影響有限；真正風險在 2028 年；電力、散熱、機櫃會比 GPU 和伺服器組裝更早反映。）

---

## 0. 最新更新（12/09–12/11）

### 10-Q 與罰款風險
- 【事實】**NVDA 於美東 12/9 提交 FY27 Q3（截至 10/25）10-Q**，未逾期；CEO、CFO 結論揭露控制**無效**（因財報內控重大缺失），但重大缺失**未造成**過去或本季財報錯誤，沒有重編（SEC 10-Q）
- 【事實】10-Q 原文：持續審查「**涉及一家客戶的部分台灣管制產品出貨**」是否符合美國出口規定；若違規將自行申報，「潛在罰款與處分**合理可能（reasonably possible）且可能重大**」，因處於早期階段**無法估計損失區間**（SEC 10-Q Note 10）。未點名客戶與產品
- 【事實】10-Q 揭露股東集體訴訟：指控 2024/12/19–2026/11/12 期間就 Megaspeed 與黃仁勳的關係做出不實或遺漏陳述（SEC 10-Q）；風險因子新增失去黃仁勳擔任 CEO 的風險（Yahoo Finance 12/10）
- 【推論】「合理可能」在會計上代表未達「很可能（probable）」、所以不必提列；但「可能重大」＋「無法估計」＝未來任何一季都可能突然認列，是懸在頭上的尾端風險

### 司法與國會
- 【事實】**12/10 眾院情報委員會閉門機密聽證**（黃仁勳 10 天內第三次赴國會，約 2–3 小時）。黃仁勳為與 Megaspeed 前高層黃樂的關係及個人裝置資安疏失致歉，稱「沒有用 NVIDIA 這種公司領導人應有的方式保護裝置」（Thursday Times、Neoteo 引 AP／NPR）
- 【事實】議員反應負面：主席 Crawford 表示「失望」、民主黨首席 Himes 稱「巨大的反情報失敗」、Crenshaw 稱擔憂未減（Thursday Times 12/11）
- 【事實】**黃仁勳書面證詞提出「端到端合規商業模式」**：對海外**區域型雲端服務商**提供完整整合系統，NVDA 在**整個使用年限保留所有權**；定期實地查核、用 fleet intelligence 驗證每套系統位置、雲端商須向 NVDA 揭露終端用戶並取得必要的商務部許可；NVDA 與美國政府分享情報。黃稱「雲端商不能轉賣不屬於它的系統」，若早已實施可避免 Megaspeed 問題；**Vera Rubin 對區域型雲端只以此模式供應**（Axios 12/10、Bloomberg 12/10、Neoteo）。**未公布**：租金／付款方式、租期、哪些客戶算「區域型雲端」、首批客戶與時程
- 【事實】Fleet Intelligence 是 NVDA 既有服務（免費、主機端 agent 回傳 GPU 遙測、Vera Rubin／Blackwell 支援硬體認證）；NVDA 11/30 新聞稿已宣布**對非美國 Neocloud 強制要求使用**、可驗證產品身分與位置（NVIDIA 官方新聞稿 11/30、NVIDIA 開發者部落格）。外界報導其定位精度約同一般網路地理定位（延遲推算），NVDA 稱非後門、無 kill switch（Tom's Hardware、The Register）
- 【事實】司法部長 Blanche 12/6 上 NBC《Meet the Press》重申 DOJ 目前沒有 NVDA 或黃仁勳犯罪的證據、NVDA 是證人不是調查對象；但屬暫時性判斷，調查仍在進行（Let's Data Science、FourWeekMBA 轉述；原話「not the targets」未找到逐字出處）
- 【推論】保留所有權模式主要是給國會與商務部看的合規方案，國會 12/10 反應冷淡，代表不足以單獨化解立法風險；它處理的是「未來海外 Neocloud 轉運」，**不處理 10-Q 中已發生的台灣出貨罰款問題**

### 總經與市場
- 【事實】**FOMC 美東 12/9 升息 1 碼至 4.00–4.25%（12-0）**，點陣圖顯示 2027 年至少再升兩次（Fed 12/9 聲明、Central Banking）；12/10 公布 11 月 CPI 年增 3.7%、核心 2.9%，通膨黏著（Yahoo Finance 12/10）。→ 12/09 版「FOMC 12/9 美東」判斷正確；背景說法「12/10 升息」是台灣時間
- 【事實】**12/10 美股**：道瓊 −1,586.58 點（−3.13%）收 49,148.59；那斯達克 −3.03%；S&P 500 −2.91%；VIX 升逾 27% 至約 26（FinMind、Yahoo Finance、CEO Economy）
- 【事實】**NVDA 12/9 +2.28% 收 132.82（交 10-Q 當天反彈）→ 12/10 −5.46% 收 125.57**，跌破 11/20 低點 125.53（FinMind）
- 【事實】**Nscale 12/10 宣布西維吉尼亞 Monarch 園區「有序降速」，為處理專案融資暫停施工**；該園區原為 Anthropic 服務（約 450 億美元、6 年承諾，產能未如期交付可取消）；CoreWeave、Nebius 同步下跌；Rowan Digital 也暫停一個德州 300MW 案（Yahoo Finance 12/10）
- 【事實】**台股 12/11 收 36,814.39，跌 2,065.73 點（−5.31%）**，成交約 6,197 億；**外資賣超約 501.9 億**、投信賣超約 97.5 億（FinMind）。⚠️ 外傳「−5.61%」有誤，以 38,880.12 前收計算為 −5.31%
- 【推論】Nscale 停工是彭博 12/7 下修 Neocloud capex 的第一個實際案例；也讓「NVDA 若替 Neocloud 持有設備＝承擔信用風險」的疑慮變得具體

### 外部評論查證：Threads「NV 如果真的開始出租」（openbook_song，12/11）
- 貼文的事實部分（第三場聽證、Vera Rubin 起、海外區域型雲端、保留所有權、禁轉售、實地查核、Fleet Intelligence、揭露終端用戶、商務部許可、付款與租期未公布）與 Axios、Bloomberg、NVIDIA 11/30 新聞稿一致
- 「不包括 CSP、OEM、企業客戶」是作者推論，報導未明列排除對象；「NV 須自己出錢持有」是情境假設，NVDA 未說明出資方式（列入第 8 節）
- 【推論】貼文的框架（合規護城河 vs. 替客戶扛 capex）合理；補充兩點：①若租期接近整個使用年限，會計上較可能屬**銷售型租賃**，交付時即可認列大部分營收，所以「營收認列變慢」不一定成立，真正的落差在**現金流**；②貼文沒提到 12/10 議員反應冷淡、Nscale 融資停工、10-Q 台灣罰款風險——市場 12/10 用 NVDA −5.46% 回應，代表新模式短期沒被當成利多

---

## 0-1. 前次更新（12/06–12/09）

### 申報與治理
- 【事實】截至台灣 12/9 上午（美東 12/8 晚），SEC EDGAR 上 NVDA 最新申報仍是 12/4 的 NT 10-Q，**10-Q 尚未提交**；寬限期到美東 12/9（台灣 12/10 凌晨至上午）（SEC EDGAR submissions；i10x 12/9）
- 【事實】NT 10-Q 列出的重大缺失為「高層未樹立適當 tone at the top」與「高層未依規申報關係」兩項；過去財報未被認定錯誤、未申報 8-K Item 4.02（i10x）。⚠️ 另有分析稱是三項（filinginsights），數量說法不一
- 【事實】Semafor 引述知情人士（美東 12/7）：財務團隊趕在 12/9 前交件，但**有董事不願為趕期限倉促交件**；修改可能包括增加風險因素與內控揭露、**重新分類與 Megaspeed 有關的營收**；若逾期，9/28 宣布追加的 1,500 億美元庫藏股執行可能受限（Yahoo 奇摩轉載 12/8）
- 【事實】若逾期：Nasdaq 會發缺失通知，公司有 60 天提合規計畫，例外寬限最長到約 2027/6/7；12 個月內不能用簡式 S-3；債券契約違約最快要約 2027/3 下旬才可能觸發（i10x 分析）
- 【推論】如期交件且營收不重編＝最壞情境排除；若只做 Megaspeed 營收「重分類」而不改總營收，基本面衝擊有限，但會坐實新加坡／東南亞營收含轉運成分，加強第 3 節 B 類需求被砍的判斷

### 司法與國會
- 【事實】**DOJ 12/8 公布紐約南區追加起訴**：新增被告邵姓中國籍高管（經營飛彈、雷達零組件公司，在逃），被控為 Megaspeed 出資購買搭載 NVDA GPU 的伺服器並安排運往中國；同案 Liaw、Chang（美系伺服器廠、即美超微前員工）3 月已被控涉約 25 億美元轉運。罪名：違反出口管制改革法、走私、詐欺美國共謀（CNBC、DOJ 12/8）
- 【事實】NVDA 與美超微**都不是被告**；NVDA 表示配合政府調查（CNBC 12/8）。Megaspeed 被列入 NVDA「禁售名單」的時間：DOJ／商務部說 2025/6，NVDA 法務長 Teter 證詞說 2025/10（說法矛盾）
- 【事實】**眾院情報委員會閉門機密聽證確定為 12/10（美東週四）**：主席 Crawford 12/2 去函原要求 12/9，12/4 委員會官方新聞稿改定 12/10，且不打算解密（House Intel 官網 12/2、12/4）→ 12/06 版的日期矛盾已解決
- 【事實】參議員 Cruz 12/7 稱「修理黃仁勳的議員造成很大傷害」，川普 12/8 在 Truth Social 附和，稱 NVDA「是（曾經是！）世上最重要的公司」（Yahoo Finance 12/9）
- 【事實】司法部長 Blanche「黃仁勳復職無國安風險」的說法是 **11/24** 發表，不是本週新消息；當時未公布依據（magica／SCMP 等）
- 【推論】DOJ 起訴對象停在中間人＝NVDA「證人」定位暫時沒變；但起訴書細節（禁售時點、誰知情）會成為 12/10 聽證與國會立法的彈藥

### 股價與評等
- 【事實】NVDA 收盤：12/1 156.67 → 12/3 150.57 → 12/4 138.81（−7.8%）→ 12/7 130.87（−5.72%）→ 12/8 129.86（−0.77%）；一週約 −17%，接近 11/20 低點 125.53（FinMind）
- 【事實】12/7 費半跌約 4%（SOXX −4% 以上；經濟日報稱費半 −3.96%）（Yahoo Finance、Yahoo 奇摩）
- 【事實】Citi（Atif Malik）12/7 目標價 240→190、維持買進，理由：公司治理、財報延遲、出口限制，並下修 2028 營收與 EPS（oninvest、Defense World 12/8）。更早 HSBC 降持有、目標 170；Baird 降中立、目標 500→200（11 月）
- 【事實】**彭博行業研究 12/7 下修 Neocloud（CoreWeave、Nebius 等）2027–2030 capex**：1.27 兆→7,548 億美元（約 −41%），微軟、亞馬遜各下修約 11%、2%；理由為融資壓力、許可延誤、施工問題；2028 年 capex 成長大幅放緩（各家轉述 2028 成長率說法不一）（Longbridge、KuCoin 等轉述）
- 【事實】美股券商（MS，券商報告摘要 12/7）：硬體股 5 個月本益比壓縮 12 倍，已隱含 CY28 EPS −35%；SemiAnalysis：2028 AI 資料中心淨新增約 40GW，低於 2027 的 49GW（券商報告審視 12/8）

### 台股
- 【事實】**台股 12/7 收 38,886.28，跌 2,077.18 點（−5.07%）**，為史上第 4 大單日跌點；主因 NVDA 重新檢視台灣管制產品出貨；12/8 收 38,976.81（+90.53），成交萎縮至約 6,077 億（FinMind；Bloomberg、Yahoo 奇摩）
- 【事實】12/4–12/8 個股：台積電 2,260→2,140→2,130；鴻海 223→214→217；廣達 270→262→266.5；緯創 164→157→159；緯穎 1,550→1,440→1,505。台積電 ADR 12/7 −4.9% 至 340.80、12/8 337.64（FinMind）
- 【事實】國安基金 12/8 稱「沒有縮手」，但仍在護盤期間不說明動用金額；市場推估本波已動用近 2,000 億（其中台積電約 1,600 億），借款上限 2,000 億、另可向四大基金借 3,000 億（聯合報、風傳媒 12/8；金額為外界估計）
- 【事實】MS（券商報告摘要 12/7）：NVDA 要求台灣代工廠暫停出貨高階 AI 伺服器以重審 BIS 新規；Neocloud 曝險：和碩 50–55%、緯創 25–30%、技嘉 25–30%、仁寶／華碩 10–15%、鴻海／廣達 0–5%。群益估下游每季約 30–40 億美元營收遞延；台新把悲觀情境機率調升至 35%（券商報告審視 12/7、12/8）

---

## 1. NVDA 各區營收

⚠️ **統計口徑改變【事實】**：從 FY26 Q3 起，NVDA 依「直接客戶總部所在地」分區（舊制依帳單地址），所以新加坡不再單獨列出。「台灣」主要是鴻海、廣達、緯創這類組裝廠；NVDA 估計 FY26 台灣資料中心營收有 76% 的終端客戶在美國和歐洲。

### 年度（十億美元）

| 年度 | 總營收 | 美國 | 台灣 | 中國含香港 | 新加坡 | 其他 |
|---|---|---|---|---|---|---|
| FY25（2025/1，舊制帳單） | 130.5 | 61.3 | 20.6 | 17.1 | 23.7 | 7.9 |
| FY26（2026/1，新制總部） | 215.9 | 149.6（69%） | 42.3（20%） | 19.7（9%） | — | 4.3（2%） |

- 第三方以新制重算 FY25：美國多 16.2、中國多 7.9 → 新制下 FY25 的中國佔比約 19%，不是 13%（來源：FourWeekMBA）

### 季度（新制，十億美元）

| 季度 | 總營收 | 美國 | 台灣 | 中國含香港 | 其他 |
|---|---|---|---|---|---|
| FY27 Q1（2026/4） | 81.6 | 63.8 | 12.0 | 4.6（5.6%） | 1.3 |
| FY27 Q2（2026/7） | 96.2 | 60.1 | 27.0 | 7.9（8.2%） | 1.3 |
| FY27 Q3（2026/10） | 115.8 | 72.9（63%） | 30.3（26.2%） | 11.1（9.5%） | 1.6 |

- FY27 Q3 分區來自 12/9 10-Q【事實】：台灣前五大直接客戶占台灣營收 91%；美國列含一家「母公司受限制」的非前五大客戶；中國含香港 110.5 億（去年同期 29.7 億），前九月 234.8 億（SEC 10-Q）
- FY27 Q3（11/17 公布）：營收季增 20%、年增 103%，資料中心 107.6 創新高；H200 出貨中國 2.4，之後**已停止出貨**
- **FY27 Q4 財測 130 ±3%，完全不含中國資料中心營收**

---

## 2. 利空一：民主黨晶片禁令

### 【事實】
- 2026/11/3 期中選舉，**民主黨拿下參眾兩院**；第 120 屆國會 **2027/1/3 就職**，Jeffries 預定任議長
- Jeffries 11/9 表態支持把晶片出口限制寫進國防授權法（NDAA）最終版；國會目標年底前通過
- 參議院版 NDAA 已納入：
  - **Chip Security Act**：出口管制晶片必須做位置驗證，防止轉運（眾院外委會 2026/7 以 42-0 通過）
  - **AI Overwatch Act**：國會可以審查先進晶片出口許可
  - **MATCH Act**：要求盟友也停止賣半導體設備給中國
- **SAFE CHIPS Act**（Coons＋Ricketts）：2.5 年內禁止放寬對中國的 AI 晶片管制
- Warren 主張禁止 Blackwell 賣中國 2 年，並要求保留 NVDA 對中國出口的紀錄
- 三案合計約 120–129 位共同提案人，跨黨派

### 【推論】受影響地區
| 地區 | 影響 | 說明 |
|---|---|---|
| 🇨🇳 中國 | 直接、但大多已反映 | 資料中心已經停出貨、也不在財測內；剩下遊戲卡和 PC，每季約 2–5（自算） |
| 🇸🇬🇲🇾🇹🇭 東南亞 | 中等 | 位置驗證會擠掉轉運到中國的灰色需求（詳見第 3 節） |
| 🇦🇪🇸🇦 中東主權 AI | **最大不確定性** | Overwatch 讓國會可以卡大額授權；營收記在美國和台灣客戶名下，報表看不到 |
| 🇹🇼🇺🇸 台灣、美國 | 間接 | 營收不會直接減少，但如果中東、東南亞的終端需求被砍，台灣組裝廠訂單會跟著少 |

### 【推論】對總營收的影響
- 基本情境（中國歸零）：**−2~4%**，Q4 財測已經反映
- 悲觀情境（再加上中東、東南亞授權延遲）：**−5~10%**

---

## 3. 利空二：東南亞 AI 需求

### 【事實】
- **美國商務部新規則（11/16 公布、11/19 生效）**：不管在哪個國家，只要資料中心提供給中國、澳門或其他 D:5 國家總部企業的算力超過 1,200 萬 TPP，出貨就要先申請美國許可證，目的是封住中國公司在海外租算力、遠端使用的漏洞
- **Megaspeed 案**：透過新加坡和馬來西亞子公司 Speedmatrix（機房在柔佛 Sedenak 園區），讓至少 **75 億美元**的 NVDA 晶片流向中國企業（Fortune 11/11）；馬來西亞貿工部表示從未核准
- 馬來西亞資料中心股 MN Holdings、Critical Holdings 一天跌近 20%
- 美系業者沒有撤：**Google 11/4 宣布 2027–28 年在馬來西亞投資 150 億美元**；大馬券商 Kenanga 認為管制會改變熱潮的樣貌，不會讓它停下來
- 美國在東南亞只有 **1 位**出口管制官員（Atlantic Council）
- ⚠️ **暫停出貨（12/1 更新，已有第二個來源）**：《第一財經》引述業內人士（鉅亨 12/1 轉載），NVDA 已通知戴爾、超微等夥伴，**暫緩向泰國、馬來西亞、新加坡、印尼運送搭載先進 AI 晶片的伺服器，恢復時間未定**；NVDA 官方仍未證實。12/2 經濟日報 PMI 報導也直接寫「輝達要求夥伴停止出貨馬泰星印」，但未附來源、無 NVDA 回應（第三篇報導，仍屬未證實）。12/3 經濟日報轉述**日經**細節：已核准未出貨訂單須重新做貿易合規審查（常需 8 週以上）、客戶須經獨立會計師查核證明與陸企無關、部分供應商要求 100% 預付才排貨（第四個來源，首次有主流外媒；NVDA 仍未證實）
- 新規細節（同篇）：出口到印尼、馬來西亞、新加坡、泰國**及巴西**需逐案申請許可；向中企提供超過約 750 顆 H100 等級遠端算力的資料中心要取得許可，**已在提供的業務須在 90 天內補證**，否則斷供
- 衝擊已到資金端：柔佛一家有中資客戶的資料中心申請擴大貸款，部分貸款方以盡職調查為由延後審批；TikTok 泰國約 1,700 億人民幣的數位基礎建設案、阿里雲、華為雲、騰訊雲的泰國 AI 可用區都直接暴露在風險中

### 【推論】
- 東南亞需求分兩種：
  - **A 類**：美系雲端業者和當地業者自用 → 不受影響
  - **B 類**：機房出租給中國公司用（含轉運）→ 會被砍
- 規模估算：FY25 新加坡營收 237 億，新制重算後中國多出 79 億 → 約 1/3 跟中國客戶有關 → **B 類每年約 50–100 億美元，佔營收 2–5%**（自算）
- 執法人力有限，比較可能是 NVDA 自己保守、先暫停出貨；合規成本提高會讓東南亞建置放慢 1–2 季

---

## 4. 利空三：德州暫停新資料中心

### 【事實】
- 8/3：州長 Abbott 下令電網管理機構 ERCOT 稽核所有排隊接電的資料中心案，新案併網審查暫停
- 9/21：擴大到州環保局（TCEQ）的環評許可也暫停，稽核預計 **12 月中**完成（Texas Tribune、DLA Piper）
- 德州是全美成長最快的資料中心市場（MIT Tech Review 11/4）
- Stargate Abilene 已承諾的 1.2GW 照常進行；600MW 的擴建案 2026/3 已因融資問題取消（跟暫停令無關）
- ⚠️ **未證實**：11/16 TCEQ 已恢復審查（凍結期間卡住約 474GW 的申請）；民主黨籍州長當選人 Hinojosa 上任後可能再暫停（都只有小媒體報導）

### 【推論】
- 短期（1–2 季）影響小：已拿到許可的案子照常進行；NVDA 的瓶頸是 CoWoS 和電力，不是土地
- 中期（2027 下半年–2028）風險：德州新案延後 2–4 季，需求轉到新墨西哥、俄亥俄、威斯康辛、路易斯安那、賓州，但那些州的電網一樣緊 → **整體建置變慢，不是需求消失**
- NVDA 在出貨時認列營收，資料中心延後上線影響的是**下一批訂單的時間**；估計最多讓 2028 年成長率少個位數百分點

---

## 5. 對照：券商報告與市場觀點（2026-11 下旬）

- **黃昭棠（富邦投信）**：2027 年台股走「麥當勞行情」（M 型），不是 Nike 的勾型反彈。Q1 有約 4–5 兆元股利回流和外資回補，可能偏強；**Q2–Q3 要注意 AI 重複下單和砍單**；不要過度槓桿
- **券商報告審視（11/26–11/27）**：外資賣超收斂；目標價下修主要是倍數下調，EPS 沒變（評價修正，不是基本面轉差）
  - 目前首選：台光電 2383（信心高）、日月光投控 3711（中）、廣達 2382（中）
  - 觀察名單：長榮航太、健策、穎崴、台勝科、國巨、台達電、欣興、奇鋐
- 國外券商普遍點出「**2028 AI capex 疑慮**」，跟本報告的中期風險一致

---

## 6. 台股影響對照

| 族群 | 影響 | 理由（推論） |
|---|---|---|
| 伺服器組裝（鴻海、廣達、緯創、英業達） | **短線中–大**（12/09 由「小」上調），中期小 | 政策面仍主要出貨美系雲端；但 NVDA 重審台灣管制產品出貨＝組裝是直接受影響環節，重審期間營收遞延（群益估每季 30–40 億美元）。依 MS Neocloud 曝險，鴻海、廣達（0–5%）相對抗跌，緯創（25–30%）、和碩（50–55%）較敏感。12/7 鴻海 −4.0%、廣達 −3.0%、緯創 −4.3% |
| 供應東南亞二線資料中心、Neocloud 的伺服器廠（技嘉、華擎、麗臺；上游信驊） | 大 | 東南亞 B 類需求被砍。11/30 彭博在中國境內查到技嘉出廠的 GB300，技嘉澄清是合法出口給馬來西亞客戶的樣機、之後遭轉售，並承認很多客戶目前無法接單（錢線百分百 11/30） |
| 電力、散熱、機櫃（台達電、奇鋐、雙鴻、川湖） | 中，**會比 GPU 早反映** | 跟資料中心上線時程直接連動 |
| 重電、變壓器（華城、士電） | 可能受惠 | 自建電源、電網補強需求 |
| CCL、PCB、封測（台光電、日月光） | 小 | 跟 NVDA 出貨量連動，2027 年出貨能見度仍高 |
| 台積電（含 ADR） | 短線情緒，基本面小 | 出貨重審影響組裝、不影響晶圓投片（推論）；但為國安基金與外資提款主要標的，12/7 −5.3%、ADR −4.9% |
| 伺服器高價股（緯穎 6669） | 短線波動最大 | 12/7 −7.1%、12/8 +4.5%；事件落地前高 beta |
| 直接賣海外 Neocloud 的組裝廠（和碩、緯創、技嘉） | **12/11 新增：中期角色可能改變** | 若 NVDA 對海外區域型雲端改為「自己持有完整系統」，NVDA 變成這段需求的直接買方、ODM 變代工，議價權與客戶關係可能向 NVDA 集中；好處是信用風險從小型 Neocloud 轉到 NVDA（推論，細節未公布） |

---

## 7. ⏰ 觀察時間軸

| 時間 | 觀察什麼 | 看到什麼代表利多／利空 |
|---|---|---|
| **2026/11 底–12 月初** | NVDA FY27 Q3 10-Q 公布的分區營收 | 台灣、美國佔比持續升高＝需求集中在美系雲端業者（利多）；「其他」或台灣下滑＝東南亞或中東被砍 |
| ↳ **12/4 NT 10-Q（已證實，SEC）** | 美東 12/4 16:45 盤後申報延遲交 FY27 Q3 10-Q。原因：董事會 11/8 起由獨立董事委外調查黃仁勳與 Megaspeed 前高管關係、黃與 NVDA 員工關係、前全球業務 EVP Ajay Puri 與美超微前業務主管關係，並審查是否違反出口管制；認定財報內控**重大缺失**（高層未依規申報關係、tone at the top、檢舉專線案件未上呈）；12/3 經審計委員會決定，FY2026 10-K 的內控有效性結論與 **PwC 內控查核意見不應再被依賴**，FY2026 10-K 及前兩季 10-Q 的揭露控制結論亦同；另**重新檢視部分在台灣的管制產品出貨**是否合規及其會計影響，並因國會聽證重審揭露。過去財報未重編；預計於延長期內申報（自算：原期限 12/4＋5 個日曆天 ≈ 12/9）。NVDA 12/4 收 138.81（−7.8%，為申報前跌幅） | 延長期內交出且無營收調整＝最壞情境排除一部分；逾期未交、營收調整、台灣出貨被認定違規或高層再異動＝重大利空（罰款、出口許可、SEC 調查、指數/法人持股規範） |
| **12/1、12/3** | 黃仁勳國會作證（經濟日報 11/30、錢線百分百 11/27） | 國會要求加碼管制中東／東南亞＝第 2、3 節利空升高；只聚焦治理問題＝影響有限 |
| ↳ 12/1 結果 | 眾院閉門聽證近 12 小時；外委會主席 Mast 稱黃仁勳在國安相關問題上「刻意視而不見」、常答「不記得」（聯合報引 WSJ，12/2）。尚無具體法案進度 | 國會態度偏敵意＝第 2 節禁令風險升高；看 12/3 第二場是否出現具體管制要求 |
| ↳ 司法面 | DOJ 近 2–3 週對 NVDA 發出傳票，調查晶片走私中國（涉 Megaspeed、Supermicro 出貨流向）；NVDA 定位為「證人」而非調查對象，已表示配合（Reuters／NBC，12/2）。12/2 司法部長 Blanche 公開表示正調查多起非法晶片銷售，**輝達不是調查對象**、稱其「良好企業公民」（鉅亨 12/3）；同日 NVDA 法務長 Teter 赴眾院閉門簡報出口管制遵循。另加州檢察長 11/19 也發傳票（單一來源，待確認）。12/3 聽證後華倫（民主黨首席）稱將與參院銀行委員會同僚討論是否把黃仁勳**移送司法部**（指控對國會說謊，屬重罪），舒默稱「聽證只是開始」；截至 12/5 **仍無報導指 DOJ 已將 NVDA 或黃仁勳列為調查對象**（聯合報 12/5） | 若 NVDA 由證人轉為調查對象＝重大利空；配合調查、案件聚焦經銷商＝影響有限，但會強化國會管制東南亞轉運的理由 |
| ↳ 12/1 證詞細節 | 民主黨首席議員 Meeks：黃仁勳宣誓下承認「確實有部分晶片被轉運至中國」（未必是 NVDA 晶片），與過去「胡說八道」說法不同；稱從未與 FBI 接觸；承認定期刪簡訊；NVDA 捐款白宮宴會廳時點接近 H200 輸中放行，Meeks 表示將調查。眾院將於數日內公布逐字稿（聯合報 12/3）。**12/4 逐字稿公布（253 頁）**：答「不記得」138 次、「不知道」122 次；首度承認最晚今年初已知晶片轉運證據，稱軍事用途是「我的盲點」；稱從未收到政府對黃樂的反情報警示；每年與川普通話數次，盧特尼克是其在政府的兩位主要聯絡人之一（聯合報 12/6）。NVDA 另表示正檢視黃仁勳與法務長 Teter 的國會證詞是否需要調整揭露（聯合報 12/6） | 逐字稿若有新事證＝國會立法動能升高；政治獻金議題擴大＝監管風險不只出口管制 |
| **12/3（台灣 12/3 23:00）** | 參院銀行委員會公開聽證（直播） | 看是否提出具體法案：東南亞／中東出口許可、遠端算力管制 |
| ↳ 12/3 書面證詞 | 說法比 12/1 退一步：Megaspeed 從「據我所知未轉運」改為晶片「可能遭轉運」、NVDA 配合調查；黃樂洩密從「我不認為曾提供」改為「我從未提供」（聯合報 12/4）。**聽證結果、委員會後續處置尚無報導** | 參院若據此推動東南亞轉運國許可制＝第 3 節風險升高；只停在個人治理問題＝影響有限 |
| ↳ 12/3 結果 | 作證約 3 小時。黃仁勳稱「我確實相信有搭載我們晶片的電腦正在被走私」；承認與黃樂（Megaspeed 高層）婚外情自 2024 持續至 2026 年初；稱 Megaspeed 人員曾阻止 NVDA 查看未拆封設備箱。書面證詞：NVDA 新設法遵長、全球情報副總裁、董事會層級國安與出口管制監督委員會。華倫指川普持有約 1,100–5,500 萬美元 NVDA 股票（路透查申報）、盧特尼克家族亦持股，黃仁勳稱不知情。共和黨 Britt 質疑對中賣舊款晶片（nana說美股）。聽證後：舒默稱不能信他說實話；彭斯稱他「當時就該走」；川普對紐時稱聽證「可能讓他們改變看法」。NVDA 12/3 收 150.57 美元（−0.76%）（鉅亨 12/4 多篇）。尚未見具體法案 | 兩黨都質疑＝第 2 節禁令風險未消；但川普持股、力挺＝行政部門短期內不太會加嚴；NVDA 自設合規架構，可能成為國會立法的參考範本 |
| ↳ 12/4 川普態度 | 台股盤中傳出「川普挺黃態度鬆動」（若後續調查太嚴重可能轉向），台指期一路走低；NVDA 盤後跌逾 4%、12/4 盤前約 −5%（群益晚安）。群益晚安未提此傳聞，另稱聽證中共和黨議員指 NVDA 新加坡區營收兩年由 20 億增至 230 億美元、Megaspeed 上海資料中心查到 Blackwell。錢線百分百來賓明翰認為期貨跌幅僅 2–3 成因此、7–8 成是獲利了結（錢線百分百 12/4，未指明消息來源，待新聞確認）；同節目中集明翰稱壓垮期貨的「最後一根稻草」是川普突然說「我不太支持」（未明講對象）。經濟日報 12/6 相關新聞標題〈態度鬆動？川普稱共和黨人儘管查黃仁勳與輝達 自己可能撤回支持〉（僅見標題，未讀全文）；同日另有標題〈川普：沒看到黃仁勳有任何犯罪行為〉，訊號仍矛盾 | 川普若撤回支持＝本報告「行政部門短期不加嚴」的前提失效，CEO 去留風險再起；若只是傳聞、週末翻轉＝短線雜音 |
| ↳ 職位異動（已證實） | 11/12 因與黃樂婚外情曝光辭去 CEO，11/23 復職；董事會稱依美國政府意見，復職不構成國安風險；川普承認曾直接與董事會溝通、力促回任；復職當天 NVDA 漲約 31.5%（鉅亨 12/4）。參議員 Ricketts（芮基茲）主張傳喚 NVDA 董事作證；黃仁勳稱在董事會開會前就已提出辭呈（聯合報 12/4）。12/4 川普首訪台積電鳳凰城廠，黃仁勳缺席、改派團隊（聯合報標題）。nana說美股 12/4：參院銀行委員會主席 Tim Scott 已與華倫達成共識，考慮傳喚 NVDA 全體董事作證；Scott 致函要求提供文件、通信、董事會紀錄並暫停自動刪除、12/10 前書面確認；Polymarket 顯示黃仁勳 2027 年底前再次卸任機率約 41%（YouTube 轉述，待確認）。路透引述消息人士：壓力已轉向讓黃仁勳在調查結束前復職的董事會，黃恐難續任執行長；參議員 Hagerty（共和黨）稱 NVDA 董事會治理「我會打 F」；法遵主管部分業務直接向黃仁勳報告引發爭議（經濟日報 12/6）。NT 10-Q 另揭露前業務主管 Puri 與黃同為獨立調查對象；FY27 Q3 台灣總部客戶營收約 303 億美元、占 26.2%（經濟日報 12/6） | 公司治理與 CEO 去留成為新風險；川普介入人事＝政治連結深，政權或民意轉向時反噬風險大 |
| ↳ 政治獻金 | 群益早安 12/4：NVDA 捐 2,500 萬美元給白宮宴會廳後，H200 對中銷售許可獲批，政府分成由五成調為 25%（YouTube 轉述，金額與分成待確認） | 若國會坐實「捐款換許可」＝H200 對中許可可能被撤，中國營收再歸零 |
| **12/4** | 台積電亞利桑那擴建動土（川普預計出席） | 有沒有宣布新的美國產能或關稅豁免 |
| ↳ **12/7 結果（已證實）** | NVDA −5.72% 收 130.87；台股 −2,077 點（−5.07%）收 38,886；費半約 −4%；彭博下修 Neocloud capex 約 41%；Citi 目標價 240→190 | 治理＋申報＋capex 疑慮三重疊加 |
| ↳ **12/8 結果（已證實）** | DOJ 追加起訴 Megaspeed 相關 3 人（NVDA 非被告）；NVDA −0.77% 收 129.86；台股 +90 點量縮；川普附和 Cruz 挺 NVDA | 跌勢放緩但未止跌，市場等 10-Q |
| ↳ **12/9 結果（已證實，SEC）** | 10-Q 如期交件；未重編；揭露控制無效；台灣單一客戶出貨罰款「合理可能且可能重大」；NVDA +2.28% | 逾期情境排除；罰款金額成新的不確定性 |
| **12/9（美東）＝台灣 12/10 凌晨至上午** | **NVDA 10-Q 寬限期最後一天** | 如期交件、總營收不變＝最大不確定性解除，AI 組裝股可望反彈；營收重分類（Megaspeed）＝坐實東南亞轉運；逾期／再延＝Nasdaq 缺失通知、庫藏股受限、再一波賣壓 |
| **12/9 美東 14:00（台灣 12/10 03:00）** | FOMC 利率決議（CME FedWatch 12/3–12/4：升息 1 碼機率約 93–95%） | 升息＋點陣圖偏鷹＝高本益比 AI 股評價再壓縮；升息但暗示暫停＝利空出盡 |
| **12/9 美東盤後（台灣 12/10 上午）** | **Broadcom（AVGO）FY26 Q4 財報**（共識營收約 348.6 億美元、EPS 約 3.82） | ASIC／AI 網通指引上修＝AI capex 需求仍在（反駁彭博下修）；指引保守＝2028 capex 放緩疑慮擴大 |
| **12/10（美東週四，已確認）** | 眾院情報委員會機密聽證（House Intel 官網 12/4 新聞稿確定 12/10，原 12/9 要求已改；不打算解密）。以下為 12/06 版紀錄：12/1 缺席的**眾院情報委員會**約談黃仁勳：鉅亨 12/5 稱主席克勞福德 12/4 宣布黃已同意 **12/10** 出席機密聽證；聯合報 12/5 則稱克勞福德 12/3 致函要求 12/9 出席（日期兩說，以較晚且「已同意」的 12/10 為主；群益晚安 12/4 稱 12/9；與聯合報標題〈黃仁勳國會作證前夕生變！眾議院情報委員會退出〉吻合），錢線百分百稱因涉國安機密改閉門（新聞未見，待確認）；參院共和黨籍主席要求黃仁勳交出相關檔案紀錄，NVDA 被要求 12/10 前確認保存所有文件（錢線百分百、群益晚安）；國會 2027 年前可能約談更多董事 | 看董事會是否被傳喚、CEO 去留 |
| ↳ **12/10 結果（已證實）** | 黃仁勳情報委員會閉門聽證、致歉；提出海外區域型雲端「保留所有權」模式（Vera Rubin 起）；議員仍不滿意。CPI 年增 3.7%；Nscale 停工；道瓊 −1,586 點、NVDA −5.46% 收 125.57；台股 12/11 −2,066 點、外資賣超約 502 億 | 合規方案未獲國會買單＋升息＋Neocloud 融資壓力三重疊加 |
| **12/10** | 參院銀行委員會要求 NVDA 確認文件保存期限；美國 CPI | 文件交付不完整＝傳喚全體董事機率升高 |
| **12/17** | 商務部長盧特尼克赴參院銀行委員會**閉門**作證（宣誓、製作逐字紀錄），主題為 NVDA 晶片轉運中國（鉅亨 12/3 已證實） | 商務部若宣布加嚴轉運國許可＝第 3 節東南亞需求風險升高 |
| **12/15** | Anthropic 約 3.03 億股（約 21% 流通股）解禁（Yahoo Finance 12/10） | AI 資產賣壓與估值情緒指標 |
| **12 月–2027 Q1** | 「保留所有權」模式的細節：誰出資（NVDA 自有資產負債表或第三方）、租期、付款方式、最低付款／保證用量、哪些客戶適用、會計處理（銷售型租賃可交付時認列；營業租賃則分年認列） | 第三方出資＋只限少數高風險客戶＝合規利多、財務影響小；NVDA 自己出資且範圍擴大＝資產變重、自由現金流與 ROIC 下滑（利空） |
| **持續** | 10-Q 台灣出貨案的自行申報與罰款金額 | 金額可估並提列＝不確定性落地；擴大到其他客戶或認定故意＝重大利空 |
| **12 月** | NVDA 有沒有正式證實暫停東南亞出貨（業內消息已有兩個來源）；美國商務部新規則的執行細節 | 有證實＝B 類需求提前歸零；Google、微軟東南亞案照常進行＝A 類需求還在 |
| **12 月中** | ERCOT 對德州資料中心的稽核結果 | 只提高門檻＝影響小；大量剔除排隊案＝2028 德州上線量下修 |
| **12 月（年底前）** | NDAA 最終條文有沒有保留 Chip Security、Overwatch、MATCH | 全部保留＝中東授權風險升高；被拿掉＝利空解除一半 |
| **2027/1/3** | 新國會就職，民主黨的第一波晶片法案 | 有沒有提出比 NDAA 更嚴的中東或盟國管制 |
| **2027/1** | 游庭皓 12/4 稱四項安全相關法案將於明年 1 月陸續通過、新一輪管制將至；另稱馬來西亞、印尼叢集採購逾 10 萬顆 NVDA 晶片、約 3–5% 流向中國買家，泰國有 25 億美元伺服器轉運案（YouTube 單一來源，待確認） | 法案若含東南亞許可制或晶片位置追蹤＝第 3 節 B 類需求加速歸零 |
| **2027/1 中旬** | 德州州長 Hinojosa 上任後的第一份行政命令 | 有發布新的資料中心暫停令＝德州延後的風險確定 |
| **2027 Q1** | 股利回流、外資回補（黃昭棠）；Vera Rubin 開始放量；台光電、廣達的催化劑 | 外資連續買超＋Rubin 出貨順利＝Q1 偏強的劇本成立 |
| **2027 年 2 月中**（自算：新規生效後 90 天） | 已在對中企提供遠端算力的東南亞資料中心補證期限到期 | 大量業者拿不到許可＝B 類需求正式歸零 |
| **2027/2 下旬** | NVDA FY27 Q4 財報（財測 130）和 FY28 Q1 財測 | 超過 130 且財測持續季增＝三項利空都被吸收 |
| **2027/3** | NVDA GTC：Rubin、Rubin Ultra 的時程 | 時程延後＝供應鏈拉貨遞延 |
| **2027/4 下旬、7 月下旬** | 微軟、Google、亞馬遜、Meta 財報的資本支出指引，特別是 2028 年的說法 | 2028 capex 有指引而且成長＝中期風險解除；出現「放緩」或「消化」＝黃昭棠提醒的 Q2–Q3 砍單風險 |
| **2027 Q2–Q3** | 重複下單、砍單訊號：伺服器廠月營收、CoWoS 產能利用率 | 月營收連續下滑＝M 型的第一個高點出現 |
| **持續** | 電力和散熱族群的月營收、訂單 | 比 GPU 早反映資料中心延後上線 |

---

## 8. 未能驗證清單

- 已解決：FY27 Q3 分區營收（10-Q 12/9 已提交，見第 1 節）
- **台灣出貨案的客戶是誰、罰款金額**：10-Q 未點名、無法估計
- **「保留所有權」模式細節**：付款方式、租期、出資方、「區域型雲端」的定義與適用客戶都未公布
- **Threads 貼文（openbook_song，12/11）的說法，未能查證**：①「不包括 CSP、OEM 與企業客戶」——報導只說適用區域型雲端，沒有明確列出排除對象，屬作者推論；②NVDA 須先自行支付系統成本、再分年回收——NVDA 未說明出資方式，屬情境假設；③營收認列變慢、自由現金流落後——取決於合約屬銷售型或營業租賃，目前無資料
- **黃仁勳基本薪資降至 1 美元**：僅 Thursday Times 單一來源
- **Blanche 12/6「they're not the targets」原話**：只找到轉述，未找到逐字稿
- **重大缺失數量**：NT 10-Q 解讀有「兩項」（i10x）與「三項」（filinginsights）兩說
- **董事想再延、Megaspeed 營收重分類**：僅 Semafor 引述知情人士，NVDA 拒評
- **Megaspeed 進禁售名單時間**：DOJ／商務部稱 2025/6，NVDA 法務長證詞稱 2025/10
- **國安基金動用金額**（近 2,000 億）：外界估計，官方未公布
- **彭博下修後的 2028 capex 成長率**：轉述有「低個位數」「高個位數」「約 10%」不同說法；41% 為 Neocloud 範圍，不是全體 AI capex
- **FOMC 日期**：12/06 版寫 12/10，實為美東 12/8–12/9（決議台灣 12/10 凌晨），已更正；決議結果待確認
- **Polymarket 黃仁勳卸任機率**：未找到 12 月最新報價，12/06 版的 41% 仍為 YouTube 轉述
- 已解決：眾院情報委員會聽證日期（12/9 vs 12/10）→ 官方確認 12/10
- NVDA 暫停東南亞出貨：已有四個媒體來源（pasqualepillitteri、第一財經／鉅亨、經濟日報 PMI 報導、日經／經濟日報 12/3），但都引述業內人士，NVDA 官方未證實
- 德州 11/16 解凍、Hinojosa 再暫停：只有小媒體報導，沒有州政府的原始公告
- 中東主權 AI 對 NVDA 的營收：公司沒有揭露，影響幅度是推論
- 東南亞 B 類需求規模、各情境營收影響：都是自算

---

## 參考來源

- [NVIDIA 10-Q（2026/4 季）— SEC](https://www.sec.gov/Archives/edgar/data/0001045810/000104581026000052/nvda-20260426.htm)
- [NVIDIA 10-K FY2026 — SEC](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000021/nvda-20260125.htm)
- [NVIDIA Q3 FY2027 CFO Commentary — MarketScreener](https://www.marketscreener.com/news/nvidia-third-quarter-2027-cfo-commentary-ce785edcdc81f420)
- [Nvidia Stops Shipping H200 Chips to China — Memeburn](https://memeburn.com/nvidia-stops-shipping-h200-chips-to-china/)
- [Nvidia Recount: Singapore Gone — FourWeekMBA](https://fourweekmba.com/ai-nvidia-recount-singapore-gone-us-16-2b-china-7-9b/)
- [Where Nvidia's $42B of Taiwan Revenue Really Ends Up — FourWeekMBA](https://fourweekmba.com/ai-where-nvidias-42b-of-taiwan-revenue-really-ends-up/)
- [Calls for Nvidia probes, new chip export limits intensify — Roll Call 11/12](https://rollcall.com/2026/11/12/calls-for-nvidia-probes-new-chip-export-limits-intensify/)
- [US lawmakers push for tougher China export controls in defense bill — Korea Times 11/11](https://www.koreatimes.co.kr/world/20261111/us-lawmakers-push-for-tougher-china-export-controls-in-defense-bill-amid-nvidia-scrutiny)
- [Congress Eyes Defense Bill to Curb AI Chip Exports — Winbuzzer 11/27](https://winbuzzer.com/2026/11/27/congress-eyes-defense-bill-to-curb-ai-chip-exports-to-china-xcxwbn/)
- [Senators unveil bill to prevent easing of curbs — MarketScreener](https://uk.marketscreener.com/news/us-senators-unveil-bill-to-prevent-easing-of-curbs-on-nvidia-chip-sales-to-china-ce7d51dcd98af625)
- [Democratic Party gains US House majority — Al Jazeera 11/4](https://www.aljazeera.com/news/2026/11/4/democratic-party-gains-us-house-majority-in-2026-midterm-elections)
- [Megaspeed moved $7.5B of Nvidia chips — Fortune 11/11](https://fortune.com/2026/11/11/megaspeed-nvidia-chips-china-singapore-malaysia/)
- [US Tightens AI Chip Controls, Southeast Asia Under Pressure — ExpatGo 11/22](https://www.expatgo.com/2026/11/22/the-nvidia-fallout-us-tightens-ai-chip-controls-putting-southeast-asias-data-centre-boom-under-pressure/)
- [US chip curbs turn Southeast Asia's AI boom into a compliance test — International Finance](https://internationalfinance.com/technology/nvidia-fallout-us-chip-curbs-turn-southeast-asias-ai-boom-into-a-compliance-test/)
- [輝達暫緩東南亞四國出貨 AI 伺服器（第一財經）— 鉅亨 12/1](https://news.cnyes.com/news/id/6676216)
- [黃仁勳改口承認知道晶片流向大陸 — 聯合報 12/3](https://udn.com/news/story/125066/9916724)
- [DOJ 稱輝達非調查對象、盧特尼克 12/17 閉門作證 — 鉅亨 12/3](https://news.cnyes.com/news/id/6678765)
- [日經：輝達東南亞出貨暫停細節 — 經濟日報 12/3](https://money.udn.com/money/story/5612/9916602)
- [眾院閉門詢問 12 小時 — 經濟日報 12/3](https://money.udn.com/money/story/5599/9916707)
- [眾院 12/1 逐字稿公布：138 次不記得 — 聯合報 12/6](https://udn.com/news/story/125066/9922672)
- [NVDA 延後 10-Q、重新評估台灣出貨、檢視國會證詞 — 聯合報 12/6](https://udn.com/news/story/125066/9922589)
- [路透：黃仁勳恐難續任、Hagerty 打 F、台灣客戶占 26.2% — 經濟日報 12/6](https://money.udn.com/money/story/5612/9922634)
- [董事會：高階管理層未能以身作則 — 經濟日報 12/6](https://money.udn.com/money/story/123398/9922574)
- [黃仁勳參院書面證詞改口 — 聯合報 12/4](https://udn.com/news/story/125066/9919154)
- [提及短暫卸任又復職 — 聯合報 12/4](https://udn.com/news/story/123006/9917006)
- nana說美股〈肉爛在鍋裡！〉2026.12.03 影片（參院聽證過程）
- 財女珍妮〈AI加密警報？下波飆股啟動〉2026.12.04 影片
- 群益早安〈比特幣被破解？黃仁勳出席參院聽證〉2026.12.04 影片（聽證細節、離職原因、12/9 閉門聽證）
- 游庭皓〈老黃闖關 美股脫險了？〉2026.12.04 影片（1 月法案、東南亞流向中國比例）
- [黃仁勳參院聽證：教訓銘記一輩子、董事傳喚 — 聯合報 12/4](https://udn.com/news/story/12806/9919383)
- [NVDA Form 12b-25（NT 10-Q）— SEC EDGAR 12/4](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000095/q3fy27nt10-q.htm)
- nana說美股〈週末去送外賣壓壓驚！〉2026.12.04 影片（全體董事傳喚、Polymarket 41%）
- 盤中速解讀 20261204 影片（10-Q 延遲風險、分區營收認列）
- 群益晚安 20261204 影片（情報委員會 12/9、新加坡營收、文件要求）
- 錢線百分百 20261204 完整版（上集）影片（川普態度鬆動傳聞、12/9 閉門、12/10 文件保存）
- [參院聽證：相信晶片正被走私 — 鉅亨 12/4](https://news.cnyes.com/news/id/6679783)
- [婚外情、Megaspeed 阻查設備 — 鉅亨 12/4](https://news.cnyes.com/news/id/6679902)
- [書面證詞、離職與復職、川普持股 — 鉅亨 12/4](https://news.cnyes.com/news/id/6679903)
- [聽證後各方反應 — 鉅亨 12/4](https://news.cnyes.com/news/id/6679932)
- [參院聽證遭圍剿、華倫擬移送司法部 — 聯合報 12/5](https://udn.com/news/story/125066/9921225)
- [眾院情報委員會要求出席 — 聯合報 12/5](https://udn.com/news/story/125066/9921203)
- [美股盤後：NVDA 跌 7.81%、情報委員會 12/10 — 鉅亨 12/5](https://news.cnyes.com/news/id/6681281)
- [NT 10-Q 延後申報 — 鉅亨 12/5](https://news.cnyes.com/news/id/6681285)
- [RealClearPolitics 參院聽證直播頁（含時間軸）](https://www.realclearpolitics.com/technology/video/watch-live-nvidia-ceo-jensen-huang-testifies-before-senate-banking-committee-on-us-export-controls-2026-12-03)
- [DOJ 對輝達發出晶片走私調查傳票（NVDA 為證人）— NBC News](https://www.nbcnews.com/business/corporations/justice-huang-nvidia-subpoenas-megaspeed-rcna612280)
- [DOJ sends subpoenas to Nvidia (Reuters via The Standard)](https://www.thestandard.com.hk/world/article/350307/US-DOJ-sends-subpoenas-to-Nvidia-for-help-in-chip-smuggling-probes-source-says)
- [黃仁勳閉門聽證近 12 小時、Mast 批「刻意視而不見」— 經濟日報 12/2](https://money.udn.com/money/story/5599/9914789)
- [11 月 PMI 報導（提及輝達停止東南亞出貨）— 經濟日報 12/2](https://money.udn.com/money/story/10869/9914157)
- [Asia's chip smuggling fears — bne IntelliNews](https://www.intellinews.com/asia-s-chip-smuggling-fears-put-malaysia-thailand-and-singapore-in-the-us-firing-line-486548/)
- [Chip Security Act and trusted trade — Atlantic Council](https://www.atlanticcouncil.org/blogs/geotech-cues/how-the-chip-security-act-could-usher-in-an-era-of-trusted-trade-with-us-partners/)
- [Texas pauses environmental permit approval for data centers — Texas Tribune 9/21](https://www.texastribune.org/2026/09/21/texas-data-center-moratorium-water-energy/)
- [New Texas data center projects frozen until state audits them — Texas Tribune 8/3](https://www.texastribune.org/2026/08/03/texas-data-center-project-audit-greg-abbott/)
- [Abbott expands data center permitting pause — DLA Piper](https://www.dlapiper.com/en-us/insights/publications/2026/09/governor-abbott-expands-data-center-permitting-pause)
- [Texas was the new epicenter of the AI data center buildout — MIT Tech Review 11/4](https://technologyreview.com/2026/11/04/1148043/texas-was-the-new-epicenter-of-the-ai-data-center-buildout-that-might-be-kaput)
- [Texas Lifts Data Center Freeze（未證實）— TechNewsReel](https://technewsreel.com/semiconductors-and-chips/texas-lifts-data-center-freeze-as-governor-elect-hinojosa-prepares-new-pause)
- [Oracle and OpenAI scrap 600MW Abilene expansion — Tom's Hardware](https://www.tomshardware.com/tech-industry/oracle-and-openai-scrap-planned-600mw-abilene-expansion)
- [NVDA 最新申報清單 — SEC EDGAR submissions](https://data.sec.gov/submissions/CIK0001045810.json)
- [Analysis: Nvidia Material Weakness and Late 10-Q: What December 9 Decides — i10x](https://i10x.ai/news/analysis-nvidia-material-weakness-late-10-q-december-9)
- [NVIDIA's Late 10-Q: What the NT 10-Q Tells Investors — Filing Insights](https://filinginsights.substack.com/p/nvidias-late-10-q-what-the-sec-form)
- [Nvidia discloses material weaknesses, delays 10-Q — Yahoo Finance](https://finance.yahoo.com/markets/stocks/articles/nvidia-discloses-material-weaknesses-delays-210642527.html)
- [輝達董事傳想再延 季報週三到期（引 Semafor）— Yahoo 奇摩 12/8](https://tw.news.yahoo.com/%E8%BC%9D%E9%81%94%E8%91%A3%E4%BA%8B%E5%82%B3%E6%83%B3%E5%86%8D%E5%BB%B6-%E5%AD%A3%E5%A0%B1%E9%80%B1%E4%B8%89%E5%88%B0%E6%9C%9F-123000913.html)
- [Three Defendants Charged in Superseding Indictment — DOJ SDNY 12/8](https://www.justice.gov/usao-sdny/pr/three-defendants-charged-superseding-indictment-conspiring-divert-us-technology-china)
- [Chinese CEO charged with conspiracy to divert Nvidia tech to China — CNBC 12/8](https://www.cnbc.com/2026/12/08/nvidia-china-chips-ceo-doj.html)
- [US charges 3 men with diverting Nvidia GPUs to Megaspeed — TechCrunch 12/8](https://techcrunch.com/2026/12/08/us-charges-three-men-with-diverting-nvidia-gpus-to-sell-to-megaspeed/)
- [Crawford Requests Jensen Huang Appear for Classified Hearing — House Intel 12/2](https://intelligence.house.gov/2026/12/02/crawford-requests-nvidias-jensen-huang-appear-for-classified-hearing-before-house-intel-committee/)
- [Jensen Huang Set to Appear for Classified Hearing on December 10 — House Intel 12/4](https://intelligence.house.gov/2026/12/04/nvidias-jensen-huang-set-to-appear-for-classified-hearing-before-house-intel-committee-on-december-10/)
- [Nvidia stock posts 5th day of losses as Trump defends company — Yahoo Finance 12/9](https://finance.yahoo.com/markets/article/nvidia-stock-poised-to-snap-4-day-losing-streak-as-trump-defends-company-chip-sector-rises-133924753.html)
- [Nvidia hovers near its yearly low as filing delay and smuggling charges weigh — Journal Arta 12/9](https://journalarta.com/en/2026/12/09/nvidia-hovers-near-its-yearly-low-as-filing-delay-and-china-smuggling-charges-weigh/)
- [Citi Lowers Nvidia's Price Target by 20% — oninvest](https://en.oninvest.com/article/management-is-more-important-than-fundamental-data-citi-lowers-nvidia-s-price-target-by-20)
- [NVIDIA Price Target Cut to $190 by Citigroup — Defense World 12/8](https://www.defenseworld.net/2026/12/08/nvidia-nasdaqnvda-price-target-cut-to-190-00-by-analysts-at-citigroup.html)
- [HSBC Just Downgraded Nvidia and Cut Its Target to $170 — Yahoo Finance](https://finance.yahoo.com/markets/stocks/articles/hsbc-just-downgraded-nvidia-cut-170353729.html)
- [Bloomberg slashes AI cloud capex forecast by 40% — Longbridge](https://longbridge.com/en/news/307937793)
- [Bloomberg Research Reduces CapEx Forecast for AI Cloud Providers by 40% — KuCoin](https://www.kucoin.com/news/flash/bloomberg-research-cuts-ai-cloud-providers-capex-forecast-by-40)
- [Taiwan Stocks Tumble 5% as Nvidia Reviews Chip Shipments — Bloomberg 12/7](https://www.bloomberg.com/news/articles/2026-12-07/taiwan-stocks-tumble-5-as-nvidia-reviews-chip-shipments)
- [國安基金銀彈卡關！台股終場暴跌2077點 — Yahoo 奇摩](https://tw.news.yahoo.com/%E5%9C%8B%E5%AE%89%E5%9F%BA%E9%87%91%E9%8A%80%E5%BD%88%E5%8D%A1%E9%97%9C-%E5%8F%B0%E8%82%A1%E7%B5%82%E5%A0%B4%E6%9A%B4%E8%B7%8C2077%E9%BB%9E-061020593.html)
- [國安基金已砸近2000億？官方澄清絕無縮手 — 聯合報 12/8](https://udn.com/news/story/12806/9926916)
- [12月8日盤前／輝達內控議題干擾台股 — 經濟日報](https://money.udn.com/money/story/5607/9926276)
- [台股量縮千點震盪收 38,976 點 — Yahoo 奇摩 12/8](https://tw.news.yahoo.com/%E5%8F%B0%E8%82%A1%E9%87%8F%E7%B8%AE%E5%8D%83%E9%BB%9E%E9%9C%87%E7%9B%AA%E6%94%B638-976-%E9%BB%9E-%E6%88%90%E4%BA%A4%E9%87%91%E9%A1%8D%E8%90%8E%E7%B8%AE%E8%87%B36087%E5%84%84-095204305.html)
- [Broadcom and Adobe Earnings 9 December 2026 — Admiral Markets](https://admiralmarkets.com/analytics/traders-blog/broadcom-adobe-earnings-9-december-2026-ai-test)
- [A 94.6% hike probability sets the stage for the Fed — CME Group 12/4](https://www.cmegroup.com/videos/2026/12/04/a-94-6-hike-probability-sets-the-stage-for-the-fed-and-cpi-12-.html)
- [Blanche defends Huang security review — magica](https://magica.com/news/blanche-nvidia-huang-security-assessment-trump-return)
- [NVIDIA 10-Q（FY27 Q3，2026/10/25 季）— SEC 12/9](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000101/nvda-20261025.htm)
- [Nvidia (NVDA) Says It Will Control Where Chips Are Used, Keep Ownership — Bloomberg 12/10](https://www.bloomberg.com/news/articles/2026-12-10/nvidia-says-it-will-control-where-chips-are-used-keep-ownership)
- [Nvidia CEO Jensen Huang unveils new chip security measures in Congress — Axios 12/10](https://www.axios.com/2026/12/10/nvidia-jensen-huang-congress-chip-diversion)
- [Jensen Huang unveils sweeping plan to combat Nvidia chip diversion（Axios 轉載）— Yahoo](https://www.yahoo.com/news/politics/articles/jensen-huang-unveils-sweeping-plan-191701014.html)
- [Nvidia to keep ownership of some AI systems, Huang says — The Thursday Times 12/11](https://thursdaytimes.com/2026/12/11/news/international/nvidia-keep-ownership-ai-systems-huang-house-intelligence-hearing/)
- [At Nvidia hearing, Huang outlines proposed Vera Rubin ownership plan — Neoteo](https://www.neoteo.com/en/at-nvidia-hearing-huang-outlines-proposed-vera-rubin-ownership-plan)
- [NVIDIA Announces Expanded National Security and Export Controls Compliance Programs — NVIDIA 11/30](https://nvidianews.nvidia.com/news/nvidia-announces-expanded-national-security-and-export-controls-compliance-programs)
- [Introducing NVIDIA Fleet Intelligence — NVIDIA Developer Blog](https://developer.nvidia.com/blog/introducing-nvidia-fleet-intelligence-for-real-time-gpu-fleet-visibility-and-optimization/)
- [Nvidia's infrastructure management service isn't for tracking GPUs, but it can — The Register](https://www.theregister.com/2025/12/10/nvidia_chip_tracking/)
- [FOMC statement December 9, 2026 — Federal Reserve](https://federalreserve.gov/newsevents/pressreleases/monetary20261209a.htm)
- [Fed delivers 25bp hike at final meeting of 2026 — Central Banking](https://www.centralbanking.com/node/7978186)
- [Stock market today: Dow falls 1,500 points as Fed, AI angst returns — Yahoo Finance 12/10](https://finance.yahoo.com/markets/live/stock-market-today-thursday-december-10-dow-sp-500-nasdaq-cpi-report-jensen-huang-135446470.html)
- [S&P 500 sinks 2.91% as Dow slides 3.13% — CEO Economy 12/10](https://ceoeconomy.com/article/nyse-market-close-2026-12-10)
- [Blanche Says Nvidia Is Not Target of DOJ Chip Probes — Let's Data Science](https://letsdatascience.com/news/blanche-says-nvidia-is-not-target-of-doj-chip-probes-fd864ffd)
- [Blanche's 'No Evidence' Claims on Nvidia, Checked — FourWeekMBA](https://fourweekmba.com/ai-blanches-no-evidence-claims-on-nvidia-checked-5-lines/)
- [Threads 貼文：NV 如果真的開始出租（openbook_song，12/11；評論來源，非事實來源）](https://www.threads.com/@openbook_song/post/DgykjS2j1E7)
- FinMind：TAIEX、NVDA、道瓊收盤與三大法人買賣超（12/7–12/11）
- 券商報告審視紀錄 2026-12-07、2026-12-08（research/broker_reports/，含 MS Neocloud 曝險、群益營收遞延、台新悲觀情境 35%、SemiAnalysis GW 估計）

---

*不構成投資建議。本報告不含個人持股資訊。*
