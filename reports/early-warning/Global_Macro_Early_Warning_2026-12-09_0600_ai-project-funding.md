<<<REPORT_BEGIN>>>
---
research_status: COMPLETE
report_type: MACRO_TAIWAN_EARLY_WARNING
run_id: MTW-20261209-0600-ai-project-funding
generated_at_taipei: 2026-12-09T06:01:03+08:00
coverage_start_taipei: 2026-12-09T05:00:00+08:00
coverage_end_taipei: 2026-12-09T06:00:00+08:00
report_name: Global Macro Early Warning
title: Global Macro Early Warning｜Meta 承租資料中心以折價發債，供電與完工風險推高融資門檻
format_version: 2
trigger_status: TRIGGERED
risk_light: YELLOW
classification: TACTICAL
slug: ai-project-funding
---
# Global Macro Early Warning｜Meta 承租資料中心以折價發債，供電與完工風險推高融資門檻

## 核心警報摘要（EXECUTIVE TAKE）

> 一份由 Meta 支撐的長租約，仍無法替資料中心專案消除完工、供電與再融資風險。Applied Digital 新債在折價下完成定價，警訊是資本成本，而不是專案失去融資或 AI 需求反轉。

- Delta Forge 1 從擬發行走到實際定價；折價減少可用現金，而本金與票息義務不按折價縮小。預定交割尚未完成。
- 同集團兩筆先前專案債票息較低，但供電、承包商、租戶與交易時點不同。不能把整段差距當成市場信用利差（Credit Spread）的變化。
- 美股收盤呈分化：大型科技撐住指數，費半和小型股落後。隔夜融資未呈同步壓力，不足以升燈。
- 台灣先盯供電設備、液冷與伺服器的訂單（Order）時間；專案融資消息不是台廠已確認接單或出貨。

## 訊號變化總覽（SIGNAL DELTA）

| 訊號 | 前值→目前 | 方向／Delta | 嚴重度 | 信心 | 跨資產確認 | 台灣關聯 |
|---|---|---|---|---|---|---|
| `credit_cycle` 專案信用 | 擬發行 → $14.90 億已定價；票息 8.50%、發行價 95.607 | ↘ 惡化：資本門檻偏高，但公司已取得定價 | 3/5 | 中高；市場外推中低 | 發債實價＋Fitch 專案風險；全市場未確認 | 電力、液冷、機櫃及伺服器交付 |
| `ai_fundamental_cycle`；反證、未觸發 | Synopsys 季度優於預期；年度營收指引中點維持 | → 未能證明產業加速 | 2/5 | 中 | SNPS 盤後約 +6% 至 +7%，非全半導體 | 設計服務先於投片及封裝 |
| `energy_inflation`；監看、未觸發 | 原油小漲；歐洲儲氣仍低，氣價證據分歧 | → 未確認新一輪升溫 | 2/5 | 中低 | 物理庫存有壓力，無同窗通膨定價確認 | LNG、電力、匯率與成本 |

### Signal #1｜AI 資料中心債券折價定價，供電風險未被長租約吸收

**Severity 3/5｜Confidence 中高（專案）｜TACTICAL｜Risk Light：YELLOW → YELLOW**

- **事實（FACT）：** 美東 16:40／台北 05:40，公司公告 ComputeCo 4 執行定價；規模與擬發行相同。預計美東 12/11 交割，附先決條件。
- **變化率：** 票息比分別於 3 月與 6 月交割的同集團 ComputeCo 2、3 高 175、150 個基點；發行價各低 2.393、4.393 點。不是同券重定價。
- **現金口徑：** 面值乘發行價約 $14.245 億，未扣費用；折價約 $6,546 萬。若全數本金在外，票息名義年額約 $1.267 億，非現金利息預測或到期殖利率。
- **市場預期（MARKET EXPECTATION）：** 未取得可核驗承銷前價格指引或共識，無法報驚喜幅度或認購熱度。新公告補齊前一日未揭露的定價欄位，非財報修訂。
- **持續性與廣度：** 一筆 144A／Reg S 交易可建立新比較點；過往同集團成交與信用資料提供背景，仍無一組同日同條件新債確認普遍壓力。
- **反向證據：** 定價落地代表資金沒有關閉；投資級租戶的承諾、第一順位擔保、準備金及工程成本鎖定都降低部分風險。

#### 機制

推論（INFERENCE）：施工或接電延遲會延後租金起算，壓縮債務服務緩衝；資金即使取得，也未必改善股東現金流。融資可推進工程，不等於租戶增加採購，也不是 Meta 母公司以 8.50% 發債。

#### 市場定價

標的是 150 MW 的關鍵 IT 負載，並非可立即上電容量。Fitch 預期評級 BB−、展望穩定，評級情境到期專案貸款覆蓋約 1.20 倍；這是模型並非契約保證。

定價研究使用上期美債及市場信用背景，沒有同步二級成交價或 CDS。APLD 約 $12.92 相較上日約 $13.18 的約 −2% 為盤中或常規盤觀察，不能歸因給收盤後發佈的定價。

#### 反向證據

Fitch 將 15 年初始租期與 Meta 對租賃支付義務的保證視為收入支持。這不同於保證債券本金。ComputeCo 3 的供電設施較成熟，ComputeCo 2 的工程成本鎖定較弱，新舊債利差不可只由總體金融條件解釋。

#### 台灣傳導

即時看資本成本與資料中心供應商估值（Valuation）；數週至數月看電力、冷卻與機櫃採購依序確認；1–3 季再以出貨、庫存（Inventory）、營收（Revenue）和毛利率（Gross Margin）核對。

#### 下一確認條件

觀察交割、電力監管及接電、建設里程碑與同評等同期限的專案新債。若如期交割且供電爭議有序化解、同類專案溢價縮回，撤銷「融資門檻持續提高」推論；個案價格事實仍保留。

## 為何重要（WHY IT MATTERS）

1. **數據／政策：** 已披露票息、折價與專案擔保，使融資成本從未定變為可比較。
2. **利率／信用／流動性（Liquidity）：** 基準利率偏高之上，施工與再融資風險仍需溢價；隔夜美元資金沒有同時跳升。
3. **產業／資金流（Flow）：** 投資人可能區分有長租約但未上電、已上電、與仍在找客戶的資產，而不是全體 AI 股一起調整。
4. **獲利／估值：** 接電落後會拖延收入；折價和資金成本提高投資回收門檻，可能影響後續投資排序。
5. **台灣：** 先影響附施工交付條件的採購節奏，才可能反映至伺服器、散熱、電源或晶片供應商實績。

## 總經與政策細節（MACRO / POLICY DETAIL）

| 家族／訊號 | 最新與對照 | 研判 | 下一驗證 |
|---|---|---|---|
| 成長｜`us_growth_momentum` | GDPNow Q4 1.6%，前 3.1%；PCE 模型 2.5%，前 3.3% | 早前模型修正，不是 GDP 或新一輪資訊 | 消費、企業投資、下一版 GDPNow |
| 通膨｜`us_inflation_momentum` | Q3 單位勞動成本年化 −2.0%，初 −0.7% | 勞動成本壓力緩和；CPI 未公布 | 核心 CPI、通膨預期 |
| 就業｜`labor_market_cooling` | 非農 −6k，前月修訂 +144k；失業率 4.0% 對 4.1% | 弱聘僱與失業率下降並存 | 申領、工時、薪資 |
| 政策｜`fed_policy_tightening` | 目標 3.75–4%；市場集中於 +25bp | 不是已決議；主要不確定是後續路徑 | 台北 12/10 03:00 決議、經濟預測 |
| 利率｜`rates_shock` | 前端上行、十年附近 5%；長端變化小 | 折現率不低，未見全曲線急升 | TIPS、新官方觀察 |
| 利率｜`gold_treasury_divergence` | 金現貨 16:34Z 約 $3,776、近持平 | 金與實質利率缺同時點，未確認脫鉤 | 同窗金價、美元、實質率 |
| 流動性｜`usd_liquidity` | SOFR 3.91%、EFFR 3.89% 皆持平；成交 $3.204 兆 vs $3.243 兆 | 量縮，非廣泛美元融資壓力 | 回購尾端、常備回購、跨幣基差 |
| 信用｜`credit_cycle` | 新券折價定價；ICE 12/7 HY 363、BB 217、IG 96bp | 舊期信用利差擴張，未證實與今日新券同步 | 價格發現、同類發行、下期 OAS |
| 銀行｜`bank_credit_tightening` | 銀行授信調查分歧；Citi 監管維持據報 | 不是新全體授信緊縮，無新銀行體系證據 | H.8、SLOOS、銀行融資 |
| 財政｜`treasury_supply_stress` | 10Y 續標 $390 億、4.977%、cover 2.64，前 2.46 | 低於 WI 約 0.5–0.9bp，仍在近期區間 | 30Y 拍賣與 WI |
| 美元｜`fx_funding_stress` | DXY 約 104.7；美元／日圓約 160.6–160.8 | 美元偏高但未見流動性或基差共振 | 台幣、日圓、掉期基差 |
| 能源｜`energy_inflation` | 油價漲不足 1%；歐庫存深低，TTF 口徑衝突 | 冬季脆弱度高，不是新同步衝擊 | ICE/JKM、同版本 AGSI、通膨市場 |
| 貿易｜`global_trade_cycle` | 美國逆差 $1,203 億，前修訂 $1,045 億；資本品進口強 | 設備好於一般外需，歐洲工業相反 | 台灣 11 月出口，設備與終端分項 |
| 亞洲｜`asia_export_cycle` | 韓晶片 11 月出口 $629.8 億；台灣 10 月出口 +58.9% 年增 | 金額受價與基期影響 | 量價拆分、台灣 11 月出口 |
| 中國｜`china_cycle` | 出口 +30.2%，前 +35.2%；進口 +41.8% | 正增長與出口降速並存 | 新出口訂單（New Export Orders）與實質數量 |
| 日本｜`japan_cycle` | Q3 GDP 年化 −0.8%，初 −0.1%；資本支出（CapEx）+1.8% 季增 | 出口弱、投資仍有支撐 | BOJ、日圓及日本設備訂單 |
| 台灣資金｜`taiwan_foreign_flow` | 外資 −249.46 億元，前 −107.07 億；台指淨空 97,085 口 | 現貨去風險較顯著，期貨多 107 口 | 次日同窗現貨、期貨、匯率 |
| 晶片｜`semiconductor_relative_weakness` | SOX 約 −0.7% 對 SPX +0.48%；前日 SOX −3.96% | 相對疲弱延續，絕對跌幅減速 | SOX／TSMC ADR 與台灣半導體表現 |
| AI｜`ai_fundamental_cycle` | Synopsys Q4 營收 $26.12 億 vs 預期 $25.6 億；Q1 指引超預期 | 設計活動支持，年度指引中點未上修 | EDA/IP 分部，AVGO 及台積電月報 |
| 記憶體｜`memory_cycle` | 研究機構估 Q3 前五企業 SSD 營收 $556.9 億，+48.2% 季增 | 混合量價；不能推及全部 DRAM／HBM | 新合約價、庫存及中國補庫 |
| 台灣領先｜`taiwan_leading_cycle` | 10 月外銷訂單（Export Orders）+78.3%；11 月 PMI 58.6，前 62.5 | 絕對擴張、調查動能走緩 | 出口、月營收及後續新訂單 |

其他訊號未達本輪獨立觸發。上表期間依各來源頻率，非統一盤中時點。新案外的一般市場預期、修訂及同比若無可核驗值，不補估。

## 跨資產確認（CROSS-ASSET CONFIRMATION）

| 資產 | 收盤／最新已核觀察 | 與上一可比期 | 含義／限制 |
|---|---|---|---|
| 美股主指數 | S&P 7,257.08；Nasdaq 24,026.10；Dow 50,738.80 | +0.48%、+0.84%、+0.63% | 收盤反彈發生在新債定價公告前 |
| 小型股與晶片 | Russell 2,716.49；SOX 約 −0.7%；NVDA 約 −0.8% | Russell −0.32%，SOX 輸 S&P 約 1.2 個百分點 | 風險集中於部分因子；收盤回報非新債反應 |
| 美債／曲線 | 2Y／10Y／30Y 代理 4.83%／5.01%／5.38%；2s10s 18bp | 對 4.79%／5.01%／5.37%，斜率 −4bp | 12/8 定盤另有盤中口徑；不能混用 |
| 實質殖利率（Real Yield） | 12/7 10Y 2.89%，平衡通膨 2.12% | 實質 −1bp、平衡通膨 +1bp | 12/8 同頻公開更新未核實 |
| MOVE／VIX | 最近可確認前收 MOVE 94.25、VIX 23.26；12/8 VIX 盤中約 22.6 | VIX 盤中低於前收，非結算 | 不用不同日時點當同步確認 |
| FX／黃金 | DXY 約 104.7，USDJPY 160.6–160.8、EURUSD 約 1.086–1.087、USDTWD 32.979 | 台幣前 32.955；金 16:34Z 約 $3,776 近持平 | 不同時點；無新增美元融資衝擊實證 |
| 信用／銀行 | ICE 12/7 HY、BB、IG；SOFR 12/7 3.91% | OAS 各 +8、+7、+2bp，隔夜持平 | 不是 12/8 收盤 OAS，沒有新券二級價 |
| 亞洲／台灣現股 | Nikkei +0.65%、KOSPI +2.00%、上海 +1.08%、恒生約 +0.9%；TAIEX +0.23% | TSMC 現股 −0.47%；日內回升具廣度 | 台積 ADR 首個 12/8 收盤價缺獨立核實；不配對不同窗 |
| 台股部位（Positioning） | TWSE 上市上漲 802／下跌 223／持平 77；外資賣超集中 | 期貨淨空僅小幅增加 | 不把現股賣超當跨境匯款；夜盤缺同窗查核 |

## 證據與反向證據（EVIDENCE VS COUNTER-EVIDENCE）

| 主張 | 支持證據 | 反向證據 | 結論 |
|---|---|---|---|
| 專案資本成本偏高 | 新案較過往兩個同集團專案高票息且折價更深 | 比較跨期、供電及交易條款不同，沒有同期二級成交 | 局部、可觀察，非全市場信貸衝擊 |
| 大客戶足以保護專案 | Fitch 證實 Meta 支持租約支付；專案抵押 | 租金取決交付，首順位不能替代正常現金流 | 用工程與供電里程碑來驗證 |
| AI 需求正在逆轉 | 晶片與小型股落後；出口合規需留意 | Synopsys 季度優於預期、積壓約 $140 億；WSTS／SEMI 資料仍強 | 設計、融資和出貨不可當成同一週期 |
| 市場風險應升級 | 既有信用利差走寬及股市分化 | 名目利率與回購未共振，大型股反彈 | 黃燈不變 |

#### 能源五項觀察

| 輸入 | 現值／前值、資料時間 | 1D／5D／7D／20D | 區間／季節性與可得性 |
|---|---|---|---|
| JKM | 本輪最新可核物理日評估 UNAVAILABLE；12/7 22:20Z 代理 $26.690／$26.810 | 代理 −0.45%／NA／−2.06%／NA | JOGMEC 12/4 近期實貨低 $24 區；不是即時報價。三月代理範圍 $23.52–34.59，非 20D 或分位 |
| TTF | 12/8 日欄前月代理 €78.895／€76.910；ICE 頁未回核定結算 | +2.58%／−5.78%／−5.78%／約 −6.89% | 20D 約 €74.12–97.74；GasRadar €75.57/−5.78% 口徑衝突，不拼接 |
| Brent | 12/8 結算 $90.75／$89.89；美東 15:47 前可核報導 | +0.96%／−4.26%／−4.26%／−0.81% | 20D 約 $85.63–98.43；連續合約代理，無完整季節分位 |
| WTI | 12/8 結算 $82.29／$81.59；美東 15:47 前可核報導 | +0.86%／−4.77%／−4.77%／−3.03% | 20D 約 $79.07–90.12；換月或結算窄差，無可信季節分位 |
| EU 儲氣 | GIE 60.79%／推算 61.33%，12/7 06:00 觀察；另一 gas-day 版本 60.1% | GIE −0.54pp；替代系列 7D −4.27pp，5D／20D NA | 同季五年差約 −19.8pp；跨版本不作加速差，未核 7D 正常路徑 |

庫存季節門檻已達觀察候選，但前日已低，未核實 7D 偏差再惡化三個百分點。油價日幅未達油類中度門檻，兩個油價同向亦不足以構成廣度。獨立氣價口徑相反，無可信 20 日突破或新實體壓力支持。20D 變化使用 11/10 同系列近月觀察，區間為過去 20 個交易日報價代理。

EIA 估第四季全球油庫存日均增逾 120 萬桶，11 月中東歷史減產約 320 萬桶／日，非此次海運事件新增損失。約占 EIA 2026 全球液體消費 102.5 百萬桶／日的 3.1%，分母為液體消費而非純原油產能，僅示意。新事故未取得可量化流失份額，不升級。API 本週實績截至取樣未核實；預期增加不寫成實際。

需求、季節與庫存證據分歧：日本庫存回升、弱需求抑制部分亞洲價格，歐洲冬季提領較快；油曲線報價顯示近端逆價差（Backwardation），但不是同步官方定盤。美國出口供給、區域恢復與運價未取得完整同窗資料，不能由運輸事件直接假設台灣現貨成本上升。

## 台灣傳導（TAIWAN TRANSMISSION）

| 通道 | 時間 | 正向／風險路徑 | 要確認什麼 |
|---|---|---|---|
| 估值 | 即時 | 專案新債定價提高市場對工程風險的要求；非台股全面降評 | SOX、台灣半導體與折現率 |
| 外需 | 數週至數月 | 有定價支持建設，資金有部分用於償橋與準備金，不能全算新增設備款 | 交割、開工、採購批次 |
| 金融條件 | 數週至數月 | 專案公司與租戶風險不同；若同業利差同升才擴及供應鏈融資 | BB OAS、同時期新債、承銷條件 |
| 匯率 | 即時／數週 | 台幣偏弱可能放大進口能源，美元營收折算影響依避險而異 | 匯率、管理層揭露、成本轉嫁 |
| 日本／中國 | 數週至 1–3 季 | 日圓／設備價格與中國需求、合規可改變交貨區域及順序 | BOJ、出口量、必要政策文件 |
| 能源／盈利 | 數週至 1–3 季 | LNG 與電費、石化、航運、電力密集製程成本有條件傳導 | 長約比例、電價機制、財報毛利率 |

## 產業／股票敏感度（INDUSTRY / EQUITY SENSITIVITY）

| 環節 | 首要敏感度 | 可驗證條件 |
|---|---|---|
| 配電、UPS、液冷 | 接電延遲與設備投產認證，早於伺服器出貨 | 確認採購時程、電網核准與資本支出（CapEx） |
| 伺服器 ODM、電源、網通 | 專案分期及客戶上架節奏 | 訂單、出貨與應收／庫存 |
| 先進製程、CoWoS、IP | 設計勝出與投片相隔數季；無法由新券得知個別供應商 | Tape-out、先進封裝產能及前瞻指引（Guidance） |
| 記憶體、PCB／CCL | 量價分拆與規格遷移 | HBM／DRAM／NAND 合約，客戶存貨及 ASP |
| 石化、航運與電力密集製造 | 匯率、燃料成本和避險期限 | 合約、費率或公司成本揭露；不點名受益股 |

## 市場週期 vs 基本面週期

市場週期（Market Cycle）現為局部修復：大型軟體與科技權值上行，小型股及半導體相對落後，系統性融資未證實收緊。不能用大盤反彈或單一股價當作專案資本成本下降。

基本面週期（Fundamental Cycle）仍有支撐：WSTS 10 月全球晶片銷售 $1,827 億為三月平均口徑；SEMI Q3 設備 $488.4 億，台灣約 $114.3 億。台積電 Q4 美元營收指引 $523–543 億尚非實績，與風險偏好分開。

Synopsys 本季非 GAAP 每股盈餘（EPS）4.42 美元，高於約 4.12 美元的共識；FY27 Q1 指引中點 EPS 約 5.27 美元。FY27 營收中點與 9 月投資人日相同，全年成長含 Ansys 併購。GAAP 獲利回落、積壓非當季現金收入，是重要反證。

美國司法部早一時段的起訴屬指控，Supermicro 盤後回應稱公司未被起訴。這是合規風險延伸，不是本窗新增全產業出口禁令或已證實台灣訂單受損。

## 分類與風險燈號變化（CLASSIFICATION & RISK LIGHT DELTA）

**Classification：TACTICAL。Risk Light：YELLOW → YELLOW。** 新發行條款和獨立信評提供局部且具台灣傳導意義的可核訊號，故觸發報告。票息、折價是同一交易，不能當成兩項獨立市場指標。

先區分成長、通膨與融資：未見新的宏觀數據使原成長／通膨判斷失效。局部專案信用成本高於歷史比較點，但美國回購平穩；股市相對弱勢不能歸因於新債。尚未出現兩個家族同步惡化、持續性及反證失效。

## 情境矩陣（SCENARIO MATRIX）

| 情境 | 可核條件 | 傳導 | 風險處置 |
|---|---|---|---|
| 有序推進 | 12/11 附條件交割完成、接電與工期按表 | 逐步解鎖設備採購，資金用途仍需分拆 | 維持黃燈 |
| 專案風險擴散 | 交割／供電延遲，同類有長租約專案再折價；信用利差亦擴張 | 採購遞延、估值折價、現金回收延後 | 重新檢查是否符合升燈 |
| 風險緩和 | 電力爭議與監管核准解除，後續可比發行回到較低溢價 | 資本支出與供應商採購更可預測 | 撤銷持續變貴推論 |

## 下一確認條件（NEXT CONFIRMATION）

- **即時：** 取得 APLD 新債二級交易及交割資料；同時核對相同評等期限的科技專案債、BB OAS 和融資市場。
- **台北 12/9 16:00起：** 台灣出口資料確認前期訂單是否轉入出貨；台北 12/10 台積電月營收、AVGO 公布後資料分開比較。
- **台北 12/10 03:00／21:30：** 分別檢查 FOMC 與 CPI，有無證據把局部信用問題轉為基準利率或通膨壓力。
- **數週至數月：** 追蹤 LPSC／MISO、供電設備交付與專案建設節點。用訂單、交付和現金三項驗證台灣傳導，不以單一新聞推估受益額。

## SOURCE AUDIT

| 來源 | 觀察／發佈時間 | 使用範圍 | 品質／限制 |
|---|---|---|---|
| [Applied Digital 公告原文經 GlobeNewswire 刊行](https://www.streetinsider.com/Globe+Newswire/Applied+Digital+Announces+Pricing+of+$1.49+Billion+of+Senior+Secured+Notes+to+Fund+a+data+center+at+Delta+Forge+1/27452108.html) | Dec 8 16:40 ET | 票息、價格、預定交割與資金用途 | 發行方原文，未驗證交割 |
| [Applied Digital Dec 7 8-K](https://ir.applieddigital.com/sec-filings/all-sec-filings/content/0001493152-26-055548/0001493152-26-055548.pdf) | Dec 7 | 原擬發行，Meta 子公司承租 | 發行方原始申報 |
| [Fitch 預期評級](https://www.fitchratings.com/research/infrastructure-project-finance/fitch-expects-to-rate-apld-computeco-4-llc-proposed-sr-secured-notes-bb-exp-outlook-stable-07-12-2026) | Dec 7 | 電力風險、15 年租約、同集團可比 | 獨立，預期評級非最終 |
| [ComputeCo 2 8-K](https://ir.applieddigital.com/sec-filings/all-sec-filings/content/0001493152-26-009538/0001493152-26-009538.pdf)；[ComputeCo 3 8-K](https://www.sec.gov/Archives/edgar/data/1144879/000149315226028899/form8-k.htm) | Mar 10、Jun 16 | 同集團歷史票息和發行價 | 不同專案與市場時點 |
| [AP 美股收盤](https://apnews.com/article/6070d27fec8b7d8d78c399395771e57e)；[Reuters 美股及費半](https://www.reuters.com/business/wall-st-futures-edge-up-ai-firms-recover-fed-focus-2026-12-08/) | Dec 8 16:00 ET 收盤 | 市場分化及橫向比較 | 盤後新債不解釋收盤 |
| [美財政部](https://home.treasury.gov/resource-center/data-chart-center/interest-rates/TextView?type=daily_treasury_yield_curve)；[Helious](https://helious.io/rates)；[FRED DFII10](https://fred.stlouisfed.org/series/DFII10)、[T10YIE](https://fred.stlouisfed.org/series/T10YIE) | Dec 7–8 | 曲線、實質率及通膨補償 | 日頻差異，代理離散 |
| [NY Fed 回購](https://markets.newyorkfed.org/api/rates/secured/sofr/last/5.json)；[ICE HY](https://fred.stlouisfed.org/series/BAMLH0A0HYM2)、[BB](https://fred.stlouisfed.org/series/BAMLH0A1HYBB)、[IG](https://fred.stlouisfed.org/series/BAMLC0A0CM) | Dec 7，Dec 8發布 | 回購與整體信用基準 | 非 Dec 8 信用收盤；非新券 OAS |
| [Atlanta Fed](https://www.atlantafed.org/en/research-and-data/data/gdpnow/current-and-past-gdpnow-commentaries)；[BEA](https://www.bea.gov/sites/default/files/2026-12/trad1026.pdf)；[BLS 排程](https://www.bls.gov/schedule/2026/12_sched_list.htm)；[BLS 生產力數字二次核對](https://www.schwab.com/learn/story/stock-market-update-open) | Dec 8 | 成長、貿易與成本背景 | GDPNow 非官方 GDP；BLS 詳細稿未回核 |
| [TWSE 指數](https://www.twse.com.tw/en/exchangeReport/FMTQIK?response=html)；[TWSE 外資](https://www.twse.com.tw/en/fund/BFI82U?type=day&response=html)；[TAIFEX](https://www.taifex.com.tw/cht/3/futContractsDate?doQuery=1&queryType=1) | Dec 8 台灣交易日 | 台股指數與部位 | 非夜盤同步數 |
| [Synopsys Q4 公司公告列表](https://news.synopsys.com/home?keywords=1&l=50)；[IBD](https://www.investors.com/news/technology/synopsys-stock-fiscal-q4-2026-earnings-snps/)；[財報與指引](https://www.investing.com/news/stock-market-news/synopsys-surges-67-on-strong-q4-beat-and-raised-outlook-5074658)；[9 月公司展望](https://news.synopsys.com/2026-09-30-Synopsys-Details-Growth-Strategy-and-Long-term-Financial-Model-at-2026-Investor-Day) | Dec 8 16:05 後 ET；9 月比較 | 實績、指引、盤後反證 | 官方列表僅搜尋摘要，財報全文核實待補 |
| [司法部起訴書](https://www.justice.gov/sites/default/files/2026-12/shao_indictment.pdf)；[Reuters](https://www.reuters.com/technology/three-people-charged-with-conspiring-divert-nvidia-technology-china-justice-2026-12-08/)；[Supermicro 企業聲明](https://www.businesswire.com/news/home/20261208912724/en/) | Dec 8 | 合規對照 | 指控及企業立場分立 |
| [SIA／WSTS](https://www.semiconductors.org/global-semiconductor-sales-increase-5-9-month-to-month-in-october/)；[SEMI](https://www.semi.org/en/semi-press-release/global-semiconductor-equipment-billings-increased-45-percent-year-over-year-in-q3-2026-semi-reports)；[TrendForce](https://www.trendforce.com/presscenter/news/20261207-13341.html)；[台積電](https://pr.tsmc.com/english/news/3346) | Dec 3–7 或上季 | 晶片、設備、記憶體及法說 | 多頻率；不得當成本日台廠訂單 |
| [WSJ 油結算](https://www.wsj.com/finance/commodities-futures/oil-falls-crude-market-likely-remains-vulnerable-eb8d10cc)；[Reuters 油市](https://www.reuters.com/business/energy/oil-extends-decline-surplus-concern-outweighs-hormuz-shipping-risk-2026-12-08/)；[EIA STEO](https://www.eia.gov/outlooks/steo/report/global_oil.php) | Dec 8 | 油價與供應／庫存背景 | EIA 12/3 封版；週庫存尚未驗證 |
| [ICE TTF](https://www.ice.com/products/27996665/Dutch-TTF-Gas-Futures/data)；[TTF 近月代理](https://www.investing.com/commodities/ice-dutch-ttf-gas-c1-futures-historical-data)；[GasRadar](https://gasradar.io/briefing/daily/2026-12-08/) | Dec 8 | 氣價候選、幅度／區間 | ICE 不顯示結算；資料供應商分歧 |
| [CME JKM](https://www.cmegroup.com/markets/energy/natural-gas/lng-japan-korea-marker-platts-swap.quotes.html)；[Beyondex](https://beyondex.asia/price/jkm-lng-platts)；[JOGMEC](https://journal.jogmec.go.jp/oilgas/nglng-en/index.html) | Dec 4–7 最新可核；Dec 8 查無新實體評估 | 亞洲 LNG 代理與官方實體背景 | 舊值不作本小時行情 |
| [GIE／AGSI+](https://www.gie.eu/)；[GasAlpha](https://gasalpha.com/eu-storage)；[EnergyRiskIQ](https://energyriskiq.com/gas-storage-levels-in-europe) | Dec 6–7 gas day；Dec 8更新 | 儲氣及季節基準 | 不混合快照版本；季節差距為代理 |

## 結論（BOTTOM LINE）

> 專案拿得到錢，但並不便宜，且資金到位不等於上電與量產。最能確認或推翻風險的證據，是交割後的工程進度、同類新債價格，以及台灣供應商能否把採購轉為可驗證的交付和現金流。

此次只觸發一項局部信用訊號，維持黃燈。研究用途，非個人化投資指令。
<<<REPORT_END>>>
