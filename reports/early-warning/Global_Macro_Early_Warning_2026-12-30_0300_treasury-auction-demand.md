<<<REPORT_BEGIN>>>
---
research_status: COMPLETE
report_type: MACRO_TAIWAN_EARLY_WARNING
run_id: MTW-20261230-0300-treasury-auction-demand
generated_at_taipei: 2026-12-30T03:04:28+08:00
coverage_start_taipei: 2026-12-30T02:00:00+08:00
coverage_end_taipei: 2026-12-30T03:00:00+08:00
report_name: Global Macro Early Warning
title: Global Macro Early Warning｜美債2、5、7年標售連續偏弱，期限供給壓力擴大但尚未演變成流動性危機
format_version: 2
trigger_status: TRIGGERED
risk_light: YELLOW
classification: TACTICAL
slug: treasury-auction-demand
---
# Global Macro Early Warning｜美債2、5、7年標售連續偏弱，期限供給壓力擴大但尚未演變成流動性危機

## 核心警報摘要（EXECUTIVE TAKE）

> 美國財政部最後一筆今年度附息公債標售確認需求轉弱：七年券標售殖利率（Yield）較上次提高，得標比率低於近期平均，間接得標下降、交易商承接增加。2、5、7 年券三筆共 1,830 億美元的供給壓力取得新的廣度確認，但標售後十年殖利率跳升未能持續，信用與短錢市場尚未同步失序。

- **新增事實：** 七年券 440 億美元標售，得標殖利率 4.985%，投標倍數 2.30，較上月 2.43 下降；標售尾差約 +1.4–1.5bp。
- **需求結構：** 間接投標者得標比重降至 50.5%，交易商上升至 15.5%；這比僅觀察中標利率更值得留意。
- **市場定價（Market Pricing）：** 美股科技弱於大盤，美元及長端殖利率偏高；但高收益債利差最新值反而收窄，短期融資未見急變。
- **台灣：** 台股日盤廣度與現貨外資流入構成緩衝；期貨淨空增加、美股半導體續弱，反彈不等於估值壓力解除。
- **決策：** YELLOW → YELLOW；TACTICAL。增加監測財政供給與折現率風險，不將年末薄量的三次標售外推成結構性美元危機。

## 訊號變化總覽（SIGNAL DELTA）

| 訊號 | 前值→目前 | 方向／Delta | 嚴重度 | 信心 | 跨資產確認 | 台灣關聯 |
| --- | --- | --- | --- | --- | --- | --- |
| treasury_supply_stress | 7Y cover 2.43→2.30 | ↘ 惡化；尾差 +1.4–1.5bp | 4/5 | 高（事實） | 2/5/7Y需求共同偏弱 | 估值、融資 |
| rates_shock | 10Y 5.036→5.066% | ↘ 既存壓力；+3bp | 3/5 | 中高 | 金跌、美元升；標售後回落 | 長久期估值 |
| semiconductor_relative_weakness | SOX +0.84%→−1.96% | ↘ 既存；相對 Nasdaq −1.23pp | 3/5 | 中高 | TSM ADR −1.32% | 台股科技 |
| credit_cycle | HY OAS 3.53→3.52% | ↗ 微幅改善（滯後） | 2/5 | 高 | SOFR 不變 | 融資反證 |
| energy_inflation | EU缺口 −17.6→−17.4pp；氣油回落 | → 既有脆弱性 | 3/5 | 中 | BE 未上升 | 輸入物價 |
| taiwan_foreign_flow | 現貨買超／TX空單增加 | → 混合 | 3/5 | 高 | TWD微升、廣度回復 | 即時資金 |

### Signal #1｜美國公債供給壓力擴及七年券

**Severity 4/5｜Confidence 高（標售事實）／中高（機制）｜TACTICAL｜Risk Light：YELLOW → YELLOW**

- **What changed：** 七年券由已知待標售轉為實際確認需求偏弱，將同一年度末供給衝擊從兩個天期擴大至三個天期。
- **FACT：** 美國財政部 CUSIP 91282CSE2，認購金額約 1,010 億美元、得標 440 億美元；競爭性得標金額 438.89 億美元。
- **MARKET EXPECTATION：** 標售前 When-Issued（WI）約 4.970–4.971%；不同來源時點有差，尾差約 +1.4–1.5bp，而非 +27.7bp 的意外。
- **Revision：** 官方即時發布原始資料可查，目前未見更正。上月原始結果也已核對。12月29日的 6週票券未出現同樣需求轉弱。
- **INFERENCE：** 需求折讓、交易商承接及股債同步偏弱符合折現率壓力，但不證明外國央行拋售，也未證明市場出現資金斷裂。

| 標售 | 金額（USD bn） | 高收益率：11月→12月 | 投標倍數：11月→12月 | 尾差（bp） | 12月間接／交易商 |
| --- | --- | --- | --- | --- | --- |
| 2Y（12/28） | 69 | 4.700→4.864% | 2.65→2.47 | +0.4 | 56.0%／9.9% |
| 5Y（12/28） | 70 | 4.719→4.888% | 2.37→2.26 | +0.8 | 61.4%／9.8% |
| 7Y（12/29） | 44 | 4.708→4.985% | 2.43→2.30 | +1.4–1.5 | 50.5%／15.5% |
| 6W（12/29，對12/22） | 90 | 4.220→4.240%（折價率） | 2.76→2.84 | 不適用 | 不作結構推論 |

七年券本輪較上次高收益率 +27.7bp、投標倍數 −0.13；相對過去12次平均 2.48 低 0.18。間接得標比重由 58.2% 降至 50.5%（−7.7pp），交易商由 8.6% 升至 15.5%（+6.9pp）。

#### 機制

債券市場吸收新增供給時，中標價格必須較即期預期提供折讓。這會使借款要求報酬上升，並可能使長端期限溢酬（Term Premium）增加。然而，現有資料尚無法將殖利率變動精確拆成政策路徑、實質利率與期限溢酬，因此後者只屬機制推論。

#### 市場定價

MarketWatch／FactSet 在 12/29 13:50 ET 報導，十年殖利率標售前 5.061%，短暫升至 5.0713% 後回到 5.062%。此反應代表新增弱需求訊號已進入價格，但不是新的持續跳升。

#### 反向證據

六週國庫券投標倍數回升，12/28 高收益債信用利差（Credit Spread）收窄，SOFR 持平。兩年與五年券交易商承接占比仍約一成，故不能把所有投標者行為解釋為可用流動性耗盡。

#### 台灣傳導

長端美債殖利率越高，成長股預期現金流折現壓力越大。台灣資本密集科技產業與新建廠、先進封裝、伺服器供應鏈尤其敏感；但現有新訂單（New Orders）與公司指引尚未同步惡化。

#### 下一確認條件

若一月正常交易時段標售依然高尾差、低投標倍數、交易商負擔上升，同時實質殖利率及信用利差同步上升，則評估由 TACTICAL 轉向 TREND_FORMATION。若標售恢復正常且長端回落，撤銷此額外的供給折讓警戒。

---

## 為何重要（WHY IT MATTERS）

1. **政策及供給：** 已發生三筆不同天期標售折讓，七年券需求結構弱於自身歷史。利率升幅相較前一次標售不是尾差。
2. **利率、匯率、信用及流動性（Liquidity）：** 中長端融資成本可能偏高；美元走強、黃金走弱。若 SOFR 或信用利差仍穩定，主要是折現率而不是融資危機。
3. **產業及資金流（Flow）：** 半導體及長久期科技的估值敏感度高，年末輕量交易可能放大相對走弱；外資現貨流入與空單避險需分開。
4. **獲利與估值（Valuation）：** 未有新公司資本支出（CapEx）、毛利率（Gross Margin）或訂單削減足以推翻 AI 基本面，因此先處理估值折讓，不直接下修每股盈餘（EPS）。
5. **台灣：** 即時影響權值股報價及期貨風險；數週傳導為外資資金條件；若高利率持續一至三季才可能壓縮全球投資及設備採購。

> 警訊是「美國債務供給需要較高折讓」，不是「美國公債賣不掉」。投標比仍高於 2 倍，三筆需求偏弱不代表交易或清算機制失靈。

## 總經與政策細節（MACRO / POLICY DETAIL）

| 家族／資料期 | 事實（FACT） | 預期／推論 | 制約或反證 |
| --- | --- | --- | --- |
| Growth｜Q3、11月、12月 | GDP 4.3% vs 2.2%；FHFA房價 −0.6% vs修正 +0.1%；Dallas服務營收3.0 vs4.5 | Q4 GDPNow 0.8%（12/23模型，非新公布）；FHFA預期+0.1% | Dallas製造產出20.2 vs4.4；實質消費+0.3% |
| Inflation｜11月 | PCE月+0.1%、年+3.8%；核心月+0.2% vs+0.3%，年+3.4% | core月度改善但年率高，不能判定政策轉折 | 服務售價指標15.3 vs16.2；薪資19.1 vs16.5 |
| Labor｜11月、12月 | NFP −6k vs修正+144k；Dallas服務就業8.4 vs0.5 | 全國降溫、區域反彈並存 | 最近確認失業救濟181k；12/31待新值 |
| Fed｜12/9 | 4.00–4.25%政策區間 | 1月升息約81.5–85%（不同時點） | Fed紀要台北12/31 03:00才公布 |
| Fiscal｜12/28–29 | 2、5、7Y共183bn標售；6W 90bn | 長端風險折讓；非赤字實際修正 |6W需求改善，年末低量 |
| Rates｜12/29美盤 | 10Y仍高於5%，2Y上升有限 | 折現率衝擊較資金衝擊明顯 | 10Y拍後回吐，2.87%實質利率為上日值 |
| Liquidity｜最近公布 | SOFR4.22%；reserve週均2950.373bn、TGA900.374bn | 年末資產負債表容量要監測 | HKMA先前35.309bn港元窗口已逆轉；無新證據 |
| Credit｜12/28與12/16 | HY3.52%；H8總信貸20255.4bn vs20260.4bn | SLOOS小企業及CRE偏緊 | C&I貸款週增7.7bn；貸款非普遍崩跌 |
| Global Trade｜11月 | 美國商品逆差162.7bn vs149.7bn | 貿易逆差壓GDP，但AI資本財進口也反映需求 | 尚無新正式出口管制施行效果 |
| China／Asia｜12月調查 | 中國11月工業利潤+4.9% vs20.1%；韓國CBSI100.7 vs103.5 | 中國／韓國非科技需求轉弱 | 韓國出口仍高成長預估；台股收強 |
| Commodities｜最新 | 氣油走低；EU庫存低於常態 | 現貨壓力緩和，供給尾端風險仍在 | 暖冬及LNG流入使提取放慢 |
| FX｜12/29 | 美元升、台幣日盤小升 | 不宜以單一美元變動判斷整體資金逃亡 | SOFR穩、HY收窄；JPY近持平 |

### 21 個 canonical signals 監測紀錄

本輪完整候選研究集合保留變化、比較、反證、傳導、下一步與失效條件。下表為壓縮索引，僅第一張訊號卡為正式觸發；其餘不重複觸發。

| 訊號 | 本輪事實／前值 | 預期／修正 | 變化率 | 延續／廣度 | 市場反應 |
| --- | --- | --- | --- | --- | --- |
| treasury_supply_stress | 4.985% / 2.30 / indirect50.5% / dealer15.5% / tail1.4–1.5bp；前：4.708% /2.43 /58.2% /8.6% / tail1bp | WI4.971%, actual+1.4bp；無 | +27.7bp、−0.13x、−7.7pp、+6.9pp | 2/5/7Y連續偏弱、兩交易日；183bn三筆，7Y dealer增 | 10Y5.061→5.0713→5.062；SOX −1.96 |
| rates_shock | 2Y4.862 10Y5.066 30Y5.464；前：4.856/5.036/5.438 | N/A；無 | +0.6/+3.0/+2.6bp | 10Y若收高第9日；未收盤；曲線20.4/39.8bp | SPX−.57 SOX−1.96 |
| fed_policy_tightening | 4–4.25%；Jan hike約81.5–85%不同源；前：Dec9 +25bp; prior 85% Dec23 | 下一次升息是市場定價；無 | 不具同口徑小時變化 | Dec9後偏鷹；曲線並未整體跳升 | 長端+3bp，美股回落 |
| gold_treasury_divergence | 3546.42 −1.30%；10Y5.066；前：3593.14；5.036 | N/A；無 | 金−1.30%、10Y+3bp | 連日金價弱；美元偏強、油價下滑 | 避險金未強 |
| semiconductor_relative_weakness | 9632.3−1.96%；Nasdaq−.73%；TSM ADR343.42−1.32%；前：9825.1；25090.63；348.03 | N/A；無 | SOX相對−1.23pp | 數日波動，亞股反彈；美股科技弱、亞洲偏強 | TSM ADR負回報，台股半導體+1.88% |
| ai_fundamental_cycle | WSTS1.8/2.6tn預估；SEMI48.84bn+45%；TSM52.3–54.3bn；MU68bn±1.5；前：WSTS此前1.655/2.1tn; SEMI+21%QoQ | 均為指引或預估非實際；WSTS秋季上調 | WSTS 2026+127%預估 | AI投資持續，政策不確定；AI/先進製程 vs 消費分化 | SOX走弱、亞洲反彈 |
| memory_cycle | Q1 DRAM+3–8%, NAND−3–8%；DDR4 63.625、DDR5 49.141；前：NAND 0至−5%；DDR4 64.125 earlier | 市場預估非實際；NAND上限下限各−3pp | DDR4 −1.36% session; DDR5−.05% | 消費品庫存壓力、HBM緊；NAND vs DRAM區隔 | 台股記憶體反彈、美半導體弱 |
| asia_export_cycle | 預估+87.9% vs Nov+100.3%；台灣+44.8%；前：11月+100.3%；前20日+83.5% | Reuters poll+87.9%；無 | 預估增幅−12.4pp | 若實現連19月；電子與非電子分化 | KOSPI+1.93% |
| china_cycle | Nov利潤+4.9% YTD14.8%，庫存+13%；前：Oct+20.1% YTD16% | 未知；無 | 單月增速−15.2pp | 製造盈利放緩；傳產弱、AI強 | 上海+.25%、HSI+.68% |
| japan_cycle | Nov IP+.2%, BOJ1.5%, USDJPY162.713；前：Oct−1.4%, JPY162.751 | IP+1.2%；無 | +1.6pp vs prior，miss−1pp | 波動，日央行偏緊；產業分化 | Nikkei+1.35% |
| taiwan_foreign_flow | 外資+224.44億、TX−101994、TWD33.025；前：−98632、33.031 | N/A；無 | 淨空+3362口；台幣升0.006 | 短線反彈；上市832漲167跌73平 | TAIEX+2.39%, ADR−1.32% |
| energy_inflation | JKM20.665 TTF64.100 Brent89.57 WTI78.96 storage54.7%；前：20.740 66.305 90.15 79.89 54.8% | 未知；存量有revision | −.36/−3.33/−.64/−1.16%；EU−17.4pp vs季節均值 | 庫存低但缺口微縮；價格近週降；下跌同向但未達中度門檻 | BREAKEVEN上日2.17不變 |
| fx_funding_stress | DXY106.77；JPY162.713；EUR1.0638 12:18ET；TWD33.025；前：106.40/162.751；ECB EUR1.0677；TWD33.031 | N/A；無 | +0.35%美元，日圓小升 | 高美元未伴funding stress；EUR弱、TWD收強 | 美股弱、亞洲漲 |
| us_growth_momentum | Q3 GDP4.3%，GDPNow Q4 0.8 Dec23；FHFA−.6；Dallas rev3.0；前：GDP Q2 2.2；FHFA+.1修； Dallas4.5；製造4.4→20.2 | FHFA+.1；Sept FHFA0→+.1 | FHFA−.7pp; GDPNow vsGDP不可當修正 | 區域服務略成長，住宅弱；製造強與房市弱 | SPX−.57 |
| us_inflation_momentum | PCE月+.1年3.8，core月+.2年3.4; service inputs36；前：core月+.3；inputs35.8，selling16.2→15.3 | headline月+.1 in line；無 | core−.1pp | 同月降溫但年率高；油氣下跌，工資上升 | BE2.17上日平 |
| labor_market_cooling | Nov payroll−6k、claims181k最新；Dallas8.4；前：Oct+144k修; Dallas0.5 | claims185–188k各預估；Oct修正 | payroll−150k，區域+7.9 | 全國波動，claims仍低；就業區域分化 | 升息預期未明顯下降 |
| usd_liquidity | SOFR4.22；reserve avg2950.373bn；TGA900.374bn；前：4.22、2995.713、849.676 | N/A；無 | reserve−45.34bn、TGA+50.698bn | 年末季節性；HK isolated reversal | VIX有限升、credit更緊 |
| credit_cycle | 3.52% Dec28；前：3.53% Dec24 | N/A；無 | −1bp | 非信用風險擴散；未見高收益債廣泛疲弱 | 股弱債利差未擴 |
| bank_credit_tightening | bank credit20255.4bn; C&I+7.7bn；Q4 SLOOS較緊；前：20260.4bn | N/A；無 | aggregate−5bn，C&I↑ | 慢性；小公司/CRE vs large stable | HY未擴 |
| global_trade_cycle | Nov US goods deficit162.7bn exports210.9 imports373.6；前：149.7bn 217.5 367.1 | 145.6/146.0 secondary forecast；零售庫存前期修正 | deficit+8.7%、exports−3.0% | AI資本財進口拉動；科技供應鏈、非科技弱 | SOX弱、Asia+ |
| taiwan_leading_cycle | 39; leading103.08−.18%; coincident+1.02%; orders130.98bn+79.4%；前：40；orders123.82bn | 高於MOEA預期；無 | +5.8%m/m，領先−.18% | 領先2個月降、同時14月升；ICT與電子集中 | 台股+2.39%、半導體相對−.51pp |

## 跨資產確認（CROSS-ASSET CONFIRMATION）

美股與美債為 12/29 美盤最新可得供應商快照，非收盤；亞洲為 12/29 日盤收盤。報價各自延遲不同，僅作方向及幅度檢查，不能解讀為逐筆因果。

| 資產 | 前值 | 最新觀察 | 方向／Delta | 意義 |
| --- | --- | --- | --- | --- |
| UST 2Y | 4.856% | 4.862% | ↑+0.6bp | 短端無續跳 |
| UST 10Y | 5.036% | 5.066% | ↑+3.0bp | 仍高於5%；日高5.118% |
| UST 30Y | 5.438% | 5.464% | ↑+2.6bp | 長端折現壓力 |
| 2s10s／10s30s | 18.0／40.2bp | 20.4／39.8bp | ↑2.4／↓0.4bp | 未出現全面急遽陡化 |
| 10Y實質殖利率（Real Yield） | 2.87%（12/24） | 2.87%（12/28官方） | → | 12/29值尚未公布 |
| 10Y breakeven | 2.17%（12/24） | 2.17%（12/28） | → | 無新通膨定價確認 |
| MOVE | 82.73 | 88.69（12/28） | ↑7.20% | 最新日資料滯後 |
| VIX | 15.43 | 15.83 | ↑2.59% | 仍非恐慌 |
| HY OAS | 3.53%（12/24） | 3.52%（12/28） | ↓1bp | 信用反證 |
| SOFR | 4.22% | 4.22%（12/28） | → | 融資反證 |
| S&P 500 | 7418.97 | 7376.73 | ↓0.57% | 風險資產走弱 |
| Nasdaq Composite | 25090.63 | 24908.51 | ↓0.73% | 科技走弱 |
| SOX | 9825.1 | 9632.3 | ↓1.96% | 相對Nasdaq−1.23pp |
| DXY | 106.40 | 106.77 | ↑0.35% | 折現／美元 |
| USDJPY | 162.751（同源前參考） | 162.713（12:18 ET） | ↓約0.02% | 日圓無急變 |
| EURUSD | ECB前日1.0677 | ECB1.0662；12:18 ET市場1.0638 | ↓；不同基準 | 歐元相對弱 |
| Gold spot | 3593.14 | 3546.42 | ↓1.30% | 美元/機會成本 |
| USDTWD | 33.031 | 33.025（日盤） | ↓0.006 | 台幣微升 |
| 台灣、日韓 | 台灣前日37870.34 | TAIEX38774.44；Nikkei60755.81；Kospi5238.44 | ↑2.39%、1.35%、1.93% | 區域反彈 |
| 中港 | 上海3553.67、港22383.55 | 上海3562.50、港22536.21 | ↑0.25%、0.68% | 非全球同步risk-off |

### ENERGY5：能源通膨鏈（每小時強制）

| Core input／單位 | 目前（日期） | 前值 | 1D | 5D | 7D | 20D |
| --- | --- | --- | --- | --- | --- | --- |
| lng_jkm USD/MMBtu | 20.665（12/28日評估） | 20.740（12/24） | −0.36% | −3.00% | −1.31% | 約−24.66%（19有效日，換月） |
| gas_ttf EUR/MWh | 64.100（12/29快照） | 66.305 | −3.33% | −6.31% | −8.55% | −25.32% |
| oil_brent USD/bbl | 89.57（Feb27，12:22 ET） | 90.15 | −0.64% | UNAVAILABLE | UNAVAILABLE | UNAVAILABLE |
| Brent Mar27 代理 | 87.15（同日供應商） | 87.99 | −0.95% | −3.82% | −7.19% | −3.64% |
| oil_wti USD/bbl | 78.96（Feb27快照） | 79.89 | −1.16% | −3.32% | −6.38% | −4.17% |
| eu_gas_storage %full | 54.7%（12/28 gas day） | 54.8%（12/27） | 約−0.1pp | 約持平（TWh） | 約−0.45pp | UNAVAILABLE |

| 資產 | 20觀察日最高／最低 | 近期收盤分位／z | 同季五年基準 | 鮮度／可用性 |
| --- | --- | --- | --- | --- |
| JKM | 27.445／20.255 | 10%／−1.29 | UNAVAILABLE | 每日評估；12/29新值UNAVAILABLE；12/16換月 |
| TTF | 87.900／63.115 | 10%／−1.39 | UNAVAILABLE | 供應商同日快照，非官方結算 |
| Brent Feb | UNAVAILABLE | UNAVAILABLE | UNAVAILABLE | Reuters 12:22 ET較早快照；ICE較早90.270 |
| Brent Mar | 96.55／82.61 | 25%／−0.73 | UNAVAILABLE | 次月代理，不冒充front |
| WTI | 88.09／75.57 | 25%／−0.84 | UNAVAILABLE | 同日快照，非結算 |
| EU storage | UNAVAILABLE | UNAVAILABLE | 72.1%；低17.4pp | GIE-derived兩來源；12/28 gas day |

五日與20日以可取得有效交易日列計算，剔除顯示的假日重複，以及單列週日薄量開盤。JKM最新日評估日期為12/28，19交易日差及換月跳變不可當同合約20日變化。分位與 z 為近期20筆觀察的描述性統計，非長期季節性。

- **A/B/C/D：** 本輪氣油當日與5日均未達材料門檻；雖同方向下跌，既未滿足中度幅度，亦無新突破或市場通膨確認。
- **E：** 庫存缺口遠超5pp材料門檻，但同季缺口由−17.6pp微縮至−17.4pp，為既存警戒而非本輪新增惡化；7日正常路徑差未取得。約620TWh；淨提取0.5TWh。
- **F：** 主要出口航路有供應風險消息；本輪未核實受影響的流量或容量占比，僅列催化，不能據此升級。
- **反證：** LNG送出七日均值4221 GWh/d vs去年4065；較溫和天氣減少提取。前月Brent高於次月（非同步），提示近端供應溢價仍在；運價、可量化復供和五年價格季節性資料不可得。SPR低而風險沒有消失。

> 氣、油價格的下跌不足以消除歐洲存量缺口，也不足以單獨宣告能源訊號惡化；目前能源通膨沒有同步強化長端出售的證據。

## 證據與反向證據（EVIDENCE VS COUNTER-EVIDENCE）

| 訊號 | 機制 | 跨資產確認 | 證據 | 反證 | 台灣傳導 |
| --- | --- | --- | --- | --- | --- |
| treasury_supply_stress | 實質折現與供給風險；期限溢酬分解未知 | 股債偏弱、DXY+0.35%、HY較窄 | Treasury 12/29/11/25/12/28 official PDFs; MW/FactSet; Helious WI | 6W cover2.84 vs2.76；SOFR4.22，HY3.52，拍後收益率反轉 | 即時估值；數週融資；1–3季CapEx折現 |
| rates_shock | 折現率壓力偏長端 | DXY+.35; real10Y Dec28 2.87 BE2.17 | Investing Treasury; MarketWatch | 10Y距日高5.118回落，term premium未查到 | 即時科技估值，日本債券放大 |
| fed_policy_tightening | 政策預期抬升借款成本 | 2Y僅+.6bp、BE上日持平 | Fed; Reuters/CME; WSJ/LSEG | core PCE月增放緩、短端反應小 | 即時估值與外資、數週融資 |
| gold_treasury_divergence | 折現機會成本及美元；不是避險崩潰 | DXY106.77，HY收窄 | Investing XAU/UST/DXY | 實質殖利率最新持平、無basis | 即時風險資產估值 |
| semiconductor_relative_weakness | 新監管聽證消息及既有出口/融資折現風險 | DXY推高、HY反而收窄 | Investing, Reuters, Politico, MarketWatch, TWSE | 台股廣度、外資流入及實際訂單強 | 即時估值、數週出口政策 |
| ai_fundamental_cycle | 高利率/監管可能延後資本支出 | 出口訂單+79.4%，MU margin87% | WSTS SEMI TSM Micron IR; Politico/TIME | 未見同步公司下修；聽證非新法 | 1–3季台灣先進製程/封裝/伺服器 |
| memory_cycle | 需求偏弱及供給擴增壓NAND | MU高毛利指引 | TrendForce/Dramexchange/MU | HBM訂單與產能支撐，NAND spot舊 | 數週價格，1–3季毛利 |
| asia_export_cycle | 價格和量支撐但增速可能減 | 台灣訂單高成長 | Reuters poll、台灣MOF | BOK CBSI100.7 vs103.5、電子新訂單92 vs100 | 1–3季外需 |
| china_cycle | 庫存與需求壓縮利潤 | 韓國中國接單減，台灣總訂單強 | NBS gov.cn; Reuters; BOK | 科技利潤仍增、亞洲反彈 | 數週至1–3季中國需求 |
| japan_cycle | 日債持續緊、carry放大潛力 | JPY近持平，美長端↑ | Reuters METI, BoJ | 日股回升，生產預估Dec+2.4 | 即時日圓、數週設備外需 |
| taiwan_foreign_flow | 避險部位與現貨分開 | TWSE廣度，TWD較強 | TWSE TAIFEX CBC | 夜盤21時38907 vs39079−172，後續未查得 | 即時台股資金、匯率 |
| energy_inflation | 暖冬/進口LNG降低短期壓力；供給尾端風險 | A/B/D無 C未達，E既存；F未量化 | Reuters ICE Investing GIE mirrors | LNG sendout4221 vs4065；SPR低；運費與供給損失比例未取得；曲線Feb>Mar非同時 | 數週台灣LNG/電力、匯率及製造毛利，1–3季輸入通膨 |
| fx_funding_stress | 強美元對資金成本，非單純流動性抽乾 | HY3.52 SOFR4.22 | Investing/Wedbush/CBC/FRED | HKMA前日35.309bn全數逆轉，basis未取得 | 即時TWD與外資，日本放大 |
| us_growth_momentum | 利率與住宅、貿易進口減GDP、投資支持 | HY緊、區域就業反彈 | BEA AtlantaFed FHFA DallasFed Census | GDPNow是模型、非正式GDP；實質PCE+.3 | 數週外需，1–3季營收 |
| us_inflation_momentum | 核心降溫有利，仍難轉鴿 | Fed定價升息 | BEA Dallas FRED | 工資19.1 vs16.5 | 數週利率與輸入通膨 |
| labor_market_cooling | 需求下滑風險但低claims反證 | 信用不擴，消費仍成長 | BLS DOL Dallas | 區域工時+3，工資上升 | 數週外需估值 |
| usd_liquidity | 財政移轉影響現金但無實際短錢危機 | HK全數逆轉、6W標售cover回升 | Fed H4.1 NYFed FRED HKMA | Wed reserve回升且SOFR平 | 即時美元融資 |
| credit_cycle | 折現率而非償付風險 | SOFR平 VIX15.83 | FRED ICE HY | 利差滯後；需12/29收盤 | 數週公司融資 |
| bank_credit_tightening | 借貸條件壓抑投資 | SOFR平，銀行貸款未崩 | Fed H8/SLOOS | C&I增加; 高收益利差平 | 1–3季外需及金融條件 |
| global_trade_cycle | 貿易轉移，資本財進口與出口限制 | 台灣訂單大增 | Census, Reuters, MOEA | Jan1法規生效範圍未獨立確認 | 數週至1–3季台灣供應鏈 |
| taiwan_leading_cycle | 基本面仍強，周期增速可能轉弱 | 外資買、TWSE廣度 | NDC MOEA MOF TWSE | 外資期空和記憶體分化 | 1–3季外需、營收 |

## 台灣傳導（TAIWAN TRANSMISSION）

| 通道及時間尺度 | 傳導 | 本輪確認／反證 |
| --- | --- | --- |
| 估值（即時） | UST長端、美元與權益風險溢價影響高本益比 | SOX相對弱；台灣日盤回升 |
| 外需（數週–1–3季） | 高利率壓資金成本可能延後AI專案或傳產採購 | 11月出口927.3億美元、訂單1309.8億美元，仍高 |
| 金融條件（即時至數週） | 債券供給與美元資金成本影響外資配置 | HY收窄、SOFR不變，不支持危機 |
| 匯率（即時） | 美元計價能源及零件成本、台幣換算 | 12/29 USD/TWD33.025；台幣小升 |
| 日本放大器（即時–數週） | 日央行1.5%與日圓carry，不同於美債供給 | 日圓近乎持平、Nikkei回升 |
| 中國放大器（1–3季） | 出口管制、工業利潤及庫存侵蝕終端需求 | 新法實施效果未知；韓國新訂單疲弱 |
| 能源（數週–1–3季） | LNG與電力成本、輸入性通膨、石化／航運與高耗能製造、科技毛利率 | 原油及TTF下行、庫存仍低；費率及企業對沖未核實 |

| 台灣市場檢核 | 最新完整觀察 | 解讀 |
| --- | --- | --- |
| TAIEX | 38,774.44、+904.10（+2.39%） | 顯著反彈但非美盤同時 |
| 交易廣度 | 上漲832／下跌167／持平73；40漲停、0跌停 | 日盤反向證據 |
| TWSE外資 | 淨買新台幣224.44億元 | 現貨買進未代表期貨解除避險 |
| TAIFEX外資 | TX淨空101,994口，前98,632 | 空單增加3,362 |
| 半導體相對 | 上市半導體+1.88%，相對加權−0.51pp；SOX−1.96% | 時段不同仍需留意 |
| TSMC ADR vs spot | ADR343.42美元−1.32%；現貨2140元+0.94%；折算溢價約6% | 1 ADR=5股，使用非同步匯率及收盤，不可套利解讀 |
| 夜盤 | 12/29 21:00 38,907，較日盤結算39,079低172；更晚即時UNAVAILABLE | 僅歷史可核驗快照，非03:00報價 |
| TPEx | +4.11% | 區域廣度修復 |
| 領先指標 | 39 vs40；領先指數−0.18%，同時指數+1.02% | 市場與基本面分化 |
| 台灣出口／外銷訂單（Order） | 11月92.73bn、+44.8%；130.98bn、+79.4% | 數月通道反證 |
| 韓國 | 11月出口+100.3%；12月Reuters預估+87.9%，非實際 | 明年1月1日確認實際 |

## 產業／股票敏感度（INDUSTRY / EQUITY SENSITIVITY）

| 產業 | 折現率敏感度 | 基本面證據 | 下一確認 |
| --- | --- | --- | --- |
| 先進製程／封裝 | 高，資本密集與長久期 | TSMC Q4營收52.3–54.3bn、毛利65–67%、CapEx既有60–64bn | 1/14財報、資本支出 |
| AI伺服器／電源／載板 | 高；外資與訂單兩軸 | WSTS 2026/27預估1.8/2.6tn；SEMI Q3設備48.84bn、+45% | 雲端客戶實際採購、供電能力 |
| 記憶體 | 中高；價格及庫存（Inventory）主導 | Micron FQ2營收68bn±1.5、毛利約87%指引；NAND合約預估−3–8%、DRAM+3–8% | 12/31合約價／實際交付 |
| 傳產與金融 | 景氣、再融資、淨利息與違約風險不同 | 中國利潤與韓國內需放緩；信用利差仍窄 | 產業訂單及銀行信貸 |
| 石化／航運／耗電製造 | 油氣及電力成本敏感 | 期油回落、EU庫存缺口仍高 | 實際現貨／長約、運費及匯率 |

供應鏈（Supply Chain）個別股的定價能力、庫存、應收款、避險合約、客戶訂單和前瞻指引（Guidance）未同時更新。這份研究列風險敏感度，不把產業因果機制機械轉成買賣個股建議。

## 市場週期 vs 基本面週期

市場週期（Market Cycle）目前呈現高折現率、美元偏強及美國科技相對走弱。此次新增 7Y 標售失色是財政供給的直接事實；新國會擬於2月9日邀AI業者作證是監管催化，但沒有已公布的實施規則或同步客戶CapEx調降。

基本面週期（Fundamental Cycle）則仍有台灣高外銷訂單、設備出貨與大型記憶體業者前瞻指引支持。NAND需求及消費端分化已是既存風險，不能由新一小時的SOX價格變化認定整個AI需求反轉。

## 分類與風險燈號變化（CLASSIFICATION & RISK LIGHT DELTA）

| 維度 | 判斷 | 理由 |
| --- | --- | --- |
| 來源 | TRIGGERED：treasury_supply_stress | 本輪官方七年標售完成，第三筆天期的需求惡化新證據 |
| Shock | Discount-rate / Treasury supply | 尾差及投標結構，非單純通膨或短端資金跳升 |
| 分類 | TACTICAL | 跨期限廣度，兩日延續；正常交易量的持續性未驗證 |
| 風險燈 | YELLOW → YELLOW | 股、債及美元方向支持估值風險；信用與流動性反證仍有效 |
| Regime shift | 未確認 | 未達跨家族持續共振與核心反證失效 |
| 下一門檻 | 需2個以上獨立市場變數持續惡化 | 殖利率、利差或資金市場，並有企業基本面/外資證據 |

## 情境矩陣（SCENARIO MATRIX）

| 情境 | 下一確認 | 金融市場含意 | 台灣通道 |
| --- | --- | --- | --- |
| 年末技術性（基準） | 1月標售反彈、SOFR正常、信用利差未擴 | 殖利率高位震盪，科技折現壓力可消化 | 反彈但選擇性資金流 |
| 持續性供給壓力 | 1月投標比偏低、高尾差；實質利率持續升 | 長久期估值下修，資本支出預期受壓 | 台股科技估值及融資 |
| 信用／流動性共振（尾端） | HY利差擴張、repo/basis確證，利率與股票同向惡化 | 才評估風險燈升級，而非預設 | 融資、外資、TWD多重渠道 |
| 反向修復 | 標售超額需求、利率回落、半導體相對轉強 | 折現率壓力緩和 | 外資現貨與期貨同步改善 |

## 下一確認條件（NEXT CONFIRMATION）

- 12/30 05:00 美股／美債收盤：10Y 是否九日連升、SOX相對與VIX；12/29 Real Yield、BE、信用利差公布後再比較。
- 12/31 03:00 台北：Fed 12月會議紀要。確認利率定價與政策表述，不將會議紀要提前當新決議。
- 1/11 3Y、1/12 10Y及1/28 7Y標售：投標倍數、WI尾差、得標結構、交易商供給，對照相同券種歷史。
- 韓國12月實際出口1/1、台灣後續出口與外銷訂單、TSMC 1/14財報；辨識外需與估值之間的背離。
- ENERGY5：下一輪需更新JKM與GIE正常路徑，關注可量化供給損失及通膨預期；目前不另觸發。

| 訊號 | 本輪變化 | 嚴重度／信心 | 方向 | 下一確認 | 失效條件 |
| --- | --- | --- | --- | --- | --- |
| treasury_supply_stress | 7Y標售第三次尾差，需求結構更弱 | 4/5；高事實／中高機制 | ↘ MATERIAL | 1月11 3Y、12 10Y；12/31 Fed minutes、收盤 | 1月正常流動量中標售回穩、利率回落 |
| rates_shock | 長端仍高，但標售後未延續跳升 | 3/5；中高 | ↘ existing | 收盤實質殖利率、期限溢酬 | 殖利率回落且半導體止跌 |
| fed_policy_tightening | 無新決議 | 3/5；高事實/中定價 | ↘ existing | Dec31 03:00台北 minutes | 政策預期持續轉鴿 |
| gold_treasury_divergence | 金與美債同跌 | 2/5；中 | → | 收盤金價/Real Yield | 金債回復、美元降溫 |
| semiconductor_relative_weakness | 美國SOX下跌擴大 | 3/5；中高 | ↘ monitor, related | SOX收盤、台股開盤同族群 | SOX相對修復、訂單指引未調降 |
| ai_fundamental_cycle | 國會擬2/9請AI CEO作證，尚無新法/CapEx下修 | 3/5；中 | → no new fundamentals | TSM Jan14, Feb9 hearing, customer CapEx | 主要客戶同步實際削減或新政策出台 |
| memory_cycle | 無新現貨報價；先前合約展望分化 | 3/5；中高 | ↘ existing | Dec31合約價與庫存 | 需求和採購修復 |
| asia_export_cycle | 韓國12月尚無全月實際 | 2/5；中 | → | Jan1實際；拆量價 | 非晶片出口擴散 |
| china_cycle | 無新NBS數據 | 3/5；中高 | ↘ existing | PMI、利潤庫存 | 非科技利潤與庫存改善 |
| japan_cycle | IP低於預期，政策未新變 | 2/5；中 | → | BoJ/JPY及IP實際 | 產出和匯率穩定 |
| taiwan_foreign_flow | 現貨買、期貨空單加 | 3/5；高事實 | → mixed | 下個交易日流量/夜盤 | 現貨連買+空單減少 |
| energy_inflation | 油氣回落, 庫存缺口持續 | 3/5；中 | → existing | JKM新assessment、GIE正常路徑 | 缺口收斂且供應價格確認 |
| fx_funding_stress | 美元指數走高、JPY近持平 | 2/5；中 | → | basis/SOFR, market close | DXY退且資金平穩 |
| us_growth_momentum | 無新全國發布；上次GDPNow弱但非本輪新數 | 3/5；中高 | → mixed | ISM、claims、消費 | 名目與實質成長一致改善 |
| us_inflation_momentum | 無新PCE；區域價格黏 | 3/5；高 | ↗ marginal core | 下次CPI/PCE | 核心再加速或持續放緩 |
| labor_market_cooling | 區域雇用回升、全國就業弱 | 2/5；中 | → | 12/31 claims、下一次NFP | 就業穩定且需求續強 |
| usd_liquidity | 未新擴張repo | 2/5；中 | → | 年末repo、TGA/H.4.1 | 資金市場穩、準備金正常 |
| credit_cycle | 最新HY OAS收窄 | 2/5；高滯後 | ↗ marginal | 最新OAS/IG, CMDI | 信用利差持續擴大才改判 |
| bank_credit_tightening | 既有小企業/CRE限制 | 2/5；中高 | → | H8 SLOOS後續 | 銀行借貸擴大、標準放鬆 |
| global_trade_cycle | 無新正式出口限制生效數據 | 3/5；中 | → | 正式政策及出貨 | 新訂單補上受限需求 |
| taiwan_leading_cycle | 無新NDC公布，領先慢但訂單強 | 3/5；中高 | → mixed | 新出口/訂單和領先指標 | 領先回升、訂單廣度改善 |

## SOURCE AUDIT

| 類別 | 來源（原始或較高可信） | 日期／性質 |
| --- | --- | --- |
| 7Y標售 | [US Treasury 原始結果 PDF](https://www.treasurydirect.gov/instit/annceresult/press/preanre/2026/R_20261229_2.pdf) | 12/29；原始 |
| 7Y前期 | [11/25 Treasury PDF](https://www.treasurydirect.gov/instit/annceresult/press/preanre/2026/R_20261125_3.pdf) | 11/25；原始 |
| 2Y標售 | [12/28 Treasury PDF](https://www.treasurydirect.gov/instit/annceresult/press/preanre/2026/R_20261228_1.pdf)；[T-Bill Desk 2Y](https://tbilldesk.com/auctions/2026-12-28-2-year-note-91282csc6/) | 原始及歷史比較 |
| 5Y標售 | [T-Bill Desk 5Y／Treasury原始連結](https://tbilldesk.com/auctions/2026-12-28-5-year-note-91282csd4/) | 12/28；資料轉載 |
| 尾差與得標結構 | [Helious 7Y](https://helious.io/auctions/7-year-note)、[MarketWatch／FactSet](https://www.marketwatch.com/livecoverage/stock-market-today-dow-sp500-nasdaq-mixed-cautious-tech-rally-bond-yiields-jump/card/treasury-yields-rise-after-the-latest-auction-then-quickly-give-up-those-gains-Xk6GCb9ZfAZADFKeVaql) | 13:03及13:50 ET；市場反應 |
| 6W票券 | [Calendar/auction data](https://tbilldesk.com/calendar/)、[Myfxbook calendar](https://www.myfxbook.com/forex-economic-calendar/XVG%2CUSD) | 12/29；投標結果及折價率 |
| UST real/nominal | [US Treasury Rates](https://home.treasury.gov/resource-center/data-chart-center/interest-rates/TextView?type=daily_treasury_real_yield_curve)、[FRED DFII10](https://fred.stlouisfed.org/series/DFII10)、[T10YIE](https://fred.stlouisfed.org/series/T10YIE) | 12/28日值及滯後 |
| UST市場價 | [2Y](https://www.investing.com/rates-bonds/u.s.-2-year-bond-yield-historical-data)、[10Y](https://www.investing.com/rates-bonds/u.s.-10-year-bond-yield-historical-data)、[30Y](https://www.investing.com/rates-bonds/u.s.-30-year-bond-yield-historical-data) | 12/29美股盤中，非收盤 |
| 美股 | [S&P](https://www.investing.com/indices/us-spx-500-historical-data)、[Nasdaq](https://www.investing.com/indices/nasdaq-composite-historical-data)、[SOX](https://www.investing.com/indices/phlx-semiconductor-historical-data)、[TSM ADR](https://www.investing.com/equities/taiwan-semicond.manufacturing-co-historical-data) | 12/29盤中 |
| VIX/MOVE | [VIX](https://www.investing.com/indices/volatility-s-p-500-historical-data)、[MOVE](https://www.investing.com/indices/ice-bofaml-move-historical-data) | VIX盤中、MOVE 12/28 |
| FX及金 | [DXY](https://www.investing.com/indices/usdollar-historical-data)、[Gold](https://www.investing.com/currencies/xau-usd-historical-data)、[Wedbush](https://investor.wedbush.com/wedbush/quote?Symbol=FOREX%3AUSD-JPY)、[ECB EUR外匯參考](https://www.ecb.europa.eu/stats/policy_and_exchange_rates/euro_reference_exchange_rates/html/eurofxref-graph-usd.en.html) | 非同步快照、ECB參考 |
| Credit & plumbing | [HY OAS](https://fred.stlouisfed.org/series/BAMLH0A0HYM2)、[SOFR](https://fred.stlouisfed.org/series/SOFR)、[Fed H.4.1](https://www.federalreserve.gov/releases/h41/Current/)、[H.8](https://www.federalreserve.gov/releases/h8/current/)、[SLOOS](https://www.federalreserve.gov/data/sloos/sloos-202610.htm)、[HKMA](https://www.hkma.gov.hk/eng/data-publications-and-research/data-and-statistics/daily-monetary-statistics/) | 日／週／季，各有滯後 |
| Growth | [BEA GDP](https://www.bea.gov/sites/default/files/2026-12/gdp3q26-3rd.pdf)、[GDPNow](https://www.atlantafed.org/research-and-data/data/gdpnow)、[FHFA](https://www.fhfa.gov/news/news-release/fhfa-house-price-index-down-0.6-percent-in-october-up-1.5-percent-from-last-year) | 季、模型12/23、10月房價12/29發布 |
| Inflation/labor/Fed | [BEA PCE](https://www.bea.gov/news/2026/personal-income-and-outlays-november-2026)、[BLS](https://www.bls.gov/news.release/empsit.nr0.htm)、[Fed statement](https://www.federalreserve.gov/newsevents/pressreleases/monetary20261209a.htm)、[Dallas Services](https://www.dallasfed.org/research/surveys/tssos/2026/2612)、[Dallas manufacturing](https://www.dallasfed.org/research/surveys/tmos/2026/2612) | 官方發布，12月調查 |
| Trade | [Census Advance Indicators](https://www.census.gov/econ/indicators/current/index.html)、[Republic of Korea Reuters poll](https://www.reuters.com/world/asia-pacific/south-korea-december-exports-seen-rising-879-chip-boom-endures-2026-12-29/) | 貿易實際 vs 預估分離 |
| Taiwan official | [TWSE市場](https://www.twse.com.tw/exchangeReport/MI_INDEX?date=&response=html)、[外資](https://www.twse.com.tw/fund/BFI82U?response=html)、[TAIFEX OI](https://www.taifex.com.tw/enl/eng3/futContractsDate)、[CBC](https://www.cbc.gov.tw/tw/lp-645-1.html) | 12/29日盤 |
| Taiwan cycle | [MOEA order](https://www.moea.gov.tw/mns/populace/news/News.aspx?kind=1&menu_id=40&news_id=124900)、[MOF exports](https://www.mof.gov.tw/ENG/singlehtml/f48d641f159a4866b1d31c0916fbcc71?cntId=a7708930eed94c7780180bc7d1a7ad46)、[NDC](https://www.ndc.gov.tw/en/nc_199_40804)、[夜盤早段 UDN](https://money.udn.com/money/story/11112/9969464?from=edn_hotestlist_storybottom) | 月資料及21:00早段 |
| Asia | [BOK survey](https://www.bok.or.kr/portal/bbs/B0000501/view.do?menuNo=200690&nttId=11068254)、[NBS](https://english.www.gov.cn/archive/statistics/202612/27/content_WS6b30c261c6d00ca5f9a0f1c2.html)、[Japan IP](https://www.reuters.com/markets/asia/japan-november-factory-output-edges-up-02-month-on-month-2026-12-28/)、[Asia market wrap](https://edgeconsultancykw.com/asia-market-wrap-29-december-2026/) | 月數據及收盤 |
| 半導體 | [WSTS](https://www.wsts.org/76/Global-Semiconductor-Market-More-Than-Doubles-to-18T-in-2026-Projected-to-Reach-26T-in-2027)、[SEMI](https://www.semi.org/en/semi-press-release/global-semiconductor-equipment-billings-increased-45-percent-year-over-year-in-q3-2026-semi-reports)、[TSMC IR](https://investor.tsmc.com/english/quarterly-results/2026/q3)、[Micron IR](https://investors.micron.com/news/press-release/2026/Micron-Technology-Inc--Reports-Record-Results-for-the-First-Quarter-of-Fiscal-2027/) | 官方／產業及指引 |
| 記憶體 | [TrendForce 1Q27](https://www.trendforce.com/presscenter/news/20261229-13376.html)、[現貨](https://www.trendforce.com/price/dram/lpddr_spot)、[前次NAND展望](https://www.trendforce.com/presscenter/news/20261119-13314.html) | 預估與12/29 18:10日評估 |
| AI監管 | [Politico](https://www.politico.com/news/2026/12/29/house-democrats-ai-ceos-hearing-01229229)、[TIME](https://time.com/article/2026/12/29/democrats-set-blockbuster-hearing-with-musk-altman-amodei-zuckerberg-testifying/) | 政策聽證預告，非已頒法 |
| 能源價格 | [JKM](https://www.investing.com/commodities/lng-japan-korea-marker-platts-futures-historical-data)、[TTF](https://ng.investing.com/commodities/ice-dutch-ttf-gas-c1-futures-historical-data)、[Brent Mar](https://www.investing.com/commodities/brent-oil-historical-data)、[WTI](https://www.investing.com/commodities/crude-oil-historical-data)、[ICE Brent](https://www.ice.com/products/219/Brent-Crude-Futures/data?marketId=6018423)、[Reuters 12:22 ET](https://www.reuters.com/business/energy/oil-edges-up-hormuz-attacks-stoke-supply-concern-2026-12-29/) | 日評估、盤中快照、合約區隔 |
| EU_storage | [GIE](https://agsi.gie.eu/)、[GasAlpha](https://gasalpha.com/eu-storage)、[Voltstack](https://voltstack.energy/gas-storage-map) | GIE派生資料；原始API未直讀、12/28 gas day |

**限制：** FRED日值、MOVE、實質利率及OAS尚未有完整12/29收盤；盤中方向不是市場收盤。期限溢酬即時分解、cross-currency basis、台灣最新夜盤、氣體運價與供給損失占比、季節性儲氣正常七日路徑未取得。不得以舊值冒充當期，或推定缺證即無風險。

## 結論（BOTTOM LINE）

> 三次弱標售將美債供給壓力從個別天期事件推向較有廣度的折現率警戒，但拍後殖利率回吐、信用利差窄、短錢價格平穩、台灣外需尚強。維持 YELLOW，TACTICAL；待正常交易量下的新標售與跨資產持續性確認，再評估是否升級。
<<<REPORT_END>>>
