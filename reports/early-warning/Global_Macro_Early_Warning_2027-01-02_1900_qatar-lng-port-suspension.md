<<<REPORT_BEGIN>>>
---
research_status: COMPLETE
report_type: MACRO_TAIWAN_EARLY_WARNING
run_id: MTW-20270102-1900-qatar-lng-port-suspension
generated_at_taipei: 2027-01-02T19:09:39+08:00
coverage_start_taipei: 2027-01-02T18:00:00+08:00
coverage_end_taipei: 2027-01-02T19:00:00+08:00
report_name: Global Macro Early Warning
title: Global Macro Early Warning｜卡達能源業者暫停港口營運，LNG交付與輸入性通膨風險升高
format_version: 2
trigger_status: TRIGGERED
risk_light: YELLOW
classification: TACTICAL
slug: qatar-lng-port-suspension
---
# Global Macro Early Warning｜卡達能源業者暫停港口營運，LNG交付與輸入性通膨風險升高

## 核心警報摘要（EXECUTIVE TAKE）

> 卡達能源業者已確認暫停港口營運，供應風險由一般通行安全疑慮轉成具體營運措施。週末油價代理再次上升，但正式天然氣、債券與信用市場尚未開市，因此維持 YELLOW，並非認定全面能源斷供。

- 公司聲明經 Reuters、WSJ 與 The Times 交叉核對；這是本輪新識別的營運措施，而非本輪才發生的事件。實際延誤貨量、已取消貨量及復工日期尚不可得。
- 兩家不同週末交易場所反映更高油價風險溢酬；同時科技與亞洲指數代理仍偏弱，但尚未確認新一波信用緊縮。
- 歐洲庫存顯著低於季節平均，亞洲與歐洲替代 LNG 採購可能重新競價；近期天然氣價格原先回落，不能把週末油價代入 JKM 或 TTF。
- 台灣長約與供應來源分散能緩衝，但能源進口、台電／中油成本及科技製造毛利率需重新檢驗。沒有實際供電不足的證據。

## 訊號變化總覽（SIGNAL DELTA）

| 訊號 | 前值→目前 | 方向／Delta | 嚴重度 | 信心 | 跨資產確認 | 台灣關聯 |
|---|---|---|---|---|---|---|
| energy_inflation | 通行安全疑慮→公司確認港口營運暫停 | ↘ 惡化 | 4/5 | 中高；貨量低 | 兩油代理及IG；正式市場未開 | LNG、電力及輸入成本 |

### Signal #1｜能源供應營運中斷與價格風險

**Severity 4/5｜Confidence 中高｜TACTICAL｜Risk Light：YELLOW → YELLOW**

- **FACT**：QatarEnergy 公司聲明證實暫停港口營運。Reuters轉載與WSJ報導確認同一聲明；The Times另有公司公開訊息轉述。並非三個獨立的供給事件。聲明報導已於台北17時段出現，本輪才完成該項交叉核驗。
- **Raw**：兩油週末代理同向上升；交易場所自己前值與正式結算分開。天然氣及正式債券無新的成交資訊。
- **Market expectation**：ACER冬季情境與產業分析預測供應恢復，但新措施降低這些情境的可信度；沒有可驗證的新共識或市場實際交付量。
- **INFERENCE**：若營運暫停延續，替代貨源競價將推升進口成本與通膨風險，並壓縮能源進口國實質所得。風險方向為 ↘，不是因價格單獨上升而判定。
- **反證**：歷史供給已大幅減少、非所有原名目產能都在運作；短暫停港可能只造成遞延，不能直接當作永久生產損失。
- **觸發**：營運措施屬質變，配合兩個不同週末交易場所的油價方向確認，足夠 MATERIAL；目前信用、官方匯率及正式天然氣均無新交易，因此不升級。

#### 機制

ACER 2026年10月冬季情境估計，1月全球 LNG 供應在未恢復與恢復情境分別為56.40及62.98 bcm/月，差6.58 bcm（約11.7%相對未恢復情境）。這是**原始情境差**，不是本次新增損失。

MEES引Kpler估計2026年卡達出口30.5Mt，約2.54Mt/月的年度平均，已反映去年的重大減產。用年度數據估量一個月毛曝險，不代表本月實際出貨、可用產能或中斷率。不能把歷史減產與這次營運暫停重複相加。

目前實際新增受影響貨量、有效運能比例與替代貨量都 UNAVAILABLE；相對原有名目產能的17%歷史受損亦不可直接當成新事件規模。沒有足夠資料為單一設施列使用中產能或即時物流數據。

#### 市場定價

| 觀測 | 參考值 | 本輪最新 | Raw變化 | 性質／時間 |
|---|---:|---:|---:|---|
| WTI代理 | 80.625 | 89.328 | ↑10.79% | 1/2 18:45台北；perp |
| Brent代理 | 90.099 | 98.458 | ↑9.28% | 同上；perp |
| IG WTI | 自身基準 | +10.95% | ↑ | 本輪讀取；未示精確時間 |
| Gold代理 | 3573.50 | 3557.90 | ↓0.44% | 同上；perp |
| NDX代理 | 27259 | 26751 | ↓1.86% | 18:40台北 |
| SPX代理 | 7263.30 | 7163.20 | ↓1.38% | 18:40台北 |

同一平台油價對照上一小時的價格，WTI 88.003→89.328（+1.51%）、Brent 97.269→98.458（+1.22%）。IG獨立交易場所亦指向上漲，但未顯示更新時間，僅當方向支持，不能解釋成交量或正式開盤幅度。

#### 反向證據

1. 先前亞洲需求較弱、採購庫存與換月效應曾使 JKM、TTF 月度回落；若需求受抑，價格上升不一定長久。
2. 美國 EIA 最新天然氣庫存3,576 Bcf、較前週−79 Bcf，仍高於五年均值3,316 Bcf；原油庫存增加約496萬桶。油氣各有獨立平衡。
3. 歐洲 LNG 七日送出4,312 GWh/d，相較去年4,165增加；這是緩衝證據，不是新卡達供應恢復證明。
4. 中東舊不可抗力與歐洲去俄氣措施早已存在。新增營運暫停不能視為全部既有供給再次消失。當前運價、保費及週末正式遠期曲線 UNAVAILABLE。
5. 金週末代理未同向上漲，信用利差無新成交，股票代理相較上一小時未全面加速。這不支持把價格波動當成全面 funding crisis。

#### 台灣傳導

能源署2025年統計中，卡達與澳洲各占約34%台灣LNG進口、美國約10%，中長約約79%。這是歷史曝險而非今日實際交付。S&P Global報導東北亞採購持續分散，台電估2027年用氣19,866百萬立方公尺，2026年19,744。

若短期供應遞延，首先是備用採購與液化天然氣價格風險；若延續數週，調度成本、企業電價與輸入性通膨風險才有較明確傳導。沒有依據推斷台灣特定儲備港、某艘貨輪或單一公司現有庫存。

#### 下一確認條件

> 首要確認公司復工、已取消／遞延出貨的合計量與替代供應，而非把週末油價視為星期一的正式價格。

- 1/4 正式 JKM、TTF、Brent、WTI 及近遠期曲線是否同向。
- 觀察2Y、10Y real、breakeven、DXY、MOVE、HY/IG OAS及亞洲股市廣度。
- 能源署及中油有無新增交貨、採購、調度與電價公告。未有證據前維持情境分析。
- Kill：營運恢復、交付正常且正式油氣風險溢酬消退；若只價格回落而企業交付仍停，不能宣告供應風險結束。

## 為何重要（WHY IT MATTERS）

1. **Data/Policy**：從安全疑慮進入公司直接營運措施，實際貨量仍待確認。
2. **Rates/FX/Credit/Liquidity**：替代採購提高價格、油氣成本改變通膨預期；若折現率和信用同惡化，才確認跨市場金融緊縮。
3. **Sector/Flows**：油氣進口國、能源密集族群及高久期科技更敏感。能源生產與運輸企業並非同方向受益。
4. **Earnings/Valuation**：能源支出增加可能壓縮毛利率（Gross Margin），但AI訂單（Order）強度與長約具反向作用。
5. **Taiwan**：匯率與備用採購先影響金融價格，成本轉嫁及外需才是數月至季度的基本面結果。

## 總經與政策細節（MACRO / POLICY DETAIL）

### ENERGY5 完整觀測

| core input（單位） | latest / prior | 1D / 5D / 7D | 20D / H-L | 前20日z /百分位 | 時間／可用性 |
|---|---|---|---|---|---|
| lng_jkm USD/MMBtu | 20.585 /20.300 | +1.40% /−1.67% /−0.75% | −25.0% /27.445–20.255 | 約−1.06 /15% | 12/31 assessment proxy；非小時成交 |
| gas_ttf EUR/MWh | 66.649 /63.907 | +4.29% /+0.22% /+4.40% | −23.85% /87.9–63.1 | 約−0.88 /20% | 12/31 Feb近月；今日無新成交 |
| oil_brent USD/bbl | 90.33 /84.32 | +7.13% /+2.13% /+2.39% | −5.24% /96.55–82.61 | 約+0.42 /70% | 12/31 近月換約，非週末tick |
| oil_wti USD/bbl | 80.87 /76.36 | +5.91% /−0.52% /−0.07% | −7.04% /88.09–75.57 | 約+0.02 /40% | 12/31正式收盤 |
| eu_gas_storage % | GIE54.35%；GasAlpha54.3% /約54.44% | −0.09pp；5D約−0.43pp；7D約−0.44pp | UNAVAILABLE | UNAVAILABLE | 1/1 06:00；GasAlpha 1/1 gas day |

E1–E4本輪重新讀取。

20D窗口使用12/2–30的20個交易日，排除12/25及1/1休市占位；5D比較12/23，7D比較12/24。

Z為前20交易日收盤樣本的母體標準差，百分位為較低收盤占比。

JKM 12/16換月造成跳價，Brent近月換約前值不同供應商84.32/87.03，跨約變幅不能當固定合約價格衝擊。價格五年同季歷史區間 UNAVAILABLE。

GIE本輪快照615.48 TWh、54.35%，前次讀取同一觀測日54.27%／614.52 TWh，應視資料補報／快照差，非新一小時注氣。

GasAlpha 615 TWh與GIE相近，1日−1 TWh、去年同期−7.2pp、5年平均−17.1pp（71.4%）。

5D與7D為先前可比日近似；20日歷史分布、正常7D季節路徑不可得。當季五年差已遠大於門檻，**存量脆弱性既有，而非今日才跨線**。

### ENERGY門檻裁定

| 門檻 | 檢查 | 結論 |
|---|---|---|
| A 氣價 | JKM +1.40%、TTF+4.29% | 最新正式1D/5D未達 |
| B 油價 | 正式Brent+7.13%、WTI+5.91% | 舊MATERIAL，週末代理更大但非正式 |
| C 廣度 | 兩油同向，獨立IG方向，營運公告 | 正式12/31既有；本輪代理方向支持 |
| D 突破 | 代理高於正式前20日高 | 不同工具不可直接判正式突破 |
| E EU storage | −17.1pp對五年 | 既有MATERIAL；新7日正常差未知 |
| F 供應 | 公司確認停港 | 事件確認，新增實際loss未知，禁止機械升級 |

### 12 Signal Families／21 canonical signals 研究物件

以下每個訊號均保留目前/前值、預期與修訂、變速、持續性、廣度、市場反應、機制、證據/反證、台灣傳導、嚴重度、信心、確認與失效。

除能源外，其餘均為最新已收盤或已公布的背景，不另展開警報卡、不把休市資料當新變化。FACT 指觀測與來源；預期與推論分列。缺少正式逐時更新的市場確認降低信心。

**us_growth_momentum｜Growth｜Severity 2/5｜信心中**

- 事實／變化：無新正式數據；目前／前值：Q3 GDP 4.3% / 2.2%；Q4 GDPNow 0.8% / 1.5%。預期／修訂：GDPNow非共識；Q3私人需求5.5%前5.8%修訂；變速：Q4 nowcast−0.7pp。
- 持續／廣度：季度分化；私人需求仍高、調查降溫。跨資產及市場反應：SPX代理−1.38%非GDP反應。
- 推論與機制：供應成本可能侵蝕實質所得。證據：U3 U4 U18；反證：Q3強、實質消費+0.3%。
- 台灣：外需與獲利1–3季。下一確認：1/5 ISM、1/8就業；失效：GDPNow與新訂單回升。

**us_inflation_momentum｜Inflation｜Severity 2/5｜信心中**

- 事實／變化：無新PCE；能源再通膨為獨立鏈；目前／前值：11月核心0.2% /0.3%；3.4% /3.3% yoy。預期／修訂：共識與修訂最新未獲；變速：月率−0.1pp、年率+0.1pp。
- 持續／廣度：核心月率單期改善；能源和核心不同步。跨資產及市場反應：BE 2.20%此前2.16%；無週末實質曲線。
- 推論與機制：較慢核心抑制折現率，但能源衝擊可抵消。證據：U3 U1 U2；反證：年率仍黏；能源成本未反映。
- 台灣：匯率及估值數週。下一確認：下期CPI/PCE、BE；失效：核心加速抹去改善。

**labor_market_cooling｜Labor｜Severity 2/5｜信心中**

- 事實／變化：無新就業發布；目前／前值：NFP−6k/144k；初領188k/182k。預期／修訂：初領共識188–190k、前181k修182k；變速：初領+6k。
- 持續／廣度：單週，四週均值186250/184500；NFP弱但初領未急升。跨資產及市場反應：正式2Y休市。
- 推論與機制：溫和降溫降低升息壓力；衰退才損害外需。證據：U5 U6；反證：失業率4%、初領不高。
- 台灣：外需1–3季。下一確認：1/8 NFP、工時、續領；失效：就業與工時持續回升。

**fed_policy_tightening｜Fed / Monetary Policy｜Severity 3/5｜信心中高**

- 事實／變化：無新Fed決議；目前／前值：12月利率4–4.25%；2027 SEP4.6/4.1。預期／修訂：市場1月升25bp預期約85–87%，週末更新不可得；變速：SEP +0.5pp。
- 持續／廣度：12/30紀要延續；多數支持再升息。跨資產及市場反應：12/31 2Y+15bp。
- 推論與機制：能源價格推升預期利率；核心月率降溫反向。證據：U7 U1 U3；反證：尚無新官員定價；核心月率降。
- 台灣：TWD、科技估值即時至數週。下一確認：Fed定價與1/27決議；失效：核心降溫且期貨減少升息。

**rates_shock｜Rates / Term Premium｜Severity 3/5｜信心高於已收盤；本輪低**

- 事實／變化：正式市場休市；目前／前值：2Y4.98/4.83；10Y5.21/5.06；30Y5.59/5.47；real10Y3.01/2.90。預期／修訂：當日市場共識不可得，官方曲線非成交單；變速：2Y/10Y+15bp、30Y+12bp、real+11bp。
- 持續／廣度：12/31同升非新tick；名目、實質同升；2s10s23bp。跨資產及市場反應：SPX與SOX下跌；週末僅代理。
- 推論與機制：實質折現率升壓縮估值。證據：U1 U2 U18；反證：信用未廣泛確認。
- 台灣：估值即時。下一確認：1/4 2Y/10Y/BE/MOVE；失效：殖利率回落且股市恢復。

**gold_treasury_divergence｜Rates / Term Premium｜Severity 2/5｜信心中低**

- 事實／變化：金週末代理持平附近；目前／前值：金3557.90/3573.50；12/31現貨3575.4/3525.1。預期／修訂：非正式現貨；共識無；變速：−0.44%代理；前時3557.6。
- 持續／廣度：金與殖利率歷史同升，週末金小跌；避險不一致。跨資產及市場反應：油升金不升。
- 推論與機制：通膨尾端與實質利率拉鋸非 funding證明。證據：M1 U1 U17；反證：金未同步上漲。
- 台灣：估值即時。下一確認：正式金、實質率、DXY；失效：一致避險資金未出現。

**usd_liquidity｜Liquidity / Market Plumbing｜Severity 2/5｜信心中**

- 事實／變化：無新H4.1；目前／前值：平均準備金2962.022/2950.373bn，TGA925.189/872.525bn。預期／修訂：無共識，點值與均值非同口徑；變速：平均+11.649bn；點值−51.784bn。
- 持續／廣度：年末季節性；SOFR4.20/4.21；SRF20.5bn。跨資產及市場反應：休市無新回購。
- 推論與機制：資金成本或TGA抽離可放大折現率。證據：U8 U14 U15；反證：均值增加且SOFR平穩。
- 台灣：金融條件數週。下一確認：下次H4.1、repo、SOFR-IORB；失效：跨年回復且無續升。

**credit_cycle｜Credit / Bank Credit｜Severity 2/5｜信心中**

- 事實／變化：正式利差尚未更新；目前／前值：HY3.56/3.51%；IG0.96/0.96%。預期／修訂：12/31利差不可得；變速：HY+5bp；IG持平。
- 持續／廣度：單一最新日非危機；IG不確認。跨資產及市場反應：LQD−1.07%、HYG−0.66%混入duration。
- 推論與機制：能源成本削弱借款人現金流。證據：U10 U11 U17；反證：IG持平。
- 台灣：信用融資數週。下一確認：HY/IG同擴+融資壓力；失效：利差回落。

**bank_credit_tightening｜Credit / Bank Credit｜Severity 2/5｜信心中**

- 事實／變化：無新調查；目前／前值：11月銀行信用9.8/6.3；C&I9.6/11.8；10月SLOOS小企業收緊。預期／修訂：H8年化口徑，非月增；共識不適用；變速：C&I−2.2pp。
- 持續／廣度：月度分化；大小企業相異。跨資產及市場反應：無新銀行股/利差。
- 推論與機制：高利率與成本可減緩放款。證據：U9 U12；反證：總信用仍增加。
- 台灣：金融條件1–3季。下一確認：H8、下輪SLOOS；失效：標準放鬆與信貸擴張。

**treasury_supply_stress｜Fiscal / Treasury Supply｜Severity 3/5｜信心中**

- 事實／變化：無新拍賣；目前／前值：7Y4.985% vs WI4.971%，bid-cover2.30/2.43；2Y2.47/2.65；5Y2.26/2.37。預期／修訂：尾差1.4bp，非宏觀共識；變速：長債需求折價。
- 持續／廣度：多期限但既有；間接認購下降。跨資產及市場反應：12/31長端上升。
- 推論與機制：期限溢酬可與通膨同向。證據：U13 U1；反證：未證明交易失序。
- 台灣：折現率即時至數週。下一確認：1/4起新拍賣與repo；失效：cover回升、尾差縮。

**fx_funding_stress｜FX / Global Dollar｜Severity 3/5｜信心中低**

- 事實／變化：無正式新匯率；目前／前值：DXY107.44/107.00，JPY162.55，EUR1.0544，USD/TWD33.088/33.050。預期／修訂：基差/交叉貨幣swap未得；變速：DXY+.41%、TWD−0.11%。
- 持續／廣度：非新交易日；JPY弱、TWD弱。跨資產及市場反應：SOFR平穩、信用未確認。
- 推論與機制：油進口與美元升雙重成本。證據：U17 T3 U15；反證：無跨幣基差危機。
- 台灣：匯率即時。下一確認：正式DXY、USD/TWD、基差；失效：美元轉弱與資金回流。

**energy_inflation｜Commodities / Inflation Chain｜Severity 4/5｜信心高：公告；中：市場方向；低：實際損失**

- 事實／變化：卡達能源確認港口營運暫停；週末兩油再升；目前／前值：正式JKM20.585、TTF66.649、Brent90.33、WTI80.87；GIE54.35%；代理89.328/98.458。預期／修訂：實際新損失、恢復時間與市場共識UNAVAILABLE；供應商修訂見表；變速：代理WTI+10.79% Brent+9.28%，較上一小時約+1.51/+1.22%。
- 持續／廣度：已持續數小時；營運限制新確認，持續期未知；兩油與供給證據，氣價尚未開市。跨資產及市場反應：股票代理弱，IG+10.95%同向。
- 推論與機制：營運風險→替代採購/輸入性通膨→利率及利潤壓力。證據：Q1–Q9 M1–M4 E1–E8；反證：需求弱、庫存緩慢淨抽離、替代供給、未證實產量永久損失。
- 台灣：電力/成本/匯率即時至1–3季。下一確認：公司復港/裝運、正式TTF/JKM、BE與信用；失效：恢復營運且交付正常、價格風險溢酬消退。

**global_trade_cycle｜Global Trade / Supply Chain｜Severity 3/5｜信心中**

- 事實／變化：新能源交付障礙；無新晶片執法證據；目前／前值：US商品逆差162.7/149.7bn；ECMA Reuters報導、GPO仍ENR。預期／修訂：貿易共識150bn；法案執法規則未知；變速：+8.7%逆差。
- 持續／廣度：單月偏弱；政策已知；能源運輸實際措施、非全供應鏈停頓。跨資產及市場反應：股市代理跌。
- 推論與機制：交期與價格擴散可能拖累外貿。證據：U16 Q1 Q2 P1 P2；反證：韓國出口強；無新晶片取消訂單。
- 台灣：外需數週至季。下一確認：海運交付、ECMA執行、出口訂單；失效：航運恢復無延遲與訂單未弱。

**china_cycle｜China / Asia / Taiwan Cycle｜Severity 2/5｜信心中高**

- 事實／變化：無新官方PMI；目前／前值：製造49.5/49.4，新訂單49.3/49.4，出口48.5/48.9。預期／修訂：PMI共識49.5；變速：PMI+0.1；出口−0.4。
- 持續／廣度：仍收縮；大型擴張小型弱、服務50.2/49.7。跨資產及市場反應：上證末日3610.97+0.76%。
- 推論與機制：內需弱抑制台灣傳產外需。證據：A1；反證：服務、產出51.2支撐。
- 台灣：中國放大器1–3季。下一確認：1/4民間PMI、訂單與庫存；失效：新訂單與出口>50連續。

**japan_cycle｜China / Asia / Taiwan Cycle｜Severity 2/5｜信心中**

- 事實／變化：無新官方數據；目前／前值：11月IP+0.2%/−1.4%；BOJ1.5%。預期／修訂：IP共識約+1.2–1.6%；變速：較前月改善1.6pp但低預期。
- 持續／廣度：單月；零售+2.2/3.7%。跨資產及市場反應：日經代理−0.92%。
- 推論與機制：日圓與LNG成本放大，BOJ高利率影響亞洲資金。證據：A2 M2 Q9；反證：實體生產回升。
- 台灣：日本放大器即時至季。下一確認：日圓、日經、工業訂單；失效：日圓穩定且需求回升。

**taiwan_foreign_flow｜China / Asia / Taiwan Cycle｜Severity 3/5｜信心中**

- 事實／變化：休市無新外資；目前／前值：外資−214.71億/−164.41億；台指外資淨空102910/104552。預期／修訂：共識不適用；變速：賣超增加50.30億，空單減1642。
- 持續／廣度：現貨連賣與期貨分化；廣度554漲/412跌。跨資產及市場反應：TAIEX−0.62%。
- 推論與機制：資金流及避險增科技估值壓力。證據：T1 T2 T3 T6；反證：回補淨空及廣度正。
- 台灣：即時。下一確認：1/4現貨外資與OI；失效：外資回買且TWD轉強。

**semiconductor_relative_weakness｜China / Asia / Taiwan Cycle｜Severity 3/5｜信心中**

- 事實／變化：無SOX新交易；目前／前值：SOX9339.92−1.60%，台灣半導體−0.92%，TAIEX−0.62%。預期／修訂：共識NA，異時區；變速：SOX相對SPX−0.70pp、台灣半導體−0.30pp。
- 持續／廣度：12/31；周SOX−4.14%；科技相對弱。跨資產及市場反應：NDX代理−1.86% vs SPX−1.38%。
- 推論與機制：利率敏感度和能源成本壓估值。證據：U18 T6 M2；反證：台灣非科技及部分科技走強。
- 台灣：即時估值。下一確認：1/4 SOX/TSM ADR/台灣廣度；失效：SOX相對強度回升。

**ai_fundamental_cycle｜China / Asia / Taiwan Cycle｜Severity 3/5｜信心中高**

- 事實／變化：無新公司財報；目前／前值：WSTS2026預測1.8T/2027 2.6T；SEMI Q3 48.84bn +45%；TSMC Q4指引52.3–54.3bn。預期／修訂：前瞻非實績，市場共識未得；變速：設備同比+45%；預測27 +44.1%。
- 持續／廣度：跨季強；AI設備、HBM較強。跨資產及市場反應：SOX弱不等於訂單弱。
- 推論與機制：終端供給稀缺支持資本支出。證據：A4 A5 A6 A7；反證：利率與一般記憶體走弱。
- 台灣：1–3季外需。下一確認：1/14 TSMC財報/guidance；失效：訂單、CapEx與GM同下修。

**memory_cycle｜China / Asia / Taiwan Cycle｜Severity 3/5｜信心中高**

- 事實／變化：無新合約價發布；目前／前值：DDR5 16Gb46/51；NAND128Gb24.3/28.2；PC庫存12–15/7–10週。預期／修訂：TrendForce Q1 PC DRAM+0–5%較前+3–8%；預測非實績；變速：−9.8%/−13.8%。
- 持續／廣度：一般記憶體與AI分化；PC/消費、企業不同步。跨資產及市場反應：Micron末日−2.61%，無新成交。
- 推論與機制：庫存去化壓價與毛利。證據：A3 A7 A8；反證：HBM/資料中心需求強，Micron指引68±1.5bn。
- 台灣：1–3季。下一確認：1月合約與庫存；失效：價格與庫存同步改善。

**asia_export_cycle｜China / Asia / Taiwan Cycle｜Severity 3/5｜信心高**

- 事實／變化：無新出口發布；目前／前值：韓國12月出口141.3/121.7bn，半導體74.45/62.98bn；台灣11月92.73bn。預期／修訂：韓國同比共識87.9%，實際103.3%；前值修訂；變速：韓國+16.1%月、芯片+18.2%。
- 持續／廣度：出口強；16/20類成長，非半導體亦強。跨資產及市場反應：市場代理偏弱。
- 推論與機制：AI外需支撐；能源成本風險非需求已崩。證據：A3 T5；反證：中國PMI出口弱。
- 台灣：1–3季。下一確認：台灣12月出口、韓國1月初；失效：出口及非AI需求同步回落。

**taiwan_leading_cycle｜China / Asia / Taiwan Cycle｜Severity 3/5｜信心中高**

- 事實／變化：無新NDC/訂單；目前／前值：領先103.08−0.18%，燈號39/40，外銷訂單130.976bn+79.4% yoy。預期／修訂：共識未得；變速：訂單+5.8%月，領先連兩降。
- 持續／廣度：景氣分化；訂單集中AI，PMI58.6/62.5。跨資產及市場反應：休市；TWD偏弱。
- 推論與機制：外需支撐但能源與折現率抵銷。證據：T4 T5 A6；反證：同時指標+1.02%、電子外需強。
- 台灣：數週至1–3季。下一確認：12月PMI/出口、1/14 TSMC；失效：領先回升且訂單廣度改善。


## 跨資產確認（CROSS-ASSET CONFIRMATION）

| 資產 | 最新正式讀值／變化 | 週末代理 | 判定 |
|---|---|---|---|
| UST 2Y/10Y/30Y | 4.98/5.21/5.59%，+15/+15/+12bp | UNAVAILABLE | 折現率高，非本輪新成交 |
| real 10Y／curve | 3.01% +11bp；2s10s23bp，10s30s38bp | UNAVAILABLE | BE約2.20%（前2.16） |
| DXY/JPY/EUR | 107.44；162.55；1.0544 | 正式無新tick | 美元偏強、非新funding危機 |
| USDTWD | 33.088／33.050 | UNAVAILABLE | 既有TWD弱勢 |
| Gold | 3575.4現貨；+1.43% | 3557.9 −0.44% | 不支持全面避險 |
| HY/IG OAS | 3.56%/0.96%，HY+5bp | UNAVAILABLE | 未廣泛確認 |
| MOVE/VIX | 100.29/17.69，前88.64/16.82 | UNAVAILABLE | 年末波動已上升 |
| S&P/Nasdaq/SOX | 7265.61/24493.17/9339.92；−0.90/−0.96/−1.60% | SPX−1.38%，NDX−1.86% | 科技相對弱；不能當正式重定價 |
| 日經/KOSPI | 61060.46/5177.80；+0.50/−1.16% | Nikkei−0.92%、KS200−1.81% | 亞洲代理、非現貨 |
| 上證／恆生 | 3610.97/22773.48；+0.76/+0.22% | UNAVAILABLE | 最新12/31 |
| 印度 | 25275.50 Nifty；82154.55 Sensex，−0.14/−0.12% | UNAVAILABLE | 1/1實際交易日，非本輪 |

### Taiwan layer

| 觀察 | 最新觀測 | 解釋 |
|---|---|---|
| TWSE外資、TAIFEX OI | −214.71億；淨空102910口 | 現貨賣超、期貨減淨空 |
| TAIEX、廣度 | 38835.27 −0.62%；554/412/96 | 非全市場同步跌 |
| 台灣產業 | 半導體−0.92%、電腦−1.10%、電纜+3.27%、塑膠−5.28%、航運+1.07% | 不同成本與需求結構 |
| TSMC ADR/spot | 339.09美元／2150元；33.088匯率換算約2244元 | 約+4.37%異時區價差，含溢價噪音 |
| SOX vs Taiwan semi | −1.60% vs −0.92% | 相對弱，正式新交易未知 |
| WSTS/SEMI | 2026預測1.8T；設備Q3+45% | AI供給與設備支出仍強 |
| 台灣出口、訂單、領先 | 11月92.73bn、130.976bn、領先103.08 | 旺盛AI外需與領先降溫並存 |
| 韓國半導體出口 | 12月74.45bn、+258.5%年 | 外需反證 |
| Memory pricing/inventory | DDR5與NAND合約下降、PC庫存上升 | 一般記憶體修正 |
| 主要公司 | TSMC Q4收入52.3–54.3bn、GM65–67%、FY CapEx60–64bn；Micron FQ1營收63.61bn、GM87%、CapEx11.73bn、次季指引68±1.5bn | 不把指引當實績；最新orders/inventory完整明細未取得 |

## 證據與反向證據（EVIDENCE VS COUNTER-EVIDENCE）

| 證據 | 與前情境差 | 反向證據／限制 | 淨判斷 |
|---|---|---|---|
| 公司停港公告 Q1–Q3 | 從風險到具體營運措施 | 同一原公司公告；新貨量未知 | 高信心營運風險 |
| M1、M3不同平台 | 週末油價風險上升 | 未正式結算，IG時間未知 | 中信心方向 |
| E5/E6庫存 | 緩衝顯著較薄 | 同AGSI來源、非兩個獨立庫存 | 季節缺口已計價 |
| Q4/Q5歷史情境 | 供應恢復前景不確定 | 年平均及預測不同口徑 | 不作新增損失 |
| A3–A7 AI外需 | 基本面仍強 | 一般記憶體價格下修 | 非科技需求全面轉折 |
| U10/U11 信用 | 尚無新擴大 | 休市不可觀察 | 不能宣告信用安全，也不升燈 |

## 台灣傳導（TAIWAN TRANSMISSION）

| 渠道 | 即時 | 數週至數月 | 1–3季 |
|---|---|---|---|
| 估值 | 折現率及科技波動 | Fed路徑、油氣成本影響 | 獲利重估 |
| 外需 | 海運與客戶交期預期 | 進口國實質所得下降 | 訂單／庫存轉弱才確認 |
| 金融條件 | 外資與避險部位 | 融資成本與信用利差 | 資本支出延後風險 |
| 匯率 | 美元與TWD風險 | 進口成本及轉嫁 | 貿易條件、利潤 |
| 日本／中國放大器 | 日經、日圓、亞洲代理 | 日韓LNG競購，中國需求弱 | 供應鏈外移或替代、需求改變 |

**能源專項**：長約可減少現貨曝險但不可免除交付風險。中油1月電業氣價調降11.38%、其他用戶價格政策先於事件；下一油價公告尚待核對。不據此宣稱中油實際成本下降，也不推導台灣立即缺電。台灣監理安全存量要求2027年14天，是規範並非當日實體庫存。

## 產業／股票敏感度（INDUSTRY / EQUITY SENSITIVITY）

| 產業 | 風險機制 | 反證 | 確認 |
|---|---|---|---|
| 半導體製造 | 電力、冷卻、原料與高久期估值 | 長約、AI高毛利率、價格轉嫁 | 公司IR／實際電價 |
| 台塑化／石化 | 原料及產品價差變動 | 庫存評價與產品價格可能抵銷 | 裂解價差、庫存、Guidance |
| 航運 | 油料、保險及運輸成本 | 運價可能調整；船型不同 | 實際運價與燃油附加費 |
| 電力密集產業 | 燃氣成本、電價與供電 | 電價政策與備援採購 | 主管機關公告、財報 |
| 金融 | 信用成本及利率風險 | 淨息差可能支持 | OAS、SLOOS及財報 |

無公司級最新成本與訂單證據，不提供個股受益／受害斷言或交易指令。

## 市場週期 vs 基本面週期

**市場週期（Market Cycle）**：週末油價代理對供給風險重估，科技／亞洲代理下跌；週末流動性、交易場所與正式結算不同，幅度不等於下個開盤。

**基本面週期（Fundamental Cycle）**：這次營運措施是供應鏈風險的質化變化，但尚未取得實際新增少交貨量。AI需求、設備支出、韓國出口與台灣訂單仍具支撐；核心通膨月率下降與能源再通膨並存。不把前景風險直接等同已實現衰退。

## 分類與風險燈號變化（CLASSIFICATION & RISK LIGHT DELTA）

| 判斷階段 | 結果 |
|---|---|
| Growth vs Inflation | 供給型通膨／交付風險優先，需求弱仍反證 |
| Discount rate vs Funding | 折現率風險，未確認資金市場失序 |
| Risk-off vs sector | 代理指數偏弱、金不升；未證實廣泛壓力 |
| Market vs Fundamental | 營運措施真實，數量與持續未知 |
| Persistence/breadth | 兩油與獨立CFD方向；未有新增正式市場相互確認 |
| Taiwan transmission | 歷史結構曝險，無實際缺電或新訂單取消證據 |

**Risk Light：YELLOW → YELLOW；Classification：TACTICAL → TACTICAL。** 沒有兩個獨立、正式市場同步惡化證據，不判Regime Shift。新事實符合trigger；不是原新聞轉述或原油價格單次變動而升級。

## 情境矩陣（SCENARIO MATRIX）

| 情境 | 條件 | 經濟傳導 | 燈號考量 |
|---|---|---|---|
| 短暫停運 | 業者復工、補交貨、正式油氣回落 | 暫時溢酬而非新失供 | YELLOW或評估改善 |
| 持續交付受限 | 業者量化延遲、JKM/TTF正式上升、替代貨競價 | 輸入通膨、估值受壓 | 兩獨立確認才評估ORANGE |
| 需求抵銷 | 需求下降、庫存或替代供給緩衝 | 價格回落但外需可能轉弱 | 依成長與折現率淨效果 |
| 金融擴散 | 供給受阻且BE/實質率/信用/匯率同步惡化 | 高資金成本、低獲利 | 重新評估趨勢或Regime Shift |

## 下一確認條件（NEXT CONFIRMATION）

- 下輪：核對公司聲明是否撤回或已出現合計出貨調整、替代採購；若無新事實不重複發布。
- 1/4：正式能源、信用、國債、匯率與大盤交易；監測兩油/兩氣同向、breakeven 與實質率分解、TWSE外資與OI。
- 1/5–1/8：ISM與就業，分離成長降溫和能源再通膨；台灣出口、PMI、產業廣度；1/14 TSMC法說。
- 若正式市場無新風險共振，不升燈。僅營運措施延續而無新增證據，維持追蹤、不重複報告。

## SOURCE AUDIT

查核截至本輪19:00台北，部分動態頁於生成前再次讀取。

標記報導時間與交易／assessment時間分離。

公司原始網站未直接取得；Reuters、WSJ與The Times獨立媒體核對同一公告，與不同平台市場價格交叉，不能將報導數量當三項獨立供給事證。

五年能源價格歷史、運價、實際新增貨量、正式週末交易與公司詳細庫存均按 UNAVAILABLE 保留。市場表以最近交易日為基準；不暗示本輪更新所有月資料。

| ID | 來源 | 時點與界線 |
|---|---|---|
| Q1 | [Reuters轉載：QatarEnergy營運公告](https://www.devdiscourse.com/article/international/4027738-qatarenergy-suspends-port-operations-orders-all-vessels-to-leave-ras-laffan-and-mesaieed-ports) | 1/2 14:29 IST；公司聲明而非產量數據 |
| Q2 | [WSJ獨立報導](https://www.wsj.com/livecoverage/us-iran-war-latest-news/card/qatarenergy-suspends-all-operations-at-its-ports-wKygVVftG5uljJZdfvWG) | 1/2 09:21 UTC；核對同一公司聲明 |
| Q3 | [The Times：公司公開聲明](https://www.thetimes.com/us/news-today/article/explosions-us-airstrikes-iran-live-0v0n9g99c) | 1/2；公司原文轉述，原始網站未取得 |
| Q4 | [ACER冬季LNG供給情境](https://aegis.acer.europa.eu/chest/dataitems/1329/view) | 10/19；冬季2026/27預測，非現貨 |
| Q5 | [MEES/Kpler卡達全年出口估算](https://www.mees.com/2026/12/24/corporate/qatar-plans-lng-recovery-in-2027-despite-hormuz-risks/8855ad60-ff8e-11f1-a6c7-3330ccdbfefd) | 12/24；30.5Mt估計 |
| Q6 | [Petronet申報](https://nsearchives.nseindia.in/corporate/PETRONET_31122026153822_CorpDisclforcemajeure31122026sign.pdf) | 12/31；舊不可抗力，不重複計新損失 |
| Q7 | [Reuters：Petronet](https://www.reuters.com/business/energy/indias-petronet-renews-force-majeure-lng-supplies-qatar-disruption-persists-2026-12-31/) | 12/31；公司申報交叉確認 |
| Q8 | [能源署能源統計](https://www.moeaea.gov.tw/ECW/english/content/wHandMenuFile.ashx?file_id=7047&menu_id=8679) | 2025年度；34%卡達、34%澳洲、10%美國 |
| Q9 | [S&P Global東北亞LNG](https://www.spglobal.com/energy/en/news-research/latest-news/lng/121026-commodities-2027-northeast-asias-lng-buyers-caught-between-supply-security-and-hormuz-risk) | 12/10；替代採購、台電需求預估 |
| M1 | [週末油、金perp](https://weekendstockmarket.com/commodities/) | 1/2 10:45 UTC；第三方讀取Hyperliquid，非ICE/CME |
| M2 | [週末指數perp](https://weekendstockmarket.com/indices/) | 1/2 10:40 UTC；同一平台，非指數官方 |
| M3 | [IG週末WTI CFD](https://www.ig.com/sg/indices/markets-indices/weekend-oil---us-crude) | 本輪讀取；精確報價時間未顯示 |
| M4 | [Reuters油價週末報導](https://www.reuters.com/business/energy/renewed-attacks-iran-put-fresh-upward-pressure-oil-prices-2027-01-02/) | 1/2；確認交易場所與12/31結算 |
| E1 | [JKM歷史近月](https://www.investing.com/commodities/lng-japan-korea-marker-platts-futures-historical-data) | 12/31；assessment proxy，休市列排除 |
| E2 | [TTF ICE近月歷史](https://ca.investing.com/commodities/ice-dutch-ttf-gas-c1-futures-historical-data) | 12/31；近月連續序列 |
| E3 | [Brent歷史](https://www.investing.com/commodities/brent-oil-historical-data) | 12/31；換月與供應商前值差 |
| E4 | [WTI歷史](https://www.investing.com/commodities/crude-oil-historical-data) | 12/31 |
| E5 | [GIE](https://www.gie.eu/) | 1/1 06:00，當頁標CEST，冬季時區標示可能不一致 |
| E6 | [GasAlpha/AGSI+](https://gasalpha.com/eu-storage) | 1/1 gas day；同源非獨立 |
| E7 | [EIA天然氣庫存](https://www.eia.gov/naturalgas/storage/) | 12/31發布週值 |
| E8 | [JOGMEC LNG](https://journal.jogmec.go.jp/oilgas/nglng-en/previous-articles/202612.html) | 12月；現貨市場敘述 |
| E9 | [IEA石油供需](https://www.iea.org/reports/oil-market-report-december-2026) | 12月；預測 |
| U1 | [Treasury nominal](https://home.treasury.gov/resource-center/data-chart-center/interest-rates/TextView?data=yield&page=0) | 12/31 |
| U2 | [Treasury real](https://home.treasury.gov/resource-center/data-chart-center/interest-rates/TextView?type=daily_treasury_real_yield_curve) | 12/31 |
| U3 | [BEA PCE](https://www.bea.gov/news/2026/personal-income-and-outlays-november-2026) | 11月 |
| U4 | [Atlanta GDPNow](https://www.atlantafed.org/research-and-data/data/gdpnow/current-and-past-gdpnow-commentaries) | 12/23 |
| U5 | [DOL claims](https://oui.doleta.gov/press/2026/123126.pdf) | 12/31 |
| U6 | [BLS](https://www.bls.gov/news.release/empsit.nr0.htm) | 11月 |
| U7 | [Fed minutes](https://www.federalreserve.gov/monetarypolicy/fomcminutes20261209.htm) | 12/30公布 |
| U8 | [Fed H4.1](https://www.federalreserve.gov/releases/h41/current/default.htm) | 12/30週值 |
| U9 | [Fed H8](https://www.federalreserve.gov/releases/h8/current/default.htm?mode=light) | 12/31 |
| U10 | [FRED HY OAS](https://fred.stlouisfed.org/series/BAMLH0A0HYM2) | 12/30 |
| U11 | [FRED IG OAS](https://fred.stlouisfed.org/series/BAMLC0A0CM) | 12/30 |
| U12 | [Fed SLOOS](https://www.federalreserve.gov/data/sloos/sloos-202610.htm) | 10月 |
| U13 | [Treasury auction](https://fiscaldata.treasury.gov/static-data/published-reports/auctions-query/results/R_20261229_2.pdf) | 12/29 |
| U14 | [NY Fed repo](https://www.newyorkfed.org/markets/desk-operations/repo) | 12/31 |
| U15 | [FRED SOFR](https://fred.stlouisfed.org/series/SOFR) | 12/31最新可得 |
| U16 | [Census trade](https://www.census.gov/econ/indicators/2026/advance_report2611.pdf) | 11月 |
| U17 | [市場收盤交叉資料](https://roadmapofinvestment.com/en/) | 12/31收盤；今日讀取 |
| U18 | [AP美股收盤](https://apnews.com/article/5100e06c7dfd3bae4fc2b18021c0b273) | 12/31 |
| A1 | [中國NBS](https://english.www.gov.cn/archive/statistics/202612/31/content_WS6b360818c6d00ca5f9a0f2cd.html) | 12/31 |
| A2 | [日本工業生產Reuters](https://www.reuters.com/markets/asia/japan-november-factory-output-edges-up-02-month-on-month-2026-12-28/) | 12/28 |
| A3 | [韓國MOTIR](https://www.motir.go.kr/kor/article/ATCL3f49a5a8c/172611/view) | 1/1 |
| A4 | [WSTS](https://www.wsts.org/esraCMS/extension/media/f/WST/7884/WSTS-Autumn-FC-Release-2026-12-01-draft.pdf) | 12/1預測 |
| A5 | [SEMI](https://www.semi.org/en/semi-press-release/global-semiconductor-equipment-billings-increased-45-percent-year-over-year-in-q3-2026-semi-reports) | Q3實績 |
| A6 | [TSMC IR](https://investor.tsmc.com/english/quarterly-results/2026/q4) | Q4前瞻；未發布Q4實績 |
| A7 | [Micron IR](https://investors.micron.com/news/press-release/2026/Micron-Technology-Inc--Reports-Record-Results-for-the-First-Quarter-of-Fiscal-2027/) | FQ1財報 |
| A8 | [TrendForce](https://www.trendforce.com/presscenter/news/20261229-13376.html) | 12/29；Q1預測 |
| T1 | [TWSE foreign flow](https://www.twse.com.tw/en/trading/foreign/bfi82u.html?report1=month) | 12/31 |
| T2 | [TAIFEX](https://www.taifex.com.tw/enl/eng3/futContractsDate) | 12/31 |
| T3 | [CBC FX](https://www.cbc.gov.tw/en/lp-700-2-1-40.html) | 12/31 |
| T4 | [NDC景氣](https://www.ndc.gov.tw/EN/nc_199_40804) | 11月 |
| T5 | [MOEA外銷訂單](https://www.moea.gov.tw/Mns/english/news/News.aspx?kind=6&menu_id=176&news_id=124902) | 11月 |
| T6 | [TWSE市場廣度](https://www.twse.com.tw/en/exchangeReport/MI_INDEX?response=html&type=ALLBUT0999) | 12/31 |
| T7 | [TSM ADR](https://stockanalysis.com/stocks/tsm/history/) | 12/31 |
| T8 | [中油天然氣價格](https://www.cpc.com.tw/News_Content/26/54818) | 12/31；1月政策先於事件 |
| T9 | [能源署油價](https://www2.moeaea.gov.tw/oil111/) | 最新週；下一公告待確認 |
| P1 | [ECMA enrolled bill](https://www.govinfo.gov/app/details/BILLS-119s6088enr) | 12/22 ENR；非公法號 |
| P2 | [Reuters晶片出口限制](https://www.reuters.com/legal/government/us-chip-curbs-china-set-become-law-risking-renewed-trade-tensions-2027-01-01/) | 1/1報導，執行細節待驗 |

## 結論（BOTTOM LINE）

> 營運暫停已確認，但供應損失的量、期間和價格傳導還未知。最優先是量化實際交付，並用正式市場確認；台灣輸入性通膨與科技估值風險增加，不代表台灣已短缺或模型可直接推導個股損益。

12個家庭、21個canonical signals、ENERGY5已重查；高可信度營運事實與中信心價格方向支持本輪 MATERIAL。YELLOW不變，TACTICAL。研究與保存獨立驗證，未做CSS或像素渲染驗收。
<<<REPORT_END>>>
