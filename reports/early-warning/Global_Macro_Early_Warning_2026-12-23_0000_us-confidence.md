<<<REPORT_BEGIN>>>
---
research_status: COMPLETE
report_type: MACRO_TAIWAN_EARLY_WARNING
run_id: MTW-20261223-0000-us-confidence
generated_at_taipei: 2026-12-23T00:01:14+08:00
coverage_start_taipei: 2026-12-22T23:00:00+08:00
coverage_end_taipei: 2026-12-23T00:00:00+08:00
report_name: Global Macro Early Warning
title: Global Macro Early Warning｜美國消費信心急挫，勞動預期轉弱與能源再通膨形成雙向壓力
format_version: 2
trigger_status: TRIGGERED
risk_light: YELLOW
classification: TACTICAL
slug: us-confidence
---
# Global Macro Early Warning｜美國消費信心急挫，勞動預期轉弱與能源再通膨形成雙向壓力

## 核心警報摘要（EXECUTIVE TAKE）

> 美國十二月消費信心跌破預期近十點，現況與未來預期同步轉弱。這是本輪新確認的成長風險，與既有石油供給壓力並存；但美債、美元及信用利差尚未證實全面金融緊縮，維持黃燈，不能宣告停滯性通膨或衰退已成立。

- 消費信心（Consumer Confidence）由修訂後102.4降至92.2；美國東部時間12/22 10:00發布，官方與路透、AP均確認。
- 未來預期指數重新低於80，求職感受與企業前景同時下滑；家庭收入預期持穩，部分反映十一月選舉後樂觀情緒退潮。
- 美國晶片股盤中弱於大盤，費半跌約6%；但八個標普產業類別在10:08 ET上漲，股價衝擊並非全市場同步。
- 雙油仍跨越週漲幅候選門檻。天然氣未同步加速；台灣外銷訂單（Export Orders）及韓國晶片出口仍強，不能把情緒調查直接轉成科技訂單下修。

**研究切點：** 台北12/22 23:00至12/23 00:00；US_MARKET_STATUS = REGULAR_SESSION。報價按來源時間，非收盤。消費信心在上一時點只有單一供應商，本輪新增原始公告及獨立報導，故觸發一次。既有油價、晶片出口管制和台灣訂單事件不重複觸發。

## 訊號變化總覽（SIGNAL DELTA）

| 訊號 | 前值→目前 | 方向／Delta | 嚴重度 | 信心 | 跨資產確認 | 台灣關聯 |
|---|---|---|---|---|---|---|
| us_growth_momentum | 102.4→92.2 | ↘ 惡化；−10.2點 | 4/5 | 高事實；中傳導 | 股市弱，短債小跌 | 消費電子外需 |
| labor_market_cooling | 就業感受差+12.2→+5.9pp | ↘ 惡化；調查同源 | 3/5 | 中 | Richmond就業改善反證 | 外需、薪資 |
| energy_inflation | Brent93.51→93.36；WTI84.02→84.17 | ↘ 既有再通膨風險 | 4/5 | 中 | 雙油週幅仍高，氣價分化 | 電力、進口成本 |
| us_inflation_momentum | 核心CPI月增0.3%→0.2% | ↗ 改善；舊訊號 | 3/5 | 中高 | 短端未加速上漲 | 估值緩衝 |
| semiconductor_relative_weakness | SOX 10,125.6→9,516.3 | ↘ 既有政策衝擊 | 4/5 | 高價格／中基本面 | SOXX−5.54%，TSM ADR−3.95% | 半導體估值 |
| credit_cycle | HY 3.65→3.57% | ↗ 改善；新公布12/21值 | 2/5 | 高低頻 | IG同步縮窄 | 金融條件 |

### Signal #1｜消費信心回吐上月升幅，未來就業預期重新偏弱

**Severity 4/5｜Confidence 高（資料）、中（成長傳導）｜TACTICAL｜Risk Light：YELLOW → YELLOW**

- **事實：** 12月指數92.2，對比修訂後102.4，下跌10.2點（−9.96%）；前次初值103.3下修0.9點。Reuters調查預期102.0，低於預期9.8點；Investing預期101.6，差9.4點。
- **廣度：** 現況131.3→119.9；未來預期83.0→73.8，重新跌破80警戒參考線。當前職缺多減難找的差值由+12.2降至+5.9百分點。
- **持續性：** 九月低點81.9到十一月反彈，本次回吐大部分十一月漲幅，尚非多月連續惡化；調查涵蓋12/1–16，不能歸因今日出口管制消息。
- **反證：** 預期家庭收入淨值仍+6.2%，未來家庭財務看法略好；消費者一年通膨預期降至5.4%、仍偏高。實際消費與情緒不必同步。
- **市場：** 發布前已有晶片股重挫，發布後早盤未見全面衝擊。10:08 ET S&P −0.78%、Nasdaq −1.40%；15:43 UTC SPY −0.52%、QQQ −1.56%、SOXX −5.54%。

#### 機制

企業和就業評估降溫，可能使家庭減少耐久財支出及高額消費，從訂單（Order）傳導至營收（Revenue）與每股盈餘（EPS）。在能源供給壓力及聯準會升息背景中，需求走弱未必立即換得顯著降息，估值（Valuation）與盈餘同受考驗。

#### 市場定價

2年美債指標報價4.837%、10年5.013%，均沒有確認新一輪利率跳升；美元也稍弱。這是成長預期降溫的可能反應，但股市早已有晶片政策賣壓，不能把發布後的所有跌幅歸因消費信心。

#### 反向證據

Richmond聯儲12月製造綜合指數4，前值3、預期4；出貨7（前2）、就業10（前6），但新訂單（New Orders）−3（前2）。調查顯示分化，不是所有硬活動同時萎縮。Visa假期零售名目估計年增5%、通膨調整後1.7%，仍有實際支出反證。

#### 台灣傳導

短線：美國成長溢價降低可能壓抑消費電子與高估值股票；數週至數月：耐久財需求減速可能讓ODM、零組件與庫存（Inventory）調整；一至三季：若雲端資本支出（CapEx）也下修才會擴及AI供應鏈。

#### 下一確認條件

追蹤12/23美國PCE、GDP、耐久財與就業數據，並比較零售銷售、實質消費及公司前瞻指引（Guidance）。若股市廣度惡化、信用利差（Credit Spread）同步走闊且新訂單連續下滑，才提升風險級別。若支出與收入、企業訂單持穩，市場回收跌幅，則撤銷本次成長衝擊擴大假設。

## 為何重要（WHY IT MATTERS）

1. **Data / Policy：** 居民對現況、就業與商業前景變差，預期降溫有其經濟內容；但十一月政治情緒變化具有一次性成分。
2. **Rates / FX / Credit / Liquidity：** 高政策利率與能源供給壓力限制折現率下降空間；現階段短端略降、信用低頻讀數改善，沒有資金市場危機證據。
3. **Sector / Flows：** 晶片政策使本已高波動板塊相對弱勢；標普多數產業上漲，需區分因子輪動及全面 risk-off。
4. **Earnings / Valuation：** 若耐久財需求變弱，終端出貨與毛利率（Gross Margin）可能受壓；長端利率仍高則估值支撐不足。
5. **Taiwan：** 外需更可能先透過消費電子傳導，AI伺服器與先進製程依實際訂單、供貨規範判斷。

## 總經與政策細節（MACRO / POLICY DETAIL）

### 12個訊號家族的重建

| 家族 | 最新證據 | 判斷／方向 | 信心與下一步 |
|---|---|---|---|
| Growth | CB92.2、Richmond4；新單−3 | ↘ 成長預期 | 高數據；待硬支出 |
| Inflation | 11月CPI−0.1%m、core+0.2%m；Richmond價格投入降 | ↗ 核心降溫 | PCE明晚 |
| Labor | CB勞動感受差+5.9pp；ADP週均+4,750（12/5） | ↘ 信心，硬數據混合 | 核對12/23初領 |
| Fed / Monetary | 12/9升25bp至4–4.25%，1月85%升25bp為市場估計 | ↘ 高息延續 | 非本小時新政策 |
| Rates / Term Premium | 2Y4.837%、10Y5.013%、30Y5.401% | → 未新跳升 | 20Y拍賣待公布 |
| Liquidity / Plumbing | SOFR4.17 vs4.18；12/17 H4.1準備金約2.996兆美元 | → 無新壓力 | 回購/美元基差未全得 |
| Credit / Bank Credit | HY3.57%、IG0.96%皆縮 | ↗ 最近日收 | 非當日盤中利差 |
| Fiscal / Supply | 20Y重開130億美元，13:00 ET | → 待事件 | 尾差/投標倍數 |
| FX / Dollar | DXY106.04–106.07，台幣日收33.120 | → 強美元未加速 | JPY、外資 |
| Commodities | 雙油週增逾10%，TTF週仍下 | ↘ 再通膨既有 | 實際流量還未知 |
| Trade / Supply Chain | 美眾院通過晶片法案；未確認生效或新取消訂單 | ↘ 既有風險 | 總統簽署/實施 |
| China / Asia / Taiwan | 台11月接單+79.4%y；韓12月前20日晶片+237.3%y；日銀1.5% | ↗ 外需反證；→政策背景 | 實際出貨、日圓 |

**事實／市場預期／推論分離：** CB、Richmond、FRED、台灣訂單為已公布事實；PCE核心同比3.3%、1月Fed升息機率約85%為不同來源的預期及盤中估計。需求與折現率的淨效果是推論，不將預期當作政策已決定。

### 能源通膨（Energy Inflation）固定查核

| Core input | 最新／前值 | 1D | 5D／7D | 20D／區間 | 資料時效 |
|---|---|---|---|---|---|
| lng_jkm USD/MMBtu | 12/21 20.940／21.305 | −1.71%（12/21） | UNAVAILABLE：換月 | 同合約4筆20.255–21.305 | 12/22新評估不可得 |
| gas_ttf EUR/MWh | 70.230／68.550 | +2.45% | −2.02% | −23.39%（11/24基準）；65.99–96.075 | 12/22延遲08:53:41，時區未披露 |
| oil_brent USD/bbl | 93.36／90.61 | +3.03% | +12.25% | 20D變化UNAVAILABLE；83.17–95.33 | 2月同合約15:32 UTC，延遲 |
| oil_wti USD/bbl | 84.17／81.67 | +3.06% | +11.20% | 20D變化UNAVAILABLE；75.69–85.81 | 2月同合約15:21 UTC，延遲 |
| eu_gas_storage % | 55.4／約55.6 | −1.9 TWh，約−0.17pp | 精確變化UNAVAILABLE | 五年同季均73.9%，低18.5pp | 12/21 gas day，GIE鏡像 |

TTF的週幅使用12/15收值71.681，20交易日以11/24收值91.669計；油為同一2月合約，12/15基準83.17及75.69。油價交易日20D基準、JKM跨換月可比性、五年價格分位／z-score及EU完整5/7/20日序列不具可核驗值，標 UNAVAILABLE；不輸出虛構值。

- **A（氣價）** 未達候選門檻。**B（油價）** 雙油週幅仍≥10%；**C（廣度）** 兩油同方向，單日均≥3%，IEA供給、庫存資料提供佐證；屬22:00已報告訊號的延續，不是新一次觸發。**D（突破）** 未越20交易日最高，非極端單日。**E（儲氣）** 既有季節性缺口遠逾5pp，未取得惡化3pp的新增確證。**F（供給）** 新消息未有營運方確認的當期新增受損流量，不能計算新的影響比。
- 曲線（Curve）：同來源Brent 2/3/4月93.36/91.24/89.11、WTI84.17/83.21/82.10，近月升水仍支持短期供應緊張；實際新增運費與保險費尚無可量化資料。
- IEA 12/11報告全球11月供給103.1mb/d、減2.3mb/d（約2.23%）；波斯灣出口17.8mb/d、減約1mb/d。油品庫存背景緊張，但2027供大於求的預測仍是反證。這些早期觀察不當作新小時的流量變動。
- EIA 12/21確認歐盟儲氣低於往年同期；GIE鏡像12/21 LNG send-out 4,824 GWh/d，高於去年4,556；需求季節性、亞洲需求偏弱與美國LNG補位緩和部分供給衝擊，不能把歐洲氣價當作同步石油衝擊證據。

> 原始價格上升不是風險方向的充分理由。油價升高若延續，可能推升未來輸入通膨與成本；但核心通膨降溫、短端殖利率下降及天然氣週幅負值尚未證明通膨全面再加速。

## 跨資產確認（CROSS-ASSET CONFIRMATION）

| 資產／指標 | 最新可核驗 | 前值／變化 | 訊號含義 |
|---|---|---|---|
| 美債2Y/10Y/30Y | 4.837/5.013/5.401% 指標報價 | 官方12/21 4.86/5.02/5.41 | 略降，未有新利率衝擊 |
| 10Y實質殖利率（Real Yield） | 2.87% 12/21 | 2.84% 12/18；BE約2.15% | 高折現率；當日實質未得 |
| 2s10s曲線 | 約17.6bp 指標 | 官方16bp | 微陡，非倒掛／暴升 |
| DXY／EUR／JPY | 106.04–106.07；EUR約1.07；JPY約161.6/USD | DXY−0.13%指標 | 無美元新急升 |
| Gold | 3608.58 spot indicative | −0.28% | 非同步避險飆升 |
| VIX / MOVE | VIX17.82 (+4.82%)；MOVE當日UNAVAILABLE | VIX前收17.00 | 波動上升仍非危機 |
| HY/IG OAS | 3.57/0.96%（12/21） | 3.65/0.97%（12/18） | 收斂8/1bp，當日未得 |
| SPX / Nasdaq | 7292.05/24667.68（10:08 ET） | −0.78%/−1.40% | 偏科技股 |
| SOX / SOXX | 9516.3−6.02%（10:12 vendor）；139.35−5.54%（15:42 UTC） | SOX 10125.6 / SOXX147.52 | 晶片明顯相對弱 |
| 歐洲／亞洲 | STOXX600 +0.48%；KOSPI−2.2%、Nikkei−0.7%、HSI+0.1%、上海−0.6% | 非同步 | 亞洲晶片政策集中 |

13:00 ET（台北12/23 02:00）20Y重開拍賣為下一期限溢酬（Term Premium）檢驗；截至切點尚未公布結果。FRED最新信用值於本時段前後更新、日期12/21，不能用以斷言12/22盤中信用未惡化。SOFR最新12/21為4.17%，公開於12/22 07:02 CT。

## 證據與反向證據（EVIDENCE VS COUNTER-EVIDENCE）

| 證據 | 支持什麼 | 反向證據／限制 |
|---|---|---|
| CB官方與Reuters/AP確認92.2 | 成長預期重估 | 家庭收入預期維持正；調查時間早於今日政策 |
| CB就業差值下跌 | 就業擔憂與耐久財需求 | Richmond就業升；ADP重疊週均改善 |
| SOX與台積ADR弱 | 科技相對估值承壓 | 主要因已知晶片管制，不能歸因CB |
| 債券短端略降、HY/IG低頻縮 | 非全面資金衝擊 | 本日信用、MOVE與即時實質利率未取得 |
| Brent/WTI週增 | 成本與通膨上行風險 | 氣價週跌、LNG補位、IEA預測後續供應回升 |
| 台韓訂單／WSTS | AI基本面支撐 | 政策限制、實際轉換率、庫存仍需確認 |

## 台灣傳導（TAIWAN TRANSMISSION）

| 路徑 | 即時 | 數週至數月／1–3季 |
|---|---|---|
| 估值（Valuation） | 台指12/22收38667.49，−2.16%；TSM ADR343.88，−3.95% | 若美股折現率無下降則對高估值股票持續不利 |
| 外需 | 美消費信心弱，台11月接單仍強 | 消費電子耐久財易先受影響；AI伺服器需獨立訂單證據 |
| 金融條件 | 外資現貨賣超158.11億元，三法人賣191.27億元 | 期貨淨空105166口、減2322；未有同向加速 |
| 匯率 | CBC USD/TWD33.120 vs33.032，USD↑0.27% | 出口換算與進口能源成本兩面性，依公司避險與定價 |
| 日中放大器 | BOJ1.5%已生效，日韓科技弱；中國反措施仍條件式 | 匯率敞口、設備交付與政策生效範圍 |
| 能源／電力 | 油價美元計價升、台幣偏弱 | LNG／電力及進口通膨、台塑化、航運與電力密集成本依合約；科技製造毛利敏感 |

台灣市場收盤已早於美國消費信心發布，不能以台股跌幅證明其因果。台指期淨部位採次級來源同日交叉，官方逐類別明細尚未完整讀回；TAIEX正式全市場漲跌家數未得。台積電現股2145（−2.28%）與ADR走勢不同時，不能直接當平價溢折價。

## 產業／股票敏感度（INDUSTRY / EQUITY SENSITIVITY）

| 產業 | 潛在傳導 | 驗證條件 |
|---|---|---|
| 消費電子、ODM、零組件 | 美國耐久財需求與庫存調整 | 主要客戶訂單、營收、庫存天數 |
| 晶圓代工／AI先進封裝 | 政策限制與估值壓力，非新需求取消 | 實際客戶投資與台積電指引 |
| 記憶體 | DDR5現貨50.167（−1.31%）、DDR4 66（−0.38%） | HBM合約、公司庫存及毛利 |
| 石化、航運、電力密集 | 油、LNG、運費及能源成本 | 原料/運價、長約、電價政策、公司毛利 |
| 金融 | 折現率與信用循環（Credit Cycle） | 貸款、資本適足、信用成本；非直接利多利空 |

台積電11月營收年增63.5%、月減4.3%；WSTS 10月全球銷售1827億美元、月增5.9%、年增149.9%，韓國前20日出口789億美元、年增83.5%。台灣11月接單1309.8億美元、月增5.8%與年增79.4%，其中海外生產不一定代表台灣出口。SEMI第三季設備出貨舊資料顯示年增45%，本輪未取得新增完整設備口徑。Micron最近公布的前瞻指引仍強，今日無新公司正式下修或完整order/inventory/margin/CapEx數列；不推導個股必漲跌。

## 市場週期 vs 基本面週期

**市場週期（Market Cycle）：** 費半、SOXX明顯落後標普；利率高位、能源上升及政策事件造成風險偏好轉弱。假期交易深度、部位（Positioning）與指數再平衡可能放大價格變化。

**基本面週期（Fundamental Cycle）：** 消費信心為先行調查；Richmond新訂單轉負與消費購買計畫下降需要追蹤，但出貨、就業及近期假期支出有反向資料。台韓出口與WSTS仍支持科技需求。尚未證實AI資本支出全面反轉。

## 分類與風險燈號變化（CLASSIFICATION & RISK LIGHT DELTA）

| 欄位 | 前值 → 目前 | 判定 |
|---|---|---|
| Risk Light | YELLOW → YELLOW | 保持，非機械加碼 |
| Classification | TACTICAL → TACTICAL | 新成長警報，尚未形成REGIME_SHIFT |
| Trigger | 未可雙源核驗 → TRIGGERED | CB官方與兩個可靠獨立來源本輪確認 |
| 升級門檻 | 同步市場惡化≥2項 | SOX/VIX偏弱；但非本輪新跨資產全面惡化、債與信用相反 |
| Persistence | 本次月度回吐 | 不等於跨月延續 |

現有多家族風險並存（成長、能源、貿易、折現率），但未證實同步實際信用收緊、持續性與舊基本面反證同時失效；因此不得宣告整體制度轉換。

## 情境矩陣（SCENARIO MATRIX）

以下為研究情境權重，非統計機率，依現有不完整跨資產資料主觀估計。

| 情境 | 權重 | 觸發與含意 |
|---|---:|---|
| 分化／高利率延續 | 45% | 消費預期弱但實際支出有韌性；AI訂單仍強，股票波動 |
| 溫和降溫 | 30% | PCE降溫、短端利率回落，信用持穩，估值緩衝 |
| 成長與能源雙壓力 | 25% | 油價傳入通膨、耐久財與勞動數據連弱，信用利差擴張；警戒升級 |

## 下一確認條件（NEXT CONFIRMATION）

- 12/23 02:00 台北：美20Y拍賣，確認投標倍數、尾差與殖利率反應。
- 12/23 21:30 台北：美PCE、GDP、耐久財與當週初領數據；確認實際核心通膨與消費是否支持相反方向。
- EIA官方時程例外清單未列本週提前，常規週三10:30 ET（台北12/23 23:30）；API週二16:30 ET（台北12/23 05:30），兩者獨立，不將API當官方庫存。
- 台股次日收盤：TWSE產業廣度、外資買賣超與TAIFEX部位、USD/TWD，核對美股政策與需求衝擊是否真正擴散。
- 若Brent／WTI突破20日區間且中度漲幅、供應證據更強或實際新增中斷，重新查證能源訊號；不沿用JKM未更新值。

## SOURCE AUDIT

**主要新發現，已交叉查證：**
- [The Conference Board 原始12月調查](https://www.conference-board.org/topics/consumer-confidence/) 12/22發布，92.2、分項、調查期間與勞動差值。
- [Reuters 15:15 UTC 獨立報導](https://www.reuters.com/markets/wealth/us-consumer-confidence-falls-december-amid-stock-market-selloff-2026-12-22/) 92.2、102.4修訂、102.0市場預期。
- [AP 15:06 UTC 獨立報導](https://apnews.com/article/e581fc0c4543d232c2475d5ab2a6a493) 92.2與現況、預期分項。
- [Richmond Fed 製造業調查](https://www.richmondfed.org/region_communities/regional_data_analysis/business_surveys/manufacturing) 與 [AP/Visa實際支出估計](https://apnews.com/article/92b5e74a89c5ac9f01c9c49f797cea67) 為反證。
- [Investing經濟日曆](https://www.investing.com/economic-calendar/cb-consumer-confidence-48) 第二共識101.6，非Reuters調查。

**跨資產、政策與信用：**
- [Reuters美股10:08 ET](https://www.reuters.com/business/sp-500-nasdaq-futures-slip-chip-export-control-bill-rekindles-ai-jitters-2026-12-22/)、[全球市場](https://www.reuters.com/world/china/global-markets-global-markets-2026-12-22/)，[SOX及市場指標](https://www.investing.com/indices/phlx-semiconductor-historical-data)；盤中ETF/ADR行情以15:42–43 UTC市場資料工具；不同步，不做精確事件研究。
- [Treasury利率](https://home.treasury.gov/resource-center/data-chart-center/interest-rates/TextView?field_tdr_date_value_month=202612&type=daily_treasury_yield_curve) 最新正式12/21；[實質率與BE日值](https://www.insiderfinance.io/treasury-yields) 引Treasury，12/21。
- [Fed FOMC](https://www.federalreserve.gov/newsevents/pressreleases/monetary20261209a.htm)、[FedWatch市場預期報導](https://www.marketwatch.com/livecoverage/stock-market-today-dow-s-p-500-nasdaq-fourth-day-gains-chip-stocks-inflation-data/card/treasury-yields-steady-above-5-ahead-of-midweek-inflation-data-U696vZ0INUTrfr7nXOlF)；[SOFR](https://fred.stlouisfed.org/series/SOFR)、[HY OAS](https://fred.stlouisfed.org/series/BAMLH0A0HYM2)、[IG OAS](https://fred.stlouisfed.org/series/BAMLC0A0CM) 原資料日非即時。

**能源：**
- [Brent BZG27](https://farmbucks.com/futures/energy/brent-crude?contract=BZG27)、[WTI CLG27](https://farmbucks.com/futures/energy/wti-crude?contract=CLG27)、[TTF期貨](https://www.investing.com/commodities/ice-dutch-ttf-gas-c1-futures-historical-data)、[JKM滾動合約](https://www.investing.com/commodities/lng-japan-korea-marker-platts-futures-historical-data)；報價時效詳見能源表。
- [GIE數據鏡像](https://gasalpha.com/eu-storage)、[EIA 12/21儲氣分析](https://www.eia.gov/todayinenergy/detail.php?id=68645)、[IEA 12/11](https://www.iea.org/reports/oil-market-report-december-2026)、[EIA時程](https://www.eia.gov/petroleum/supply/weekly/schedule.php)。當日新運力損失、保險費、實際恢復流量及完整五年分位尚未確認。

**台灣／全球基本面：**
- [經濟部12/22外銷訂單](https://www.moea.gov.tw/Mns/Populace/news/News.aspx?kind=1&menu_id=40&news_id=124900)、[央行匯率](https://www.cbc.gov.tw/tw/lp-645-1-1-60.html)、[TWSE日交易](https://www.twse.com.tw/en/exchangeReport/FMTQIK?response=html)、[國泰期貨12/22](https://www.cathayfut.com.tw/include/ShowPDF.ashx?fid=QV9odHRwOi8vMTAuOTMuMTk1Ljg2L3VwbG9hZC9GUlIvcmVzZWFyY2hSZXBvcnQvNmUwODI0MzYzZjAwMDAwMDdkOTE0NjliYzJhNTBhMWQucGRm#page=2)、[HiStock現貨與期貨](https://histock.tw/index-tw)。
- [TrendForce DRAM](https://www.trendforce.com.tw/price/dram/dram_spot)、[TSMC營收](https://pr.tsmc.com/english/news/3361)、[SIA/WSTS](https://www.semiconductors.org/global-semiconductor-sales-increase-5-9-month-to-month-in-october/)、[韓國海關數據Yonhap](https://en.yna.co.kr/view/AEN20261221001851320)、[BOJ原始公告](https://www.boj.or.jp/en/mopo/mpmdeci/mpr_2026/k261218a.pdf)。
- [H.4.1 12/17](https://www.federalreserve.gov/releases/h41/20261217/)、[H.8 12/18](https://www.federalreserve.gov/releases/h8/20261218/) 低頻；本輪無新的廣泛銀行貸款惡化證據。

**覆蓋限制：** 未取得逐分鐘成交、即時實質殖利率、最新MOVE與信用利差、精確台股全部漲跌家數及產業相對強度、部分官方TAIFEX逐類別明細、JKM 12/22新評估、五年價格完整分布、個別公司最新訂單／庫存／毛利／資本支出。這些降低對全面金融壓力及個股基本面判斷的信心；核心CB變動本身已交叉驗證，並非研究 incomplete。所有資料在固定切點可取得的最新報價或明確標記前次公布；不以後續行情補寫。

## 結論（BOTTOM LINE）

> 美國居民未來預期的逆轉值得單獨警戒，尤其在油價週幅已升高、Fed仍偏緊的環境。但近期信用利差收斂、台韓AI訂單與實際支出是有效反證。當前應辨別折現率、產業政策與實體需求三條傳導，等待硬數據再決定是否升級黃燈。

本輪 TRIGGERED，分類 TACTICAL，維持 YELLOW；不構成模型、交易或特定股票買賣指令。
<<<REPORT_END>>>
