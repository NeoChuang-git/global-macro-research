<<<REPORT_BEGIN>>>
---
research_status: COMPLETE
report_type: MACRO_TAIWAN_EARLY_WARNING
run_id: MTW-20261230-1600-taiwan-flow-divergence
generated_at_taipei: 2026-12-30T16:11:25+08:00
coverage_start_taipei: 2026-12-30T15:00:00+08:00
coverage_end_taipei: 2026-12-30T16:00:00+08:00
report_name: Global Macro Early Warning
title: Global Macro Early Warning｜台股收漲卻遭外資現貨轉賣、期貨連增空，權值集中掩蓋資金轉弱
format_version: 2
trigger_status: TRIGGERED
risk_light: YELLOW
classification: TACTICAL
slug: taiwan-flow-divergence
---
# Global Macro Early Warning｜台股收漲卻遭外資現貨轉賣、期貨連增空，權值集中掩蓋資金轉弱

## 核心警報摘要（EXECUTIVE TAKE）

> 今天的新增警報不是台股下跌，而是上漲背後的風險承擔明顯變弱：外資現貨買盤中斷、台指期淨空單連兩日增加，台積電貢獻了幾乎全部指數漲點。這是戰術性籌碼警報，尚未形成基本面衰退或全球流動性危機。

- 現貨外資由連續四日買超轉為賣超，期貨空單則反向增加；兩種市場同向偏防禦，但不能辨認是否由同一投資人操作。
- 市場廣度（Breadth）較前一日大幅回縮，中型股與櫃買指數收黑；指數正報酬不再代表廣泛買盤。
- 韓國記憶體雙雄收跌、傳統DRAM現貨續弱，台灣先進製程相對強勢；產業分化較全球全面性風險趨避更明顯。
- 高利率仍限制估值（Valuation），但美股期貨小幅正報酬、信用利差尚未擴大，油氣價格下跌；保留黃色警戒。
- 下一確認是台幣正式收盤、官方法人現貨原表，以及下一交易日外資期現與廣度是否持續同步惡化。

## 訊號變化總覽（SIGNAL DELTA）

| 訊號 | 前值→目前 | 方向／Delta | 嚴重度 | 信心 | 跨資產確認 | 台灣關聯 |
|---|---|---|---|---|---|---|
| 台灣外資資金流（taiwan_foreign_flow） | +224.44→−164.41億元；TX −101,994→−104,552口 | ↘ 惡化／轉賣且淨空增 | 3/5 | 中高 | 期現、廣度、TWD代理 | 高 |
| 半導體相對弱勢 | SOX−1.96%；韓雙雄續跌、台半導體+1.31% | → 分化、未新觸發 | 3/5 | 中高 | 韓股、台股反向 | 高 |
| 記憶體週期 | DDR4 16Gb 63.625→62.00；DDR5持平 | ↘ 既有惡化延續 | 3/5 | 中高 | 韓雙雄下跌 | 高 |
| 能源通膨 | TTF 64.55→63.65；Brent 89.37→88.15 | → 價格壓力下降、庫存脆弱 | 3/5 | 中 | 油氣同跌、未達幅度 | 高 |
| 美國利率／信用 | 10Y 5.064→5.077%；HY 3.53→3.52%（12/28） | → 高利率維持，信用無新惡化 | 3/5 | 中 | 股指期貨仍正 | 高 |

### Signal #1｜台灣外資現貨轉賣與期貨增空

**Severity 3/5｜Confidence 中高｜TACTICAL｜Risk Light：YELLOW → YELLOW**

- **What changed（FACT）：** 盤後兩家獨立新聞編輯部報出外陸資（不含自營）淨賣164.41億元，昨日買224.44億元。原TWSE當日BFi82U讀取尚無原表。
- **期貨（FACT）：** TAIFEX TX外資多單4,192口、空單108,744口，淨額−104,552口。昨日−101,994，淨空增加2,558口。本日淨交易−2,391口是另一統計量。
- **Persistence：** 現貨為轉賣第一日，期貨連兩日淨空增加共5,920口；尚未突破12/21的107,488口。不能把單日轉賣視作持久趨勢。
- **Breadth：** TWSE 521漲、441跌、104平，相較前日832漲、167跌、73平。中型100跌0.22%，櫃買跌0.26%。漲跌比由約4.98降至1.18。
- **Consensus／revision：** 法人流向非經濟預測發布，目前無可核驗市場共識；現貨來源屬兩媒體初報，未拿到當日TWSE原表，不假造官方修正。
- **方向語義（INFERENCE）：** 原始現貨流量下降、淨空數增加，表示邊際防禦；因此台股風險承擔與估值支持 ↘ 惡化，並不等於外資確定全面放空或盈利下修。

#### 機制

現股與期貨是不同部位（Positioning）工具。外資可以現股減碼，同時提高避險比例；也可能是不同投資者各自進行年底風險調整。公開彙總資料無法分辨動機、現貨與衍生品逐戶對應，也不能直接轉換成實際跨境匯出金額。

台積電上漲35元，媒體估計貢獻指數283點、占總漲點約94%。高權重標的放大指數表現，但廣度、非權值股及成交額呈現不同風險偏好。

#### 市場定價

昨日外資現貨連買四日累計約598.88億元；今日扣除後，近五日仍約434.47億元淨買。這不支持宣告外資持續撤離；然而在同一連買期間期貨淨空回升，說明風險預算尚未完全恢復。

今日媒體可比成交值4,584.11億元，昨日5,271.72億元，減少13.04%。TWSE股票類成交額4,301.26億元及含其他證券總額4,695.08億元是不同口徑，不與媒體成交額混用。

#### 反向證據

投信買超14.92億、自營商買超64.05億，顯示其他資金仍有承接。台積電與半導體指數上升、近五日外資現貨仍淨買；台灣11月訂單與出口保持強勢。韓股疲弱與本地籌碼確認局部風險，但中、美、日股並非一致下跌。

#### 台灣傳導

即時：高權值集中令指數抗跌卻弱化持股廣度；高波動中小型與供應鏈估值較易承壓。數週至數月：若外資轉賣延續及美元兌台幣上行，外幣資金報酬受侵蝕並放大避險需求。1–3季：只有產業訂單（Order）、庫存（Inventory）與前瞻指引（Guidance）同步轉弱，才可升級基本面警示。

#### 下一確認條件

- 官方BFi82U現貨原始資料完整發布；TWD央行正式收盤與外匯成交量。
- 下一交易日現貨連賣、TX淨空突破近期高點、個股跌多漲少且成交放大，確認由戰術性轉持續趨勢。
- Kill condition：外資恢復現貨淨買、期貨淨空回補且中型股/櫃買與權值股同向改善，則本輪風險訊號消退。

---

## 為何重要（WHY IT MATTERS）

1. **Data／Policy：** 昨日大幅反彈後，法人現貨方向轉負，期貨淨空持續增加。年底低流動性使集中買盤對指數的影響加大。
2. **Rates／FX／Credit／Liquidity：** 美國實質與名目殖利率（Real Yield / Yield）高檔，美元強而台幣代理小貶；資產折現與匯率風險仍在。信用利差（Credit Spread）未擴大，排除已確認的全球資金壓力。
3. **Sector／Flows：** 台積電權重支撐大盤，電腦、電子零組件與通路相對落後；韓國記憶體下跌驗證半導體內部分化。
4. **Earnings／Valuation：** 價格與資金訊號先傳至本益比；若記憶體價格/出貨及AI客戶資本支出（CapEx）實際同步下修，才影響營收（Revenue）、毛利率（Gross Margin）與每股盈餘（EPS）。
5. **Taiwan：** 高外資持股與美元計價供應鏈使台股對風險預算變動敏感；當前宜區分指數風險、產業風險及基本面證據，而非將指數上漲直接解讀為市場全面復原。

## 總經與政策細節（MACRO / POLICY DETAIL）

| 家族 | 最新資料／時間 | 訊號解讀 |
|---|---|---|
| Growth | Q3 GDP +4.3%年率；Q4 GDPNow 0.8%（12/23） | 需求混合，非新衰退確認 |
| Inflation | 11月核心PCE +0.2% m/m、3.4% y/y；headline 3.8% y/y | 核心月率降溫，年率偏高 |
| Labor | 11月非農 −6千；10月+144千修正值；12/17初領181千 | 非農弱但非全面失業擴散 |
| Fed | 12/9提高至4–4.25%；Reuters 1月再升息機率83.8% | 市場預期非Fed承諾；紀要03:00未出 |
| Rates | 2Y4.870%、10Y5.077%、30Y5.470%；2s10s +20.7bp | 小幅名目利率上升，期限溢酬高 |
| Liquidity | SOFR4.22%、週均準備金下降，TGA增加 | 年末季節性資金吸收，需等隔夜資料 |
| Credit | HY 3.52%（12/28），H8部分貸款增加，SLOOS局部收緊 | 不支持全面信用事件 |
| Fiscal | 2/5/7Y標售需求偏弱，最後7Y cover2.30 | 既有期限供給折價 |
| FX | DXY106.81、JPY162區域、TWD代理33.042 | 美元高位非新急升 |
| Commodities | 能源五項詳表；歐洲庫存缺口仍大 | 通膨尾部與近端價格緩和並存 |
| Trade | 美11月商品逆差162.7bn；實際出口管制新訂單影響不可得 | 貿易與資本品需求混合 |
| Asia/Taiwan | 韓產量下滑而出口強；台灣籌碼轉弱、訂單仍強 | 市場週期與基本面週期分開 |

**FACT：** 12/30 16:00台灣時點，12月FOMC會議紀要尚未發布；市場定價的高升息機率不能當成新的官方政策。

**MARKET EXPECTATION：** 12/30晚間Chicago PMI、EIA油庫存及12/31凌晨Fed紀要是下一個反證或確認時點。12/31中國PMI、1/1韓國出口、1/14台積電法說為產業基本面更新時點。

**INFERENCE：** 目前折現率壓力比資金管道斷裂更符合觀測值，外資減碼不應單憑方向解讀為槓桿去化或資金外逃。

## 跨資產確認（CROSS-ASSET CONFIRMATION）

| 資產 | 最新／前值 | 變化與時間 | 判讀 |
|---|---|---|---|
| UST 2Y | 4.870 / 4.864% | +0.6bp 12/30盤中 | 高位但非shock |
| UST 10Y | 5.077 / 5.064% | +1.3bp 12/30盤中 | 折現率偏高 |
| UST 30Y | 5.470 / 5.460% | +1bp 12/30盤中 | 長端壓力維持 |
| 10Y實質／curve | 2.87%（12/28）／20.7bp | 2s10s前20bp；實質非即時 | 期限溢酬與通膨預期未可完全拆分 |
| HY信用利差 | 3.52 / 3.53% | −1bp，12/28 | 未確認壓力 |
| VIX／MOVE | 15.55 / 15.43；88.69 (12/28) | VIX+0.12，MOVE最新日未得 | 風險波動尚平穩 |
| DXY／JPY／EUR | 106.81；162.3–162.5；約1.062 | 盤中非同步 | 美元近高點，日圓微升 |
| USD/TWD | 33.042 / 32.993（同源盤中） | +0.15%；官方昨33.025 | 今日央行收盤未發布/未取得 |
| Gold futures | 3570.15 / 3556.2 | +0.39% 盤中 | 金價與債息微升，非危機 |
| S&P / Nasdaq / SOX | 7393.40 / 24936.33 / 9634.80 | −0.34/−0.61/−1.96% 美12/29收 | 科技相對弱 |
| ES / NQ | 7461.75 / 28106.00 | +0.09 / +0.30% 12/30盤中 | 未同步下跌 |
| 日韓 | Nikkei61060.46 / KOSPI5177.80 | +0.50% / −1.16% 收盤 | 國別分歧 |
| 中港 | Shanghai3583.57 / HSI22708.50 | 約+0.55 / +0.94%；香港尚未確認收盤 | 未全面risk-off |
| TAIEX／OTC | 39075.91 / 299.96 | +0.78 / −0.26% 收盤 | 指數與中小型分化 |
| TWSE半導體 | 1343.63 | +1.31%，相對大盤+0.53pp | 大型股強 |
| TSMC ADR／現貨 | $342.59(12/29) / NT$2175(12/30) | ADR−1.56%、現股+1.64% | 非同步；5股/ADR、匯33.042約NT$2264，價差約4.1% |
| Samsung／SK Hynix | ₩176100 / ₩1120000 | −2.76% / −2.85%韓國收盤 | 記憶體負向確認 |

盤中市場報價來自不同時間，不做同步高頻因果推斷。10年實質殖利率、HY OAS、SOFR、MOVE最近可得為12/28，新的12/29／30觀測尚未取得。

### 強制能源五項（energy_inflation）

| 核心輸入 | 最新／前次可比 | 1D／7D | 5D／20D | 20D high/low | 分位/z | 來源時間／可得性 |
|---|---|---|---|---|---|---|
| lng_jkm USD/MMBtu | 20.455 / 20.665 | −1.02%／−4.10% | −2.32%／−25.43% | 27.445/20.255 | 10%/−1.23 | 12/29 CME代理；12/30正式評估 UNAVAILABLE |
| gas_ttf EUR/MWh | 63.650 / 64.550 | −1.39%／−4.29% | −5.66%／−24.79% | 87.9/63.115 | 0%/−1.48 | ICE 12/30盤中385口，前日為結算 |
| oil_brent USD/bbl | Feb88.15 / 89.37 | −1.37%／UNAVAILABLE | UNAVAILABLE | UNAVAILABLE | UNAVAILABLE | Reuters 07:20UTC近月，今日到期 |
| oil_brent rolling March proxy | 86.26 / 87.18 | −1.06%／−2.48% | −3.79%／−3.60% | 96.55/82.61 | 20%/−1.01 | 12/30 March盤中；非Feb直接歷史 |
| oil_wti USD/bbl | Feb77.96 / 78.93 | −1.23%／代理−3.95% | 代理−3.35%／−4.21% | 88.09/75.57 | 15%/−1.15 | Reuters 07:20UTC；同月二級盤中78.08 |
| eu_gas_storage %full | 54.6 / 54.7 | −0.1pp、−1.1TWh／UNAVAILABLE | UNAVAILABLE | UNAVAILABLE | UNAVAILABLE | GIE gas day12/29，GasAlpha 23:32UTC |

**計算口徑：** 5D/20D為最近完成交易日相對5/20個交易日前的收盤變化，排除12/25假日重複及週日零星報價；7D是目前相對七曆日前。20D區間採日高低，分位與z採前20個完整交易日收盤經驗分布，非長期歷史分位。JKM Dec16換月階差使20D不代表同合約變動，不可用作20D趨勢；日資料不是即時成交。LNGInsights 12/30標稱20.45為來源再轉載的評估，未提供原始Platts當日時間，不能聲稱刷新原始JKM。

**能源條件檢核：** JKM/TTF均未達1D 8%或5D 15%；Brent/WTI未達1D 5%或5D 10%；沒有價格中度門檻，雖油氣同方向，breadth未觸發。TTF盤中低63.200仍高於前20D低63.115。歐庫存同季五年均71.9%，缺口17.3pp持續超過門檻，但不是本時段新增壓力；7D路徑及五年上下界未取得。

**反證：** API稱上週美原油庫存增850萬桶，EIA官方數據本時段未出；現貨美國LNG到港、較暖天候及短期供給替代支撐氣價下行。EU LNG送出7日均4,231 GWh/d vs去年4,036；終端49%滿。沙國供給實際受影響流量、運費及曲線（backwardation/contango）可比全曲線未核實，不能以地緣事件單獨觸發；Feb對March近月價格存在升水但報價不同時，非精確曲線。

**台灣傳導：** 若冬季氣庫存不足使LNG進口合約及運費上升，台灣電力、石化、航運及電力密集製造成本可能受壓；TWD走弱會放大美元能源成本。當前價格壓力回落但低庫存存續，方向暫中性，不直接推論單一公司獲益，能源與核心通膨訊號分別觀察。

## 證據與反向證據（EVIDENCE VS COUNTER-EVIDENCE）

| 支持風險警訊 | 反向證據 | 判斷 |
|---|---|---|
| 現貨外資由買轉賣；TAIFEX官方期貨淨空連增 | 近五日仍淨買約434.47億 | 戰術性、需下一日確認 |
| 台積電貢獻約94%漲點；廣度縮窄 | 股價正報酬、漲家仍多於跌家 | 非全面賣壓 |
| 韓雙雄下跌、DDR4傳統現貨走弱 | DDR5持平、先進製程強 | 記憶體子族群非AI全面反轉 |
| 台幣代理微貶；美利率高 | 央行正式收盤待確認；DXY變幅小、HY未惡化 | 未證實美元融資危機 |
| 歐洲低庫存 | 油氣價格下跌、LNG送出較去年高 | 尾部風險仍在非新增 |

## 台灣傳導（TAIWAN TRANSMISSION）

| 層級 | 機制 | 時間尺度 | 下一證據 |
|---|---|---|---|
| 估值（Valuation） | 外資減碼與高美債殖利率壓縮非權值及長久期股溢價 | 即時／數週 | 廣度、成交、實質殖利率 |
| 外需 | 韓國產量及庫存分化，台灣訂單仍強 | 數週／1–3季 | 法說及實際訂單、出口 |
| 金融條件 | 期貨部位增加避險可能降低風險承擔，不能確定槓桿去化 | 即時／數週 | 保證金、信用利差、期貨OI |
| 匯率 | TWD微貶放大外幣成本及外資報酬波動 | 即時／數週 | 央行收盤、匯市量、DXY |
| 日本放大器 | 日圓弱增加日本出口商競爭力，設備進口成本隨幣值轉變 | 數週／數季 | 日圓、BOJ、設備訂單 |
| 中國放大器 | 需求偏弱及晶片出口管制改變訂單結構 | 數週／1–3季 | PMI、實際許可、公司指引 |
| 能源 | LNG、電力、進口性通膨、物流成本與毛利敏感度 | 數週／1–3季 | JKM、TTF、油氣庫存/電價 |

## 產業／股票敏感度（INDUSTRY / EQUITY SENSITIVITY）

| 產業 | 市場訊號 | 基本面驗證 |
|---|---|---|
| 大型先進製程／代工 | 台積電相對強，指數集中度升 | Q4指引、1/14法說，未見實際訂單取消證據 |
| 記憶體／模組 | 韓雙雄與傳統DRAM續弱，南亞科283.5、−1.39% | DRAM合約、庫存、HBM與DDR4分拆 |
| AI伺服器／零組件 | 電腦週邊−1.25%、零組件−0.47% | 客戶訂單、CapEx、毛利率與出貨 |
| 電子通路 | −2.18%，反彈未擴散 | 周轉、消費庫存與需求 |
| 傳產、運輸、能源 | 部分上漲，油價卻回落 | 需區分運價、能源成本及實際供給 |
| 金融 | +0.72%，本地市場不全面風險趨避 | 資產品質、利率風險、債券評價 |

本表呈現機制敏感性，不是單股買賣建議。個股當日價格變化不是財報或指引變動。

## 市場週期 vs 基本面週期

市場週期（Market Cycle）已顯示外資風險承擔縮小與反彈品質下降。今日兩個獨立市場指標：現貨轉負與期貨淨空增加，以及獨立的價格廣度確認，達戰術性研究觸發。外資現貨原表尚未取得，先以兩家媒體交叉及期貨官方確認。

基本面週期（Fundamental Cycle）尚未同步逆轉。台灣11月出口與外銷訂單強勢、SEMI設備數據及WSTS預測延續AI投資；韓國金額出口與實際量產分化，需要觀察庫存與價格。Micron的近期指引與台積電原有Q4前瞻指引是反證，不能用單日股價取代。

> 如果下個交易日只剩台積電帶動指數、外資繼續賣現股並增加空單，應提高對市場週期風險的重視；若訂單、信用與企業資本支出沒有同步惡化，仍不應宣告AI基本面反轉。

## 分類與風險燈號變化（CLASSIFICATION & RISK LIGHT DELTA）

| 分類 | Prior → Current | 根據 |
|---|---|---|
| Risk Light | YELLOW → YELLOW | 台灣本地戰術警報；全球股指期貨正、信用未同步擴大 |
| Classification | TACTICAL → TACTICAL | 現貨轉賣首日；期貨連2日增空、廣度縮窄 |
| Trigger status | TRIGGERED | 15–16時新增盤後現貨數據完成確認 |
| Regime Shift | 不成立 | 無兩個家族持久全球性共振，核心基本面反證仍在 |

判斷順序：需求與通膨沒有新的同向負面 shock；名目折現率高但未見資金管道壓力；韓台產業與全球股指呈差異，非全面risk-off；市場週期先於基本面變化；台灣現貨/期貨/廣度共振，但只具短期持續性，故局部觸發與風險等級維持分開。

## 情境矩陣（SCENARIO MATRIX）

| 情境 | 確認條件 | 台灣影響 | 反證／應對 |
|---|---|---|---|
| 基準：震盪的年底分化 | 期現偏防禦但現貨不連賣；美股期貨平穩 | 權值支撐、廣度不均 | 監測而非升級 |
| 改善：買盤擴散 | 外資連續回買、期貨淨空回補，中小型同漲 | 估值與流動性改善 | 解除本輪戰術警示 |
| 惡化：籌碼延續 | 現貨續賣、淨空創近期新高、量增且跌家大增 | 科技與中小型折現率風險提高 | 重新評估 YELLOW→ORANGE |
| 基本面壓力 | 半導體訂單、庫存、出貨及前瞻同步下修，信用利差擴大 | EPS估值雙重壓力 | 需兩家族、持續性及跨資產確認 |

## 下一確認條件（NEXT CONFIRMATION）

- 16:00–17:00央行正式USD/TWD與成交量；TWSE原始BFi82U日表。若原表修正，保留原初報與修正差異。
- 12/30 22:45 Chicago PMI及23:30 EIA，12/31 03:00 Fed minutes；檢查短端、實質殖利率與DXY／股指、信用利差是否同步變化。
- 12/31台灣下一交易日廣度、外資現貨/TX淨空及半導體相對強弱；韓、日市場跨年休市，不能沿用今日報價當明日即時資料。
- 12/30 17:50後下一階段TrendForce現貨，1/1韓國12月出口、1/14台積電法說及實際CapEx、主要公司庫存變化。
- 本輪警報消退：外資現貨恢復且淨空下降、非權值股廣泛回升；如台幣續貶、信用及風險指標同向惡化，再作燈號升級評估。

## SOURCE AUDIT

研究截止依原定16:00 cycle；發稿查核允許取得該時段已公布數據，之後新增的數據不倒填。官方來源優先，現貨初報及市場報價明確分級。未取得的共識、原始日序列、持倉逐戶資訊及高頻因果均標 UNKNOWN／UNAVAILABLE。

- **S1｜BEA 11月PCE、第三季GDP最終值**：https://www.bea.gov/news/2026/personal-income-and-outlays-november-2026。12/23；https://www.bea.gov/sites/default/files/2026-12/gdp3q26-3rd.pdf。
- **S2｜BLS 11月就業；USDOL 初領**：https://www.bls.gov/news.release/empsit.nr0.htm。月報；claims 12/17最新週資料，https://www.dol.gov/ui/data.pdf。
- **S3｜Atlanta Fed GDPNow、FHFA 房價**：https://www.atlantafed.org/research-and-data/data/gdpnow。12/23模型估計；FHFA 12/29發布 https://www.fhfa.gov/data/hpi。
- **S4｜BEA 個人消費與支出**：https://www.bea.gov/news/2026/personal-income-and-outlays-november-2026。11月原始統計。
- **S5｜Fed FOMC 12/9聲明與 Reuters 12/30期貨定價**：https://www.federalreserve.gov/newsevents/pressreleases/monetary20261209a.htm。https://www.reuters.com/world/africa/dollar-perched-near-22-month-high-ahead-fed-minutes-2026-12-30/；紀要未出。
- **S6｜FRED 實質利率、HY OAS、SOFR**：https://fred.stlouisfed.org/series/DFII10。https://fred.stlouisfed.org/series/BAMLH0A0HYM2；https://fred.stlouisfed.org/series/SOFR；12/28，非即時。
- **S7｜Investing 名目殖利率、DXY、股指期貨**：https://www.investing.com/rates-bonds/u.s.-10-year-bond-yield。https://www.investing.com/rates-bonds/u.s.-2-year-bond-yield；https://www.investing.com/rates-bonds/u.s.-30-year-bond-yield；https://www.investing.com/indices/usdollar；https://www.investing.com/indices/us-spx-500-futures；https://www.investing.com/indices/nq-100-futures；盤中頁面時間 02:19–02:40（畫面時區未獨立確認）；同源非同步。
- **S8｜Gold、VIX/MOVE**：https://www.investing.com/commodities/gold。https://streetstats.finance/markets/volatility；MOVE 12/28、VIX上日收盤二級報價；實質值滯後。
- **S9｜Fed H4.1/H8**：https://www.federalreserve.gov/releases/h41/current/default.htm。https://www.federalreserve.gov/releases/h8/current/；12/28發布。
- **S10｜Treasury auction 7Y、11月比較**：https://www.treasurydirect.gov/instit/annceresult/press/preanre/2026/R_20261229_2.pdf。https://www.treasurydirect.gov/instit/annceresult/press/preanre/2026/R_20261125_3.pdf；https://tbilldesk.com/auctions/2026-12-29-7-year-note-91282cse2/。
- **S11｜SLOOS、Census advance indicators**：https://www.federalreserve.gov/data/sloos/sloos-202610.htm。https://www.census.gov/econ/indicators/current/index.html。
- **S12｜亞洲收盤與匯率：Yonhap、WSJ、Reuters**：https://en.yna.co.kr/view/AEN20261230005151320。https://www.wsj.com/finance/stocks/nikkei-falls-0-2-dragged-by-chip-stocks-49aff768；https://www.reuters.com/world/africa/dollar-perched-near-22-month-high-ahead-fed-minutes-2026-12-30/；韓國收盤07:00 UTC發布，日股06:00UTC收盤。
- **S13｜MOEA訂單、MOF出口**：https://www.moea.gov.tw/Mns/english/news/News.aspx?kind=6&menu_id=176&news_id=124902。https://www.mof.gov.tw/ENG/singlehtml/f48d641f159a4866b1d31c0916fbcc71?cntId=a7708930eed94c7780180bc7d1a7ad46；11月。
- **S14｜TWSE官方指數與個股、亞洲收盤**：https://www.twse.com.tw/exchangeReport/MI_INDEX?response=html&type=ALLBUT0999。https://www.twse.com.tw/exchangeReport/MI_INDEX?response=html&type=IND；https://en.yna.co.kr/view/AEN20261230005151320；12/30。
- **S15｜TAIFEX 官方及券商交叉資料（IBFS）**：https://www.taifex.com.tw/enl/eng3/futContractsDate。https://www.ibfs.com.tw/APP/EManager/ScreenStock/Data/GetTXFutures.ashx；12/30 TX 長短與淨額一致；不混入微台/小台。
- **S16｜JKM/TTF日資料**：https://www.investing.com/commodities/lng-japan-korea-marker-platts-futures-historical-data。https://www.investing.com/commodities/ice-dutch-ttf-gas-c1-futures-historical-data；https://lnginsights.com/prices；12/29 JKM期貨評估代理；TTF 12/30盤中。
- **S17｜Brent/WTI 遠月滾動時間序列**：https://www.investing.com/commodities/brent-oil-historical-data。https://www.investing.com/commodities/crude-oil-historical-data；Brent March與Feb分開；WTI同月報價時間不同。
- **S18｜GIE/AGSI+二級資料 GasAlpha**：https://gasalpha.com/eu-storage。https://agsi.gie.eu/；12/29 gas day，建站12/29 23:32UTC；直接AGSI原始日序列未取得。
- **S19｜Reuters 油價、WSJ供給**：https://www.reuters.com/business/energy/oil-prices-dip-despite-fresh-houthi-strikes-saudi-energy-facilities-2026-12-30/。https://www.wsj.com/finance/commodities-futures/oil-declines-as-supply-recovery-offsets-diplomacy-stall-2b6c9c42；Reuters 07:20UTC報價；API非EIA。
- **S20｜TrendForce DRAM 14:40、合約預測、Yonhap**：https://www.trendforce.com/price/dram/lpddr_spot。https://www.trendforce.com/presscenter/news/20261229-13376.html；https://en.yna.co.kr/view/AEN20261230005151320；官方產業評估非成交tick。
- **S21｜Korea MOTIR 出口、Micron財報**：https://english.motir.go.kr/eng/article/EATCLdfa319ada/2816/view?bbsCdN=2。https://investors.micron.com/news/press-release/2026/Micron-Technology-Inc--Reports-Record-Results-for-the-First-Quarter-of-Fiscal-2027/；11月出口與12/17財報。
- **S22｜WSTS/SEMI產業資料、TSMC IR**：https://www.wsts.org/esraCMS/extension/media/f/WST/7884/WSTS-Autumn-FC-Release-2026-12-01-draft.pdf。https://www.semi.org/en/semi-press-release/global-semiconductor-equipment-billings-increased-45-percent-year-over-year-in-q3-2026-semi-reports；https://investor.tsmc.com/english/quarterly-results/2026/q3；預測與實際分開。
- **S23｜Oracle 10Q及Reuters（融資新聞）**：https://www.sec.gov/Archives/edgar/data/1341439/000119312526497485/orcl-20261130.htm。https://www.reuters.com/technology/oracle-borrowing-up-16-billion-buy-openais-jalapeo-chips-information-reports-2026-12-30/；非新提款，媒體貸方身份不一致。
- **S24｜韓國國家資料處 11月產業活動**：https://m.korea.kr/briefing/pressReleaseView.do?newsId=156795911。https://en.yna.co.kr/view/AEN20261230001300320；12/30發布。
- **S25｜中國NBS PMI及工業利潤**：https://www.stats.gov.cn/english/PressRelease/202612/t20261201_1965979.html。https://english.www.gov.cn/archive/statistics/202612/27/content_WS6b30c261c6d00ca5f9a0f1c2.html；11月。
- **S26｜中國政策與上海/香港行情**：https://www.ndrc.gov.cn/xxgk/zcfb/tz/202612/t20261229_1410918.html。https://www.investing.com/indices/shanghai-composite；https://www.investing.com/indices/hang-sen-40；香港盤中。
- **S27｜日本產業數據/日股收盤**：https://www.reuters.com/markets/asia/japan-november-factory-output-edges-up-02-month-on-month-2026-12-28/。https://www.wsj.com/finance/stocks/nikkei-falls-0-2-dragged-by-chip-stocks-49aff768；Reuters搜尋摘要可見、原頁未取到。
- **S28｜外資現貨兩獨立媒體與官方查詢**：https://money.udn.com/money/story/5607/9971081?from=edn_maintab_index。https://gfe-desktop.cnyes.com/news/id/6709085/print；12/30 15:01後，均報−164.41億；https://www.twse.com.tw/zh/trading/foreign/bfi82u.html 原表查詢未返回當日內容；非獨立原始統計。
- **S29｜台灣央行與NDC、USD/TWD代理**：https://www.cbc.gov.tw/tw/lp-645-1.html。https://www.investing.com/currencies/usd-twd-historical-data；https://www.ndc.gov.tw/en/News_Content.aspx?n=4061A3F0B105B5AE&s=2584FD931F61B9AC&sms=E39F6CCF42B6E423；央行昨33.025；當日正式收盤未取得。
- **S30｜12/29前值與四日流向**：https://www.spf.com.tw/upload/sinopac/researchContent/1a2c0cf2a9500000bb82.pdf#page=1。https://www.businesstoday.com.tw/article/category/183008/post/202612290047/；https://goodinfo.tw/tw/ShowBuySaleChart.asp?CHT_CAT=DATE&STOCK_ID=%E5%8A%A0%E6%AC%8A%E6%8C%87%E6%95%B8；不同投信口徑標記。

### 完整訊號研究物件（21 canonical IDs／12 families）

下表以下逐項列出原始數據、差異、持續廣度、市場反應、傳導、雙向證據、嚴重度/信心及解除條件。無可驗共識或修正均不補造。來源代號見上；一般頻率以最近公開觀測為準，非本時段新資料不冒稱新事件。

#### us_growth_momentum｜Growth

- **What changed：** 第四季預估降到0.8%，房價／消費動能分化。
- **Current / Prior / Consensus / Revision（FACT／MARKET EXPECTATION）：** Q3 GDP 4.3%年率；Q2 2.2%；Q4 GDPNow 0.8%(12/23)；10月FHFA月減0.6% vs預期+0.1%；前月修正0→+0.1；未列共識／修正=UNAVAILABLE。
- **Rate of change／Persistence／Breadth：** Q3增2.1pp；Q4模型低3.5pp；不同頻率不可直接比較；Q4預估持續偏弱，尚非實際GDP；住宅較弱、AI投資及消費較強。
- **Market reaction：** 美股上日小跌，期貨反彈。
- **Causal mechanism（INFERENCE）／Cross-asset confirmation：** 需求減速壓盈利，但可減少緊縮壓力；信用利差未擴大、殖利率仍高。
- **Evidence／Counter-evidence：** S1,S2,S3；GDPNow非實際；Q3私人最終銷售5.5%。
- **Taiwan transmission／Horizon：** 外需與訂單，數週至1–3季。
- **Severity／Confidence：** 2/5；中。
- **Next confirmation／Kill condition：** 1/4 GDPNow、12/30 Chicago PMI；需求與新訂單回升且無通膨反彈。

#### us_inflation_momentum｜Inflation

- **What changed：** 核心月增較前月降幅，年率仍高。
- **Current / Prior / Consensus / Revision（FACT／MARKET EXPECTATION）：** 11月核心PCE+0.2% m/m vs+0.3%，+3.4% y/y；headline +0.1%/+3.8%；共識/獨立修正未核實；未列共識／修正=UNAVAILABLE。
- **Rate of change／Persistence／Breadth：** 核心月率−0.1pp；單月減速不等於持續回落；能源弱、核心仍黏。
- **Market reaction：** 10Y高位，油氣下跌。
- **Causal mechanism（INFERENCE）／Cross-asset confirmation：** 核心降溫改善折現率；但年率高使Fed維持警戒；油氣同方向、利率未確認寬鬆。
- **Evidence／Counter-evidence：** S1,S4,S16；政策利率仍上行、PCE年率高。
- **Taiwan transmission／Horizon：** 估值及輸入成本，數週至數月。
- **Severity／Confidence：** 2/5；中。
- **Next confirmation／Kill condition：** 12月PCE與CPI、利率定價；核心連續重新加速。

#### labor_market_cooling｜Labor

- **What changed：** 11月新增職位轉負但初領低。
- **Current / Prior / Consensus / Revision（FACT／MARKET EXPECTATION）：** 非農−6千 vs 10月+144千（修正）；12/17初領181千；即時共識未核實；未列共識／修正=UNAVAILABLE。
- **Rate of change／Persistence／Breadth：** 月增少150千；初領未呈同向壓力；單月非農，修正風險高；就業 vs 申請失業救濟分歧。
- **Market reaction：** 未見廣泛信用擴張。
- **Causal mechanism（INFERENCE）／Cross-asset confirmation：** 過熱緩和可降低升息，但失業若擴散會減少消費；HY OAS 3.52%、未同步惡化。
- **Evidence／Counter-evidence：** S2,S6；初領低，第三季成長仍強。
- **Taiwan transmission／Horizon：** 美國消費電子外需，1–3季。
- **Severity／Confidence：** 2/5；中。
- **Next confirmation／Kill condition：** 新一輪claims及12月非農；非農恢復且薪資不再過熱。

#### fed_policy_tightening｜Fed / Monetary Policy

- **What changed：** 1月升息高機率仍在定價，會議紀要未發布。
- **Current / Prior / Consensus / Revision（FACT／MARKET EXPECTATION）：** 12/9區間4–4.25%；1月升25bp機率83.8% vs一月前65.5%；昨日數字可比性有限；未列共識／修正=UNAVAILABLE。
- **Rate of change／Persistence／Breadth：** 較月前+18.3pp；數週鷹派預期；2Y高位，美元近22月高。
- **Market reaction：** 美股前日偏弱，今早期貨小幅正。
- **Causal mechanism（INFERENCE）／Cross-asset confirmation：** 短率上行提高資金及長久期資產折現率；UST 2Y、DXY，未見信用擴張。
- **Evidence／Counter-evidence：** S5,S7；今輪DXY接近平盤，核心PCE月率回落。
- **Taiwan transmission／Horizon：** 估值/TWD，數週至數月。
- **Severity／Confidence：** 3/5；中高。
- **Next confirmation／Kill condition：** 12/31 03:00紀要及1月定價；市場升息機率持續下調且通膨下降。

#### rates_shock｜Rates / Term Premium

- **What changed：** 今日名目殖利率小升，未新增劇烈波動。
- **Current / Prior / Consensus / Revision（FACT／MARKET EXPECTATION）：** 2Y 4.870/4.864%；10Y 5.077/5.064%；30Y 5.470/5.460%；實質10Y 2.87% 12/28；無共識/修正；未列共識／修正=UNAVAILABLE。
- **Rate of change／Persistence／Breadth：** 2Y+0.6bp，10Y+1.3bp，30Y+1.0bp；2s10s20.7bp vs20.0；高檔持續，小時增量小；長短端同升但幅度有限。
- **Market reaction：** ES+0.09%、NQ+0.30%。
- **Causal mechanism（INFERENCE）／Cross-asset confirmation：** 利率高限制PE，並非新資金管道失靈；HY OAS未擴大、MOVE滯後。
- **Evidence／Counter-evidence：** S6,S7；期貨走穩、金價漲。
- **Taiwan transmission／Horizon：** 高本益比科技估值，即時/數週。
- **Severity／Confidence：** 3/5；中。
- **Next confirmation／Kill condition：** 10Y/實質和MOVE更新；殖利率回落且股市廣度改善。

#### gold_treasury_divergence｜Rates / Term Premium

- **What changed：** 黃金和殖利率同小升，證據尚不足。
- **Current / Prior / Consensus / Revision（FACT／MARKET EXPECTATION）：** gold futures 3570.15 vs3556.2；10Y5.077 vs5.064；即期/期貨不同；無共識及修正；未列共識／修正=UNAVAILABLE。
- **Rate of change／Persistence／Breadth：** 金+0.39%；10Y+1.3bp；單時段變化，非趨勢；缺長端實質同步。
- **Market reaction：** 股指期貨反彈。
- **Causal mechanism（INFERENCE）／Cross-asset confirmation：** 避險需求與財政期限風險可能並存，不能從金價單因歸因；信用利差窄、DXY平。
- **Evidence／Counter-evidence：** S7,S8；油跌，有些亞洲股市反彈。
- **Taiwan transmission／Horizon：** 外資配置與折現率，即時/數週。
- **Severity／Confidence：** 1/5；低。
- **Next confirmation／Kill condition：** 實質殖利率、黃金和信用利差同時檢查；兩資產關係回到常態且風險指標平穩。

#### usd_liquidity｜Liquidity / Market Plumbing

- **What changed：** 年末準備金週均下降，但非市場斷裂。
- **Current / Prior / Consensus / Revision（FACT／MARKET EXPECTATION）：** H4.1 12/28：準備金週均2950.373bn vs2995.713；TGA900.374 vs849.676；SOFR4.22 vs4.22 12/24；共識不適用；未列共識／修正=UNAVAILABLE。
- **Rate of change／Persistence／Breadth：** 準備金−45.34bn；TGA+50.698bn；SOFR持平；季節性，待跨年數據；隔夜市場平穩，基金流動性未證實。
- **Market reaction：** 期貨未顯著下跌。
- **Causal mechanism（INFERENCE）／Cross-asset confirmation：** 財政帳戶吸收資金可能減少市場緩衝，不能等同融資危機；HY OAS−1bp，SOFR不跳。
- **Evidence／Counter-evidence：** S6,S9；週三準備金回升約86.68bn。
- **Taiwan transmission／Horizon：** 金融條件及外資部位，即時/數週。
- **Severity／Confidence：** 2/5；中。
- **Next confirmation／Kill condition：** 12/29 SOFR、H4.1、repo；跨年資金正常化。

#### treasury_supply_stress｜Fiscal / Treasury Supply

- **What changed：** 三場偏弱標售屬既有壓力，未有新標售。
- **Current / Prior / Consensus / Revision（FACT／MARKET EXPECTATION）：** 2Y 69bn 4.864 cover2.47；5Y70bn 4.888 cover2.26；7Y44bn 4.985 cover2.30 vs2.43；尾差約1.4bp；修正無；未列共識／修正=UNAVAILABLE。
- **Rate of change／Persistence／Breadth：** 7Y cover−0.13；indirect50.5% vs58.2%；連續三個天期；本時段未新增；長債需求偏弱，多期限共振。
- **Market reaction：** 10Y5.077，無新跳升。
- **Causal mechanism（INFERENCE）／Cross-asset confirmation：** 供給增加、期限溢酬壓估值；2/5/7Y標售，信用壓力未同步。
- **Evidence／Counter-evidence：** S7,S10；短券標售需求較堅挺，SOFR平穩。
- **Taiwan transmission／Horizon：** 高久期股估值/全球利率，數週。
- **Severity／Confidence：** 3/5；中高。
- **Next confirmation／Kill condition：** 新標售、bid-to-cover、dealer吸收；標售恢復且期限殖利率回落。

#### credit_cycle｜Credit / Bank Credit

- **What changed：** 高收益債利差尚未確認壓力。
- **Current / Prior / Consensus / Revision（FACT／MARKET EXPECTATION）：** HY OAS3.52% (12/28) vs3.53% (12/24)，無盤中值；未列共識／修正=UNAVAILABLE。
- **Rate of change／Persistence／Breadth：** −1bp；最近數日收斂；僅HY代理，IG/銀行CDS未核實。
- **Market reaction：** 美股期貨微升。
- **Causal mechanism（INFERENCE）／Cross-asset confirmation：** 風險溢價仍支持信用供給；SOFR平，無廣泛風險跳升。
- **Evidence／Counter-evidence：** S6,S8；實質利率仍高，發布延遲。
- **Taiwan transmission／Horizon：** 企業再融資及設備資本支出，數週至數季。
- **Severity／Confidence：** 2/5；中。
- **Next confirmation／Kill condition：** 新一日OAS、IG、CDS與違約率；利差連續擴張且融資成本升。

#### bank_credit_tightening｜Credit / Bank Credit

- **What changed：** 銀行信貸分項分化。
- **Current / Prior / Consensus / Revision（FACT／MARKET EXPECTATION）：** H8 12/16銀行信用20255.4bn vs20260.4；貸款+2.4bn、C&I+7.7bn；10月SLOOS部分小企業/CRE收緊；共識未核實；未列共識／修正=UNAVAILABLE。
- **Rate of change／Persistence／Breadth：** 總量−5bn，商業貸款增加；季度標準略偏緊；週度存量仍混合；小企業/CRE較弱；大型C&I較穩。
- **Market reaction：** HY未顯著擴大。
- **Causal mechanism（INFERENCE）／Cross-asset confirmation：** 銀行審貸提高門檻會延緩CapEx，但尚無全面縮表；H8 vs SLOOS交叉，市場未確認危機。
- **Evidence／Counter-evidence：** S9,S11；貸款存量部分增加。
- **Taiwan transmission／Horizon：** 中小企業及供應鏈融資，數週至1–3季。
- **Severity／Confidence：** 2/5；中。
- **Next confirmation／Kill condition：** 下次H8與SLOOS、信用利差；信貸標準放鬆且新增貸款回升。

#### fx_funding_stress｜FX / Global Dollar

- **What changed：** 美元高位但未加速，TWD盤中供需轉軟。
- **Current / Prior / Consensus / Revision（FACT／MARKET EXPECTATION）：** DXY106.7–106.8近乎持平；JPY162.3–162.5；EUR約1.062；USD/TWD vendor33.042 vs32.993，官方昨33.025；今日官方收盤未得；未列共識／修正=UNAVAILABLE。
- **Rate of change／Persistence／Breadth：** TWD代理+0.15%（貶值）；JPY小幅升值；年末美元強，台幣短線變動；亞洲貨幣分化、KRW1333 vs1330.3。
- **Market reaction：** 台股漲但韓股跌。
- **Causal mechanism（INFERENCE）／Cross-asset confirmation：** 美元成本與避險壓力上升，但缺跨幣基差實證；台外資流出與TWD代理同向，DXY未衝高。
- **Evidence／Counter-evidence：** S7,S12,S15；央行昨收平穩；FX成交量薄。
- **Taiwan transmission／Horizon：** 美元負債/進口成本/外資，即時。
- **Severity／Confidence：** 2/5；中。
- **Next confirmation／Kill condition：** 央行16–17時收盤、跨幣基差；美元走弱、台幣挺升、無資金利差壓力。

#### energy_inflation｜Commodities / Inflation Chain

- **What changed：** 油氣續跌；歐洲庫存低但未出現新惡化。
- **Current / Prior / Consensus / Revision（FACT／MARKET EXPECTATION）：** JKM20.455(12/29)；TTF63.650 vs64.550；Brent Feb88.15 vs89.37；WTI77.96 vs78.93；EU54.6 vs54.7%；詳能源表；未列共識／修正=UNAVAILABLE。
- **Rate of change／Persistence／Breadth：** gas/oil均跌1–1.4%；EU−0.1pp；五年差−17.3pp；低庫存持續但價格回落；油氣方向一致但未達幅度門檻。
- **Market reaction：** 油價弱、殖利率微升；非新通膨衝擊。
- **Causal mechanism（INFERENCE）／Cross-asset confirmation：** 進口成本短期緩和；庫存弱增加冬季尾部風險；油氣下跌、API庫存升，信用未擴大。
- **Evidence／Counter-evidence：** S16–S19；供應風險未量化、寒流與氣價反轉可能。
- **Taiwan transmission／Horizon：** LNG/電力/運價/TWD與科技毛利，數週至數季。
- **Severity／Confidence：** 3/5；中。
- **Next confirmation／Kill condition：** EIA、GIE日資料、JKM正式評估、TTF；庫存缺口縮小且油氣不反彈。

#### global_trade_cycle｜Global Trade / Supply Chain

- **What changed：** 貿易政策仍不確定；本時段未發現新可量化訂單限制。
- **Current / Prior / Consensus / Revision（FACT／MARKET EXPECTATION）：** 美11月商品逆差162.7bn vs149.7；出口210.9 vs217.5、進口373.6 vs367.1；資本品進口+5.2%（初值），共識/修正未核實；未列共識／修正=UNAVAILABLE。
- **Rate of change／Persistence／Breadth：** 逆差+8.7%，出口約−3.0%；單月，出口管制既有；資本品強、其他出口弱。
- **Market reaction：** 半導體國別分化。
- **Causal mechanism（INFERENCE）／Cross-asset confirmation：** 管制與關稅使供應鏈成本升，資本品需求可抵銷；韓國/台灣出口強，尚無全面同步下滑。
- **Evidence／Counter-evidence：** S11,S13,S20；出口訂單+79.4%，AI資本支出仍高。
- **Taiwan transmission／Horizon：** 外需、供應鏈，數週至1–3季。
- **Severity／Confidence：** 3/5；中。
- **Next confirmation／Kill condition：** 新規實際適用、許可/企業訂單；未影響訂單且出口持續。

#### semiconductor_relative_weakness｜China / Asia / Taiwan Cycle

- **What changed：** 韓股雙雄下跌但台灣大型晶圓代工撐盤。
- **Current / Prior / Consensus / Revision（FACT／MARKET EXPECTATION）：** SOX9634.80−1.96%上日；KOSPI−1.16%、Samsung−2.76%、SK−2.85%；TW semi+1.31% vs TAIEX+0.78%、TPEx−0.26%；未列共識／修正=UNAVAILABLE。
- **Rate of change／Persistence／Breadth：** 韓雙雄相對指數−1.6/−1.69pp；TW半導體+0.53pp；前兩日震盪，單日分化；記憶體弱、台灣大型股強，中型弱。
- **Market reaction：** 美期貨略漲，Korea跌。
- **Causal mechanism（INFERENCE）／Cross-asset confirmation：** 市場重估記憶體循環與出口管制，高久期風險擴散待證；TrendForce legacy跌、台灣外資反賣，非全球全線下跌。
- **Evidence／Counter-evidence：** S12,S14,S20,S21；日本科技走強，台積電現貨漲。
- **Taiwan transmission／Horizon：** 設備/封測/記憶體估值，即時及數週。
- **Severity／Confidence：** 3/5；中高。
- **Next confirmation／Kill condition：** SOX現金、韓國休市後續、台股半導體廣度；韓股/台灣非權值同步反彈。

#### ai_fundamental_cycle｜China / Asia / Taiwan Cycle

- **What changed：** AI訂單反證仍在，新貸款新聞非新提款。
- **Current / Prior / Consensus / Revision（FACT／MARKET EXPECTATION）：** WSTS 2026 1.8tn +127%、2027 2.6tn +44.1%預測；SEMI Q3設備48.84bn+45%；TSMC Q4指引52.3–54.3bn GM65–67%；Oracle15.7bn facility截至11/30未提款；未列共識／修正=UNAVAILABLE。
- **Rate of change／Persistence／Breadth：** 預測大幅上修但非當時實現值；多季投資，未證實今日反轉；HBM/先進製程 vs 消費分化。
- **Market reaction：** Korea半導體弱，TSMC強。
- **Causal mechanism（INFERENCE）／Cross-asset confirmation：** AI資本支出支撐營收；估值／融資變數限制預期；台灣訂單/SEMI、Micron guidance。
- **Evidence／Counter-evidence：** S13,S21,S22,S23；記憶體下修、Oracle報導身分矛盾。
- **Taiwan transmission／Horizon：** 先進製程/伺服器供應鏈，1–3季。
- **Severity／Confidence：** 2/5；中。
- **Next confirmation／Kill condition：** TSMC 1/14、Oracle提款與客戶合約；公司取消/下修訂單或CapEx。

#### memory_cycle｜China / Asia / Taiwan Cycle

- **What changed：** 下午DDR4再跌但仍屬已報告的傳統品類分化。
- **Current / Prior / Consensus / Revision（FACT／MARKET EXPECTATION）：** 14:40 DDR4 16Gb62 vs63.625（昨），eTT9.925 vs10.025；8Gb37.6 vs37.9；DDR5 49.141持平；Q1 DRAM預測+3–8%、NAND−3–8%；未列共識／修正=UNAVAILABLE。
- **Rate of change／Persistence／Breadth：** DDR4 −2.55% vs昨；兩日約−3.9%；11:00後−0.8%；兩日偏弱，非全部記憶體；傳統DDR4/8Gb弱、高階DDR5持平。
- **Market reaction：** 韓雙雄收跌，Nanya弱。
- **Causal mechanism（INFERENCE）／Cross-asset confirmation：** 消費補庫趨弱可能壓ASP及毛利；長約與HBM仍不同；股價與legacy spot一致。
- **Evidence／Counter-evidence：** S14,S20,S21；Micron FQ2指引強；HBM、企業SSD不同市場。
- **Taiwan transmission／Horizon：** 台灣記憶體與消費IC，數週至數季。
- **Severity／Confidence：** 3/5；中高。
- **Next confirmation／Kill condition：** 17:50下一評估、1月合約及公司guidance；現貨/合約穩定且庫存消化。

#### asia_export_cycle｜China / Asia / Taiwan Cycle

- **What changed：** 韓國產量/庫存訊號未新增，出口高基期。
- **Current / Prior / Consensus / Revision（FACT／MARKET EXPECTATION）：** 11月韓工業−0.2% m/m vs預期+1.7%、前−3.6%；半導體−1.9% vs−7.4%；半導體庫存+1.7%/+45.7% y/y；出口+264.9%；未列共識／修正=UNAVAILABLE。
- **Rate of change／Persistence／Breadth：** 兩月產量累減9.16%，庫存續升；兩月量價背離；生產、庫存與出口金額分化。
- **Market reaction：** 韓KOSPI及雙雄跌。
- **Causal mechanism（INFERENCE）／Cross-asset confirmation：** ASP高可托名目出口，量縮與庫存增削弱未來新增訂單；官方生產與出口、legacy價格。
- **Evidence／Counter-evidence：** S20,S24；韓出口仍強，台灣需求強。
- **Taiwan transmission／Horizon：** 台灣外需和供應鏈，1–3季。
- **Severity／Confidence：** 3/5；中高。
- **Next confirmation／Kill condition：** 1/1韓12月出口及下一產量；產量恢復、庫存下降、數量出口同步。

#### china_cycle｜China / Asia / Taiwan Cycle

- **What changed：** PMI收縮、工業獲利放緩，政策支持待落地。
- **Current / Prior / Consensus / Revision（FACT／MARKET EXPECTATION）：** 11月PMI49.4 vs49.3；新訂單49.4；工業利潤單月+4.9% vs+20.1%；1–11月+14.8% vs+16%；共識未核實；未列共識／修正=UNAVAILABLE。
- **Rate of change／Persistence／Breadth：** PMI+0.1，單月利潤增率−15.2pp；傳統需求偏弱，科技領先；高技術獲利增長、傳統弱。
- **Market reaction：** 上海3583.57+約0.55%、HK+約0.94%。
- **Causal mechanism（INFERENCE）／Cross-asset confirmation：** 需求弱但設備/政策刺激可抵銷；股市反彈未確認衰退。
- **Evidence／Counter-evidence：** S25,S26；科技獲利強；刺激政策尚不知實效。
- **Taiwan transmission／Horizon：** 中國訂單和供應鏈放大器，1–3季。
- **Severity／Confidence：** 2/5；中。
- **Next confirmation／Kill condition：** 12/31 09:30 PMI、訂單、政策細項；PMI回50以上且訂單廣泛提升。

#### japan_cycle｜China / Asia / Taiwan Cycle

- **What changed：** 日本科技股回升、日圓偏弱但本時段未再加速。
- **Current / Prior / Consensus / Revision（FACT／MARKET EXPECTATION）：** 11月IP+0.2% vs−1.4%／預期+1.2%；零售+2.2% yoy；BOJ1.5%；Nikkei61060.46+0.50%；JPY162.3–162.5；未列共識／修正=UNAVAILABLE。
- **Rate of change／Persistence／Breadth：** 產量較前+1.6pp低預期；股市反彈；月度修復偏弱；科技強、內需不均。
- **Market reaction：** Nikkei正、韓股負。
- **Causal mechanism（INFERENCE）／Cross-asset confirmation：** 日圓弱支持出口但輸入成本/BOJ緊縮增加風險；JPY偏強當日、亞洲分化。
- **Evidence／Counter-evidence：** S12,S27；股市收高、未見跨幣融資事故。
- **Taiwan transmission／Horizon：** 競爭／日本設備成本、匯率，數週至數季。
- **Severity／Confidence：** 2/5；中。
- **Next confirmation／Kill condition：** 日本休市後市場、薪資與BOJ；內需穩且匯價緩和。

#### taiwan_foreign_flow｜China / Asia / Taiwan Cycle

- **What changed：** 盤後新增現貨由連買轉賣，期貨續增空，指數由台積電集中貢獻。
- **Current / Prior / Consensus / Revision（FACT／MARKET EXPECTATION）：** 現貨+224.44→−164.41億；TX−101994→−104552口；投信+80.55→+14.92億；自營+73.43→+64.05億；共識不適用；官方現貨原表尚未讀取；未列共識／修正=UNAVAILABLE。
- **Rate of change／Persistence／Breadth：** 現貨差−388.85億；淨空增2558口（+2.51%）；兩日+5920口；成交量−13.05%（媒體同口徑）；現貨轉賣首日；期貨連2日增空；台指、現貨、期貨、廣度分歧；521/441/104 vs832/167/73。
- **Market reaction：** TAIEX+0.78%，TSMC+1.64%貢獻283點；mid100−0.22%、OTC−0.26%。
- **Causal mechanism（INFERENCE）／Cross-asset confirmation：** 風險承擔不足、權值拉抬掩蓋避險需求；無法辨認同一投資人；TAIFEX和券商獨立、雙媒體現貨、韓記憶體負、TWD代理微貶。
- **Evidence／Counter-evidence：** S12,S14,S15,S28；台股仍漲、近5日現貨淨買434.47億、投信及自營正，出口強。
- **Taiwan transmission／Horizon：** 估值/資金/避險/匯率，即時、數週。
- **Severity／Confidence：** 3/5；中高。
- **Next confirmation／Kill condition：** 官方現貨、TWD正式收盤，下一交易日買賣超/OI/廣度；外資現貨恢復、期空回補、成交及廣度同步復原。

#### taiwan_leading_cycle｜China / Asia / Taiwan Cycle

- **What changed：** 外銷訂單與領先指標分歧，現貨籌碼轉弱非實際基本面下滑。
- **Current / Prior / Consensus / Revision（FACT／MARKET EXPECTATION）：** 11月外銷訂單131.0bn+79.4% vs預估上緣123.82bn；出口92.73bn+44.8%；NDC39 vs40、領先103.08−0.18%；現貨盤後數據見上；未列共識／修正=UNAVAILABLE。
- **Rate of change／Persistence／Breadth：** 訂單超上緣約5.8%；出口仍強；領先第二月回落；實體強、領先略降，需觀察；電子/ICT主導，傳產分化。
- **Market reaction：** 台股指數上漲但中型股弱。
- **Causal mechanism（INFERENCE）／Cross-asset confirmation：** 高度集中AI需求使市場對單一產業定價敏感；外資/OI但外需仍正，無盈利下修同步。
- **Evidence／Counter-evidence：** S13,S15,S29；出口/訂單高增，台積電指引穩。
- **Taiwan transmission／Horizon：** 外需/估值/匯率，數週至1–3季。
- **Severity／Confidence：** 2/5；中。
- **Next confirmation／Kill condition：** 12月出口與訂單、NDC、公司法說；訂單擴散及領先指標反彈。

## 結論（BOTTOM LINE）

> 台股今天的指數反彈，不等同外資風險承擔恢復。新增的現貨轉賣與期貨空單再攀高，配合反彈廣度回縮，足以形成局部戰術性警報；但市場尚未證明全球信用危機或AI基本面反轉。YELLOW維持，等待下一交易日資金及廣度。

研究狀態 COMPLETE；觸發 TACTICAL，未升級 Risk Light。本報告只驗證原始Markdown內容及結構，不代表網站 renderer、同步或像素驗收。無法取得的資料已揭露，非捏造值。
<<<REPORT_END>>>
