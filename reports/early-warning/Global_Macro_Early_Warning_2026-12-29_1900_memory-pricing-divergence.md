<<<REPORT_BEGIN>>>
---
research_status: COMPLETE
report_type: MACRO_TAIWAN_EARLY_WARNING
run_id: MTW-20261229-1900-memory-pricing-divergence
generated_at_taipei: 2026-12-29T19:04:35+08:00
coverage_start_taipei: 2026-12-29T18:00:00+08:00
coverage_end_taipei: 2026-12-29T19:00:00+08:00
report_name: Global Macro Early Warning
title: Global Macro Early Warning｜NAND 跌價預估加深、DRAM 漲勢收斂，台股記憶體反彈與基本面分化
format_version: 2
trigger_status: TRIGGERED
risk_light: YELLOW
classification: TACTICAL
slug: memory-pricing-divergence
---
# Global Macro Early Warning｜NAND 跌價預估加深、DRAM 漲勢收斂，台股記憶體反彈與基本面分化

## 核心警報摘要（EXECUTIVE TAKE）

> 記憶體供需從全面缺貨轉向產品與地區分化。新一季 NAND 合約跌幅預測加深，晚間 DDR4 現貨再次下調，支持消費型產品去庫存的警報；但北美資料中心、HBM 與先進製程需求仍有支撐，不能把局部價格轉折等同於整體 AI 基本面反轉。

- **新增證據：** TrendForce 12 月 29 日公開第一季合約價展望，NAND 跌幅較 11 月預估加深，傳統 DRAM 漲勢較第四季收斂。
- **晚間確認：** 18:10 DDR4 16Gb 現貨均價較 14:40 再跌約 0.78%，市場收盤後新增的價格觀察支持局部議價壓力。
- **反向證據：** 台股記憶體族群普遍上漲、外資現貨買超，美光最新前瞻指引（Guidance）仍強；整體 AI 需求崩落尚未成立。
- **跨資產：** 美債長端殖利率（Yield）上行，但信用利差（Credit Spread）最新可得值未擴大，亞股偏強；維持黃色，警示集中於品類與估值分化。

## 訊號變化總覽（SIGNAL DELTA）

| 訊號 | 前值→目前 | 方向／Delta | 嚴重度 | 信心 | 跨資產確認 | 台灣關聯 |
|---|---|---|---|---|---|---|
| memory_cycle | NAND 1Q27 −0~5%→−3~8% 預測 | ↘ 惡化；中點 −3pp | 3/5 | 中高 | DDR4 現貨再跌；股價反向 | 記憶體、模組通路 |
| ai_fundamental_cycle | 美系需求強；中系採購走弱 | → 分化，非全域翻轉 | 3/5 | 中 | 設備與外銷訂單強 | 先進製程、伺服器 |
| rates_shock | 10Y 5.036→5.103% | ↘ +6.7bp 折現率壓力 | 3/5 | 中高 | 全球公債殖利率同升 | 高估值科技 |
| treasury_supply_stress | 30Y 5.438→5.509% | ↘ 長端壓力延續 | 3/5 | 中 | 2/5Y 標售偏弱 | 融資成本 |
| taiwan_foreign_flow | 現貨買超擴大；期貨空單增 | ↗ 現貨改善、避險分歧 | 2/5 | 高 | TWD微升、廣度強 | 外資部位 |
| energy_inflation | Brent 90.15→90.95；庫存54.7% | ↘ 既有脆弱性，無新門檻 | 3/5 | 中 | 氣價未達中度門檻 | 能源進口 |
| semiconductor_relative_weakness | 上市半導體 +1.88%、大盤 +2.39% | → 局部相對弱勢 | 2/5 | 中 | SOX前收上漲 | 估值分化 |

### Signal #1｜記憶體合約價預測進一步降溫，消費型 NAND 與 AI 記憶體分化

**Severity 3/5｜Confidence 中高｜TACTICAL｜Risk Light：YELLOW → YELLOW**

- **FACT／預測發布：** 12/29 TrendForce 公開 2027Q1 conventional DRAM +3～8% QoQ、NAND −3～8%；它是預測，不是已成交的季度整體合約。
- **Prior／Revision：** 11/19 同機構 NAND 第一季預測 −0～5%，本次上下界各下修 3 個百分點；第四季 NAND 預估從 9/30 +15～20% 修正至 11/19 +8～13%。
- **比較基礎：** 9/30 第四季傳統 DRAM 預測 +10～15%；12/29 第一季 +3～8% 是跨季漲幅收斂，不能當成同一季度預測修訂。市場整體共識與實際第四季完整結算尚不可得。
- **Persistence／Breadth：** 消費端庫存壓力數週延續；PC、手機、圖形記憶體、NAND wafer 與 client SSD 不同程度承壓。伺服器 DRAM 上行、企業 SSD 首季預估持平，HBM 不應混入一般 DRAM。
- **市場反應：** 台股白天部分記憶體股強勢；晚間 DDR4 現貨再跌並非股票市場同步下挫。現股收盤與 18:10 報價非同時點。
- **獨立證據：** SanDisk 管理層 12/10 說明消費端容量需求預期較先前弱、資料中心需求仍強；Micron 12/17 指引則維持高檔，構成關鍵反證。

#### 機制

先把原始價格下行與經濟含意分開。消費型 SSD 與 NAND wafer 預期下跌，主要是終端需求疲弱、買方去庫存、供給結構與地區重新分配，對記憶體製造商的營收（Revenue）和毛利率（Gross Margin）邊際形成壓力，而非單純供給效率改善帶來通膨緩和。

美國商務部遠端存取限制已於 11 月發布規則，12/1 FAQ 補充適用與過渡條件；後續國會法案仍需區分立法程序與實際生效、授權核發。中國 CSP 減少採購、北美訂單吸收部分供給的說法屬研究機構調查，尚無完整客戶逐筆取消清單。

在高殖利率環境中，若投資人以峰值 ASP 外推本益比（P/E），價格增速反轉可先壓縮估值，再反映於盈餘。消費電子下游成本緩解可能改善產品可負擔性，但若需求疲弱是主因，成本下降未必立即帶來出貨回升。

#### 市場定價

| 項目 | 前期／比較值 | 最新可核驗 | 解讀 |
|---|---:|---:|---|
| 1Q27 NAND 季增率預測 | −0～5%（11/19） | −3～8%（12/29） | 同季中點 −3pp |
| 4Q26 conventional DRAM 預測 | +10～15%（9/30） | 1Q27 +3～8% | 跨季增速收斂 |
| DDR4 16Gb 3200 現貨 | 64.125（14:40） | 63.625（18:10） | ↓ 0.50；−0.78% |
| DDR5 16Gb 4800/5600 | 49.141 | 49.141 | 日內晚段持平；網站 −0.05% |
| NAND 512Gb TLC 最新公開 | 12/21 9.236 | 本輪未發現新時點 | −1.48%，不可當晚間 tick |

NAND wafer 先前價格急跌後已有跌幅收斂跡象；單一現貨確認不能證明第一季預測必然實現。當日記憶體股票反彈與現貨、預測分化，應追蹤下一交易日是否出現相對弱勢，而非將盤後資料倒填為白天股價的原因。

#### 反向證據

Micron 2027 財年第二季營收預測為 680 億美元 ±15 億、毛利率約 87%；這是公司 12/17 發布的前瞻指引。SanDisk 資料中心需求與長期供應安排亦提供支撐。這些訊息與新研調的消費端弱勢並不矛盾。

WSTS 12 月秋季預估 2026 全球市場約 1.8 兆美元，2027 約 2.6 兆；SEMI 第三季設備銷售 488.4 億美元、年增 45%。台灣外銷訂單（Export Orders）仍強、先進製程價格上調傳聞未獲台積電確認。無證據支持全供應鏈訂單同時崩落。

#### 台灣傳導

- 即時：記憶體反彈可能主要反映部位（Positioning）修復，估值（Valuation）仍可能受明年合約價修訂牽動。
- 數週至數月：模組與通路庫存（Inventory）成本高時，售價跌可能形成評價或毛利壓力；便宜採購成本回落後可能改善補貨條件。
- 1–3季：依 DRAM、NAND、NOR、HBM、控制器、封測客戶組合與長約比例分開研究，不能以單一產品價格直接推導任何一檔股票的 EPS。

#### 下一確認條件

接下來兩至四週檢查同一規格 DRAM 現貨及 NAND wafer 的週變化、第一季實際合約成交、客戶訂單與庫存天數、北美與中國 CSP 的 CapEx 及出貨指引。若企業 SSD 或 server DRAM 合約亦明顯下跌且主要供應商同步下修財測，才將局部分化提升成基本面趨勢轉折候選。

Kill condition：NAND 現貨及合約價格持續回升，買方庫存下降且出貨修訂轉正；北美新增需求完整吸收中國削減量。若只股價上漲但無訂單或價格改善，不足以否定警報。

---

## 為何重要（WHY IT MATTERS）

1. Data/Policy：新一季合約價預測下修、DDR4 現貨走弱，管制與終端去庫存共同影響部分產品需求。
2. Rates/FX/Credit/Liquidity：美債長端上升提高折現率，美元未同步急升、信用最新數據仍平穩，尚非資金斷裂。
3. Sector/Flows：記憶體、控制器、模組、先進邏輯分化；現貨買超與股指期貨淨空部位可以同時存在。
4. Earnings/Valuation：ASP 放緩、存貨跌價與出貨規格調降可能共同影響獲利；長約及企業級產品則減緩衝擊。
5. Taiwan：估值先反應，外銷訂單及營收需一至三季驗證；日本設備投資與中國消費／雲端削減可能放大不同環節。

## 總經與政策細節（MACRO / POLICY DETAIL）

### 十二訊號家族與二十一 canonical signals 完整掃描

本輪以 12/29 19:00 台北為決策截點。表內前值為可比較的前期資料，不是前輪 automation 結果；宏觀月度、週度與日度分別標記。非新增事件不列正式 signal card，未知共識及修訂不補造。信心指證據支持目前判讀程度，不是預測機率。

| Family / Canonical ID | 最新可得 / 前值 | 速率、共識、修訂 | 機制、方向 | 嚴重度／信心 |
|---|---|---|---|---|
| Growth / us_growth_momentum | 11月實質PCE +0.3% / −0.1%；Q3 GDP4.3% / Q2 2.2% | 消費月增回升；共識未核、GDP既公布 | 成長未全面崩落；→ | 3／中高 |
| Inflation / us_inflation_momentum | 11月核心PCE +0.2% / +0.3%，同比3.4% | −0.1pp；同比仍高；無新修訂 | 核心緩和但政策仍緊；→ | 3／中高 |
| Labor / labor_market_cooling | 11月非農−6k / 10月修訂+144k；初領181k | 招聘落差−150k；共識待核 | 需求風險，低初領反證；↘ | 2／中 |
| Fed / Monetary Policy / fed_policy_tightening | Fed 4–4.25% / 3.75–4% | +25bp；1月升息機率82.7%（市場估計） | 折現率既有壓力；↘ | 3／中高 |
| Rates / Term Premium / rates_shock | 2Y/10Y/30Y 4.891/5.103/5.509% | +3.5/+6.7/+7.1bp；實質即時未知 | 名目長端壓力；↘ | 3／中高 |
| Rates / Term Premium / gold_treasury_divergence | 金期3620.15 / 3603.10；10Y上升 | +0.47%；無同一時點實質率 | 風險溢酬候選；→ | 2／中 |
| Liquidity / Market Plumbing / usd_liquidity | SOFR4.22 / 4.19%；準備金均值2950.373bn | +3bp；準備金−45.34bn | 年底資金吸收；↘ | 2／中 |
| Credit / Bank Credit / credit_cycle | HY OAS3.53 / 3.55%（12/24） | −2bp；尚未公布12/28 | 既有壓力未擴散；→ | 2／中 |
| Credit / Bank Credit / bank_credit_tightening | 銀行信用20255.4 / 20260.4bn | 週−5bn；貸款+2.4bn、C&I +7.7bn | 非全面收縮；→ | 2／中 |
| Fiscal / Treasury Supply / treasury_supply_stress | 2Y/5Y標售4.864/4.888%；cover2.47/2.26 | 前次4.700/4.719%、2.65/2.37；尾差未知 | 供給與久期壓力；↘ | 3／中 |
| FX / Global Dollar / fx_funding_stress | DXY106.39 /106.40；USDJPY162.77 /162.76 | 美元近持平；basis未知 | 未確認美元 funding shock；→ | 2／中 |
| FX / Global Dollar / taiwan_foreign_flow | +224.44億現貨；台指期−101994口 | 期貨較前−3362口；TWD33.025 /33.031 | 資金流改善，避險分歧；↗ | 2／高 |
| Commodities / Inflation Chain / energy_inflation | JKM20.665、TTF67.110、油上漲、儲氣54.7% | 1D見能源表；儲氣−17.4pp季均 | 既有輸入性通膨風險；↘ | 3／中 |
| Global Trade / Supply Chain / global_trade_cycle | 美國商品逆差162.7 /149.7bn | +8.7%，資本品進口+5.2%；批發庫存前月+1→1.1% | AI進口強、淨出口拖累；→ | 3／中高 |
| Global Trade / Supply Chain / asia_export_cycle | 韓12月預估+87.9% /11月實績+100.3% | −12.4pp，非實際值；Reuters poll | AI需求強、基期放慢；→ | 2／中 |
| China / Asia / Taiwan Cycle / china_cycle | 11月工業利潤+4.9% /10月+20.1% | −15.2pp；產品存貨年增13% | 傳產利潤擠壓；↘ | 3／中 |
| China / Asia / Taiwan Cycle / japan_cycle | 11月工業產出+0.2% /−1.4%；零售+2.2% /+3.7% | 工業共識+1.2%，零售共識+2.7%；前值修訂 | 日圓成本與內需分化；↘ | 2／中 |
| China / Asia / Taiwan Cycle / semiconductor_relative_weakness | 上市半導體 +1.88%、台股+2.39%；SOX前收+0.84% | 相對−0.51pp；小型半導體偏強 | 局部估值／持倉；→ | 2／中 |
| China / Asia / Taiwan Cycle / ai_fundamental_cycle | SEMI Q3設備+45% /Q2+23%；前瞻AI出貨2027+28–29% | 12/23研調下修，原區間未核；非實績 | 區域分化，仍擴張；→ | 3／中 |
| China / Asia / Taiwan Cycle / memory_cycle | NAND 1Q27 −3～8% /−0～5%；DDR4晚段再跌 | 同季預測−3pp；現貨−0.78% | 消費需求與庫存壓力；↘ | 3／中高 |
| China / Asia / Taiwan Cycle / taiwan_leading_cycle | NDC39 /40；領先103.08；中研院2026 GDP預測13.62% | 領先−0.18%；7月預測10.16%；2027預測7.16% | 強勁AI與傳產分化；→ | 2／中高 |

### 其餘訊號持續性與反證

| 訊號 | 延續程度、廣度／市場反應 | 證據／反向證據 | 下一確認／失效條件 | 台灣傳導與時間 |
|---|---|---|---|---|
| us_growth_momentum | 消費反彈、淨出口拖累，期貨小跌 | BEA、Census；投資仍強 | GDPNow、房價；廣泛需求轉負才升警 | 外需 1–3季 |
| us_inflation_momentum | 核心月增降溫、油反彈，名目率上行 | BEA；同比仍偏高 | breakeven／CPI；核心再加速否定緩和 | 折現率即時、輸入成本數週 |
| labor_market_cooling | 單月聘雇弱、請領低 | BLS／DOL；GDP仍強 | 12/31初領、下次非農；就業回升失效 | 外需數月至季 |
| fed_policy_tightening | 12月已升息、1月仍偏鷹 | Fed、MarketWatch；沒有新政策 | 會議紀要、期貨定價；政策轉鴿才緩 | 估值即時、金融條件數月 |
| rates_shock | 長端自12/15低點升26bp，歐債亦升 | Tradeweb／Investing；美元平、亞股強 | 收市、TIPS及期限溢酬；殖利率回落或股票韌性 | 估值即時、融資數週 |
| gold_treasury_divergence | 金價較前收反彈，尚低於12/24 | 黃金期貨與美債；無信用擴大 | 金流、實質率；金回落或殖利率回吐 | 風險偏好即時 |
| usd_liquidity | 週準備金減、單日反彈 | H4.1、SOFR；非同時點 stress | 年末repo/basis；資金回流、利率正常化 | 外資流、銀行 即時至數週 |
| credit_cycle | HY近週收斂，當日缺新值 | FRED；VIX偏升 | HY/IG、銀行 CDS；利差擴大才反轉 | 企業融資數週 |
| bank_credit_tightening | 銀行資產週降、貸款未縮 | H8；C&I增 | H8、SLOOS；廣泛貸款縮減 | 金融與外需數月 |
| treasury_supply_stress | 兩次標售較前弱，公債同跌 | Treasury、WSJ；非標售失敗 | 7Y標售、bid-to-cover；健康需求 | 高久期估值即時 |
| fx_funding_stress | 美元高位而今平，日圓未急升 | DXY、匯市；外資現貨買超 | basis、swap；無急升維持中性 | 匯率即時 |
| taiwan_foreign_flow | 現貨連續流入、期貨避險偏多 | TWSE/TAIFEX/CBC；不能判同一法人 | 次日現貨、淨空、匯率；現貨賣超伴貶值否定 | 資金流即時 |
| energy_inflation | 歐儲低但價格日內溫和 | GIE proxy、Reuters；週價格弱 | 運量、庫存、curve、BE；儲氣缺口收斂 | 電力／進口數週、毛利季 |
| global_trade_cycle | 商品逆差新高，資本品與食品分化 | Census、MOEA；不能等同衰退 | 韓國出口、PMI、實際管制；訂單轉弱 | 外需與庫存1–3季 |
| asia_export_cycle | 韓台AI出口仍擴，普遍需求不明 | Reuters調查、台灣訂單；尚非12月實績 | 1/1韓出口；實際大幅下修 | 外銷數週至季 |
| china_cycle | 利潤減速、電子亮點、上海偏強 | NBS；電子前11月+103.1% | 12/31 PMI；存貨與獲利廣度改善 | 傳產／中國供應鏈數月 |
| japan_cycle | 工業零售不及預期、日股反彈 | METI報導、BOJ意見；待交付訂單支撐 | 日本利率、日圓、消費；需求與成本轉佳 | 設備、carry 即時至數月 |
| semiconductor_relative_weakness | 上市指數相對大盤落後，SOX前收強 | TWSE、SOX；櫃買與小型股反彈 | SOX、ADR、相對廣度；領先恢復 | 估值即時 |
| ai_fundamental_cycle | 北美強、中系／neocloud受限 | WSTS/SEMI、CSP研調；無全面取消 | CSP資本支出、台積電1/14財報；廣泛下修否定擴張 | 先進製程1–3季 |
| taiwan_leading_cycle | 連12月紅燈、領先指數微降 | NDC、中研院；出口與設備投資強 | 外銷訂單、領先轉折；連續收縮才升 | GDP／盈餘1–3季 |

### 政策與成長／通膨的兩條路徑

BEA 11月總 PCE 年增3.8%、核心3.4%，與核心月增小幅降溫並存。Census 商品逆差擴大不等同最終需求驟降，因資本品進口仍有 AI 建置支撐。年底房價數據尚未公布，Fed 12月會議紀要依最新官方首頁排程為12/30美東時間；較舊日曆快取有日期差異，需以最新正式公告為準。

7年期公債標售待 12/29 美東交易時段；期限溢酬（Term Premium）即時值及日內實質殖利率（Real Yield）尚未取得。今天名目殖利率變化同時受供給、通膨預期與風險偏好影響，不能全數歸因於 Fed 預期。

### 能源五項強制核對（energy_inflation）

價格為最接近可驗證的合約或評估觀察。1D 以同一資料表前常規交易日或可信前收計算；5D 以最近五個常規交易觀察（不將週日薄量當完整交易日），7D 為曆日。20D 依可查歷史窗口，換月影響另揭露。缺資料標 UNAVAILABLE，不補造。

| Core input／單位 | 目前／前值 | 1D | 5D／7D | 20D／區間 | 資料時間／可用性 |
|---|---|---:|---|---|---|
| lng_jkm USD/MMBtu | 20.665 /20.740 | −0.36% | −1.31%／−1.31% | −24.66%；20.255–27.445 | 12/28 日評估代理；12/29新值 UNAVAILABLE；12/16換月不連續 |
| gas_ttf EUR/MWh | 67.110 /66.305 | +1.21% | −1.91%／−4.26% | −21.81%；63.115–87.900 | ICE連續代理12/29 10:44:40 延遲、時區未明；前收表與頁首別口徑 |
| oil_brent USD/bbl | 90.95 /90.15 | +0.89% | 前月歷史 UNAVAILABLE | 前月歷史 UNAVAILABLE | Reuters 09:01 UTC，2月前月；另見3月代理 |
| oil_wti USD/bbl | 80.92 /79.89 | +1.29% | −0.92%／−4.05% | −1.80%；75.57–88.09 | 12/29 05:13:23 vendor，時區未明；Reuters 09:01 UTC 81.07（+1.48%） |
| eu_gas_storage % full | 54.7%；620 TWh | −0.5 TWh，約−0.04pp | 5D／7D正常路徑 UNAVAILABLE | 20D範圍 UNAVAILABLE；五年季均72.1% | GIE衍生 GasAlpha，12/28 gas day，頁建於23:32 UTC；非當小時值 |

Brent 3月連續代理 88.87/87.99（+1.00%），5D −1.92%、7D −5.36%、20D −1.74%，區間82.61～96.55。與2月前月不同合約，不把兩者拼接。各能源長期分位／z-score及除EU儲量外的五年同季價差 UNAVAILABLE；20D區間為可得歷史日內高低而非長期百分位。

| 能源候選門檻 | 判定 | 依據 |
|---|---|---|
| A LNG/GAS | 未達 | JKM與TTF可得日、週幅度不足 |
| B OIL | 未達 | 兩油不到日5%、週10% |
| C 廣度 | 未達 | 雖多資產油氣同向，無一達中度門檻 |
| D 突破 | 未達 | 無伴隨中度幅度的20D突破 |
| E 儲氣 | 既有材料性候選 | −17.4pp低於季均，缺口未確認進一步擴大 |
| F 供應 | 催化劑，未量化 | 海運中斷報導，受影響流量占比未知 |

EU 7日 LNG send-out 4,221 GWh/d，去年4,065，增約3.8%；庫存不足具有季節與供給風險，提取日變化並非新的大幅跳升。美國 SPR 降至255.7m桶、商業庫存前次增加約0.828m桶。供應恢復與運價、同合約完整期限曲線資料未能獨立量化；油價週線回落，TTF下於前週水準，需求破壞不能排除。

> 能源仍是黃色背景風險，但這一時段沒有足以把價格擾動升級成新的能源／流動性警報。儲氣季節缺口是現存風險，不是每小時重新觸發。

## 跨資產確認（CROSS-ASSET CONFIRMATION）

| 資產 | 最新／前值 | Delta | 時點與限制 |
|---|---|---|---|
| UST 2Y | 4.891 /4.856% | +3.5bp | 12/29 供應商即時衍生；非官方收盤 |
| UST 10Y | 5.103 /5.036% | +6.7bp | 10:10 UTC MarketWatch 5.101；Tradeweb早盤5.091 |
| UST 30Y | 5.509 /5.438% | +7.1bp | 12/29 盤中 |
| 10Y−2Y；30Y−10Y | 21.2bp；40.6bp | +3.2bp；+0.4bp | 非同秒，估算 |
| 10Y實質／breakeven | 2.87%；約2.17% | 最新日值，當日未知 | FRED 12/24與名目同期 |
| DXY | 106.39 /106.40 | −0.01% | 供應商表；前值非頁首基期 |
| USDJPY / EURUSD | 162.77/162.76；1.0676/1.0669 | +0.01%；+0.07% | 盤中；carry 無同步急變 |
| USDTWD | 33.025 /33.031 | TWD升0.018% | CBC 12/29收盤 |
| Gold Feb | 3620.15 /3603.10 | +0.47% | 盤中期貨 |
| HY OAS／SOFR | 3.53 /3.55%；4.22 /4.19% | −2bp；+3bp | 12/24，當日新值 UNAVAILABLE |
| MOVE／VIX | MOVE89附近；VIX15.92 /15.43 | MOVE前收較高；VIX+0.49 | MOVE二級估計88.69–89.67有差；VIX盤前 |
| SPX／Nasdaq／SOX | 7418.97 /25090.63 /9825.07 | −0.16%／−0.38%／+0.84% | 12/28現貨收盤 |
| ES Mar／NQ Mar | 7474.25 /28133.75 | −0.08%／−0.18% | 12/29盤前期貨，時間非同秒 |
| Nikkei／KOSPI | 60,755.81／5,238.44 | +1.35%／+1.93% | 12/29亞洲收市 |
| Shanghai／HSI | 3562.50／22496.09 | +0.25%／+0.50% | 12/29收市資料 |
| TAIEX／TPEx | 38,774.44／300.75 | +2.39%／+4.11% | 台灣收盤、非晚間即時 |

海外公債賣壓在美國以外亦可見：MarketWatch 10:10 UTC Bund 3.337%、+5.7bp，Gilts 5.117%、+8bp。股指期貨僅微弱，DXY近持平；信用新值落後。這比較符合折現率與部分資產風險溢酬變動，而非已確認全球美元流動性（Liquidity）危機。

## 證據與反向證據（EVIDENCE VS COUNTER-EVIDENCE）

| 論點 | 支持證據（FACT / EXPECTATION） | 反向證據 | 判讀 |
|---|---|---|---|
| 記憶體增速觸頂風險 | TrendForce同季NAND預估下修；DDR4晚段跌；SanDisk消費端展望轉弱 | Micron指引、server DRAM上漲，企業SSD持平 | 局部材料性，信心中高 |
| AI全面需求翻轉 | 12/23研調下修AI伺服器增幅、地區管制 | WSTS、SEMI、台灣外銷訂單、北美需求與Micron指引 | 尚不成立 |
| 債券供給或通膨衝擊 | 長端走高、歐美債同跌，前次標售較弱 | 股債定價受年底薄量及風險偏好影響；實質與BE未同步核 | 監測但不另展開警報 |
| 台灣資金出逃 | 外資期貨淨空增加 | 現貨淨買、台幣小升、廣度強 | 不成立 |
| 能源再通膨加速 | 歐洲儲庫低、海運疑慮、油上升 | 週線油氣回落，日幅不及門檻，LNG send-out增加 | 既有風險未升級 |

FACT 僅含已發表報價、已發布規則／公告、已披露財報；EXPECTATION 是研究機構預測及公司指引，彼此不可混成市場共識；INFERENCE 為我們對傳導的判斷。媒體轉載 TrendForce 不算第二家獨立預測。本輪依 SanDisk 管理層說法、獨立券商 Kiwoom 12/14報導和現貨報價作方向支持，不宣稱已獨立驗證 −3～8% 數值。

## 台灣傳導（TAIWAN TRANSMISSION）

| 傳導通道 | 觀察 | 機制 | Horizon |
|---|---|---|---|
| 估值 | 大盤+2.39%，記憶體股反彈 | 長率高檔＋未來ASP增速放緩使峰值獲利倍數敏感 | 即時 |
| 外需 | 11月外銷訂單1309.8億美元、年增79.4%；11月出口927.3億、+44.8% | 北美 AI 訂單支撐；消費端與中國新採購可能分歧 | 數週至1–3季 |
| 金融條件 | 公債升息壓力、HY落後未擴 | 高槓桿／高庫存企業短期融資成本敏感 | 即時／數週 |
| 匯率 | 台幣33.025；外資現貨+224.44億 | 美元進口成本、出口折算及資金流方向不唯一 | 即時／數週 |
| 日本／中國放大器 | BOJ1.5%、中國工業利潤分化／科技仍強 | 設備供應與日圓融資、消費電子、當地CSP及規則影響不同 | 數週至1–3季 |
| 能源 | LNG、油及歐洲儲量壓力 | 台灣 LNG／電力、進口能源與TWD；電力密集製造與運輸成本 | 數週至1–3季 |

台股廣度：832漲、167跌、73平，40家漲停、0跌停；上市半導體 +1.88%、全市場半導體 +3.89%。外資現貨+224.44億、投信+80.55億、三法人合計+378.42億（交易所窄口徑，不含鉅額等）；外資台指期淨空101,994口，增加3,362口。現貨與期貨皆按各自口徑，不推定為同一資金的策略。

TSMC 2330收2140元，ADR前一美股交易日348.03美元，按台幣33.025及一ADR代表5股，約7.4%非同步溢價。不得視為同時點套利或明日開盤預測。

## 產業／股票敏感度（INDUSTRY / EQUITY SENSITIVITY）

| 產業／代表性公司 | 主要變數 | 風險與緩衝 |
|---|---|---|
| conventional DRAM（南亞科等） | ASP、出貨量、產品轉型、庫存與長約 | 漲勢放緩不等於營收即跌；需公司新指引 |
| specialty DRAM／NOR（華邦電、旺宏等） | 特定應用、節點、利用率 | 與NAND wafer不同市場，不能直接套用NAND跌幅 |
| NAND 控制器及模組（群聯、模組廠） | 庫存成本、客戶需求、產品組合 | 高價庫存承壓與低價補貨均可能；方向取決於淨庫存曝險 |
| AI伺服器、先進製程、封裝 | 北美／中國訂單、HBM、CapEx | 高階需求仍強，管制可能延遲訂單；不能等同消費型價格 |
| 台塑化、航運、電力密集產業 | Brent、LNG、運價、匯率、電價 | 成本、轉嫁、避險不同；未有公司級獲利結論 |

12/29 南亞科+6.48%、華邦電+5.18%、旺宏+4.12%、群聯+8.18%，威剛−4.57%（盤後媒體與市場報價）。這些是已收盤股價，而非對18:10晚間現貨報價的反應；股價上升既不能證明基本面完全修復，也不支持當日整體記憶體風險已同步擴散。

## 市場週期 vs 基本面週期

市場週期（Market Cycle）呈現修復：台股廣度改善、外資現貨買超。債券走高反映高名目折現率的背景，局部股價大漲未必代表估值風險解除。

基本面週期（Fundamental Cycle）不能用單一股價代替。記憶體供需分化有價格與公司端證據，尤其傳統 NAND／消費端；先進邏輯、HBM 與資料中心實體需求仍有獨立反證。第一季合約變化尚未實現，保留「趨勢形成候選」，本輪正式判定 TACTICAL。

## 分類與風險燈號變化（CLASSIFICATION & RISK LIGHT DELTA）

**YELLOW → YELLOW｜TACTICAL｜觸發訊號：memory_cycle**

- Growth vs Inflation：部分消費需求風險，非廣義通膨再起；能源與核心PCE雙向檢視。
- Discount rate vs Funding：長端壓力較清楚，美元 funding／信用同步惡化證據不足。
- Global vs Sector：記憶體與遞延估值局部風險，非全面 risk-off。
- Market vs Fundamental：股價修復與預測下修分開；反證仍有效。
- Persistence／Breadth：跨週消費端疲弱，晚間一個現貨品類再跌；尚無全部記憶體及AI需求共振。
- Taiwan：以成本、訂單、庫存、長約及估值分層。沒有至少兩項獨立市場指標同步顯著惡化，不升橘或紅。

## 情境矩陣（SCENARIO MATRIX）

| 情境 | 條件 | 台灣傳導 | 燈號 |
|---|---|---|---|
| 基準 | 消費 NAND 跌價、DRAM漲幅放慢、企業端維持 | 個別庫存／盈利預期分歧，AI供應鏈仍有支撐 | YELLOW |
| 下行 | server DRAM／enterprise SSD合約亦跌，CSP及公司指引下修；利差與外資同時轉差 | 訂單、估值、存貨跌價與融資共同施壓 | ORANGE候選 |
| 改善 | 消費庫存去化、報價穩定、北美需求完全吸收供給 | 盈利預估穩住，估值壓力緩和 | YELLOW；待持續確認 |
| 壓力尾端 | 多家族政策、信用與需求危機共振、核心反證失效 | 跨產業外需及金融條件同時惡化 | RED僅條件成立後 |

## 下一確認條件（NEXT CONFIRMATION）

- 今晚美股正式交易：追蹤 MU、SNDK、SOX、VIX 與標普相對走勢；美債7年標售結果、實質率及最新HY/IG利差。
- 12/30～12/31：Fed 會議紀要、ECB貨幣數據、初領失業及中國 PMI；核對官方發布時間。
- 1月：韓國實際出口、台灣外銷訂單、記憶體1Q合約報價、終端庫存及客戶訂單；台積電1/14財報及管理層指引。
- Kill／升級：兩至四週內消費現貨與合約價共同改善且訂單回升即撤銷本警報；若企業級產品及公司指引同步下修，加上信用或外資顯著惡化，再評估提升風險燈號。

## SOURCE AUDIT

| Source／URL | 觀察日期與性質 | 核驗用途／限制 |
|---|---|---|
| [TrendForce 12/29 memory outlook](https://www.trendforce.com/presscenter/news/20261229-13376.html) | 12/29 公開研調 | 1Q27預測，非實際合約 |
| [TrendForce 11/19 NAND](https://www.trendforce.com/presscenter/news/20261119-13314.html) | 11/19 同機構預測 | 1Q27舊區間、4Q26修訂 |
| [TrendForce 9/30](https://www.trendforce.com/presscenter/news/20260930-13258.html) | 9/30舊預測 | 跨季度增速對照 |
| [TrendForce DRAM Spot](https://www.trendforce.com/price/dram/lpddr_spot) | 12/29 18:10 Taipei | 今日晚段與14:40比較；非股價 |
| [TrendForce NAND Spot](https://www.trendforce.com/price/flash/memCard_spot) | 最新核得12/21 14:40 | 明示非19:00新值 |
| [TrendForce 12/23 memory report](https://www.trendforce.com/research/download/RP261223FW) | 12/23付費內容頁摘要 | 方向先已出現；12/29公開量化，非全新概念 |
| [SanDisk 12/10管理層會議逐字稿](https://stockanalysis.com/stocks/sndk/transcripts/803764-barclays-24th-annual-global-technology-conference/) | 管理層說法，第三方轉錄 | 消費端弱、北美資料中心強；非同數值預測 |
| [Kiwoom 12/14研究報導](https://tollbit.theregister.com/a/5316466) | 券商意見經媒體轉述 | 獨立方向交叉，原研究全文未取得 |
| [Micron 12/17財報及指引](https://investors.micron.com/news/press-release/2026/Micron-Technology-Inc--Reports-Record-Results-for-the-First-Quarter-of-Fiscal-2027/) | 公司官網 | 反證高階需求與獲利 |
| [BIS Remote Access rule](https://www.bis.gov/press-release/bis-issues-rule-addressing-remote-access-american-super-intelligence-technology)／[FAQ](https://www.bis.gov/media/documents/faq-12.1.2026.pdf) | 11/19生效、12/1說明 | 規則≠實際全面訂單取消 |
| [TrendForce AI server 12/23](https://www.trendforce.com/presscenter/news/20261223-13370.html) | 2027/28預測 | 管制、出貨增幅調整 |
| [WSTS 秋季預估](https://www.wsts.org/76/Global-Semiconductor-Market-More-Than-Doubles-to-18T-in-2026-Projected-to-Reach-26T-in-2027) | 12/1預測 | 記憶體及邏輯需求 |
| [SEMI Q3設備](https://www.semi.org/en/semi-press-release/global-semiconductor-equipment-billings-increased-45-percent-year-over-year-in-q3-2026-semi-reports) | 12/3季度實績 | CapEx供應鏈反證 |
| [TSMC Q4業績頁](https://investor.tsmc.com/english/quarterly-results/2026/q4)／[CNA價格回應](https://www.cna.com.tw/news/afe/202612290042.aspx) | Q4指引、12/29公司回應 | 價格傳聞不獲確認 |
| [Census Advance indicators](https://www.census.gov/econ/indicators/current/index.html) | 12/28實績 | 商品逆差、庫存；修訂 |
| [BEA November PCE](https://www.bea.gov/sites/default/files/2026-12/pi1126.pdf) | 12/23實績 | 消費與核心/全部通膨 |
| [BLS December calendar](https://www.bls.gov/schedule/2026/12_sched_list.htm) | 官方日程 | 就業新值等待 |
| [Fed Calendar](https://www.federalreserve.gov/newsevents.htm)／[FOMC](https://www.federalreserve.gov/monetarypolicy/fomccalendars.htm) | 最新首頁；舊日曆有衝突 | 12/30紀要，臨近再核 |
| [H4.1](https://www.federalreserve.gov/releases/h41/current/)／[H8](https://www.federalreserve.gov/releases/h8/current/) | 12/28公布週資料 | 準備金、銀行貸款 |
| [SOFR](https://fred.stlouisfed.org/series/SOFR)／[HY OAS](https://fred.stlouisfed.org/series/BAMLH0A0HYM2)／[Real yield](https://fred.stlouisfed.org/series/DFII10) | 最新12/24，19:00新資料待發 | 非即時資金和信用指標 |
| [Treasury auctions](https://fiscaldata.treasury.gov/datasets/treasury-securities-auctions-data/) | 12/28標售 | 7Y待發布 |
| [UST2Y](https://www.investing.com/rates-bonds/u.s.-2-year-bond-yield-historical-data)、[10Y](https://www.investing.com/rates-bonds/u.s.-10-year-bond-yield-historical-data)、[30Y](https://www.investing.com/rates-bonds/u.s.-30-year-bond-yield-historical-data) | 12/29盤中 | 非同秒、非官方收盤 |
| [MarketWatch 10:10 UTC](https://www.marketwatch.com/livecoverage/stock-market-today-dow-sp500-nasdaq-mixed-cautious-tech-rally-bond-yiields-jump/card/treasury-yields-jump-as-investors-eye-more-fed-hikes-XnyF9cIv4orbyM9umPE8) | 12/29盤前 | 美歐債與Fed定價 |
| [WSJ Tradeweb](https://www.wsj.com/finance/jgbs-decline-amid-mild-risk-on-sentiment-3a9e0f32) | 12/29早盤 | 獨立跨國債券確認 |
| [DXY](https://www.investing.com/indices/usdollar-historical-data)、[JPY](https://www.investing.com/currencies/usd-jpy-historical-data)、[EUR](https://www.investing.com/currencies/eur-usd-historical-data)、[gold](https://www.investing.com/commodities/gold-historical-data) | 12/29盤中 | 供應商時間、基期差異 |
| [ES](https://www.investing.com/indices/us-spx-500-futures)、[NQ](https://www.investing.com/indices/nq-100-futures)、[VIX](https://www.investing.com/indices/volatility-s-p-500) | 12/29盤前 | 非美股現貨收盤 |
| [JKM](https://www.investing.com/commodities/lng-japan-korea-marker-platts-futures-historical-data) | 12/28評估 | 最新日代理、換月差 |
| [TTF](https://ng.investing.com/commodities/ice-dutch-ttf-gas-c1-futures-historical-data) | 12/29延遲 | 歷史表／頁首差異 |
| [Brent](https://www.investing.com/commodities/brent-oil-historical-data)／[WTI](https://www.investing.com/commodities/crude-oil-historical-data) | 12/29代理 | Brent 3月並非前月 |
| [Reuters oil](https://www.reuters.com/business/energy/oil-edges-up-hormuz-attacks-stoke-supply-concern-2026-12-29/) | 09:01 UTC報價 | 前月油價、供給疑慮 |
| [GasAlpha GIE衍生](https://gasalpha.com/eu-storage) | 12/28 gas day | EU儲氣及季均；AGSI+完整序列未取得 |
| [TWSE](https://www.twse.com.tw/exchangeReport/MI_INDEX?response=html&type=ALLBUT0999)／[BFI82U](https://www.twse.com.tw/fund/BFI82U?response=html) | 12/29官方收盤 | 廣度、現股買超 |
| [TAIFEX](https://www.taifex.com.tw/cht/3/futContractsDate)／[CBC](https://www.cbc.gov.tw/tw/lp-645-1.html) | 12/29官方 | 期貨淨部位、匯率 |
| [記憶體股盤後](https://news.ustv.com.tw/content/%E8%A8%98%E6%86%B6%E9%AB%94%E6%A6%82%E5%BF%B5%E8%82%A1) | 12/29報價 | 反向股價證據 |
| [MOEA訂單報導](https://focustaiwan.tw/business/202612220020)／[TIER](https://english.tier.org.tw/eng_forecast/monthly.aspx?gid=8fedd77f-54c6-4ac3-9d74-24172efc80ac) | 11月、12月公布 | 訂單、出口與產業分化 |
| [韓國Reuters調查](https://www.reuters.com/world/asia-pacific/south-korea-december-exports-seen-rising-879-chip-boom-endures-2026-12-29/) | 12/29預測 | 1/1實績未發布 |
| [NBS 11月工業利潤](https://www.stats.gov.cn/sj/zxfbhjd/202612/t20261227_1966160.html) | 12/27統計 | 搜尋摘錄；本次直開受限，降低信心 |
| [BOJ意見](https://www.boj.or.jp/en/mopo/mpmsche_minu/opinion_2026/opi261218.pdf)／[Reuters Japan](https://www.reuters.com/markets/asia/japan-november-factory-output-edges-up-02-month-on-month-2026-12-28/) | 12/28公布 | 內需與BOJ政策分化 |
| [NDC CNA](https://focustaiwan.tw/business/202612280018)／[中研院 CNA](https://focustaiwan.tw/business/202612290010) | 12/28、12/29 | 領先回落、GDP預測 |

限制：2026-12-29 19:00 非美股收巿、無同時點實質殖利率、期限溢酬、信用／美元基差以及 JKM 新日評估；能源歷史分位、部分前月20D、歐儲7D正常軌跡仍不可得。公司未公開實際客戶訂單、長約明細與品類庫存無法量化。不把研究機構估計視為實績，不使用缺失欄位推論安全或獲利。完整研究掃描已進行；資訊限制保留。

## 結論（BOTTOM LINE）

> 本輪最重要的不是「記憶體價格全面崩盤」，而是 NAND 同季價格預估再下修，DDR4 較早時點再走低，消費端與高階 AI 需求分化更清楚。台股強勢反彈仍不足以消除庫存／議價風險，但未見全球信用或美元流動性與股票同步惡化，因此維持 YELLOW、TACTICAL。

持續驗證公司實際合約、訂單及獲利指引；不將單一預測、反彈或市場波動升格為制度轉折。
<<<REPORT_END>>>
