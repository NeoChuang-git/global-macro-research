<<<REPORT_BEGIN>>>
---
research_status: COMPLETE
report_type: MACRO_TAIWAN_EARLY_WARNING
run_id: MTW-20261205-0000-ai-intraday-breadth
generated_at_taipei: 2026-12-05T00:04:57+08:00
coverage_start_taipei: 2026-12-04T23:00:00+08:00
coverage_end_taipei: 2026-12-05T00:00:00+08:00
report_name: Global Macro Early Warning
title: Global Macro Early Warning｜美股開盤後晶片賣壓再擴大，未見全面信用緊縮
format_version: 2
trigger_status: TRIGGERED
risk_light: YELLOW
classification: TACTICAL
slug: ai-intraday-breadth
---
# Global Macro Early Warning｜美股開盤後晶片賣壓再擴大，未見全面信用緊縮

## 核心警報摘要（EXECUTIVE TAKE）

> 本輪新增的是美股開盤後的第二段下跌：晶片與算力租用股在美債殖利率（Yield）下行時跌得更深。這強化了科技股風險重估的警報，尚不構成廣泛的信用或美元融資衝擊，維持黃燈。

- **市場變化：** Nasdaq 相對標普的跌幅差擴大，且 GPU、客製晶片與算力租用同步承壓，比單一權重股下跌更值得留意。
- **反向證據：** 道瓊近乎持平，標普多數成分股仍上漲。利率回落與非科技股韌性不支持全球全面避險的判斷。
- **基本面未轉向：** NVIDIA 申報可能延後是媒體消息，並非已驗證的遲報；同樣沒有公司公告證實雲端資本支出（CapEx）或台灣新單遭下修。
- **台灣關聯：** 台股收盤早於美股盤中下探。下一次開盤要看賣壓是否擴至非電子，並由外資現貨與匯率共同確認，而非預設重演美股跌幅。

## 訊號變化總覽（SIGNAL DELTA）

| 訊號 | 前值→目前 | 方向／Delta | 嚴重度 | 信心 | 跨資產確認 | 台灣關聯 |
|---|---|---|---|---|---|---|
| 半導體相對弱勢（semiconductor_relative_weakness） | Nasdaq 開盤 −1.59% → 10:10 ET −2.4%；標普 −0.73% → −1.2% | ↘ 惡化；相對落後約 0.86 → 1.20 個百分點 | 3/5 | 價格中高，歸因中低 | 晶片與算力同跌；美債與大盤廣度反證 | 高估值科技先反應，訂單待核驗 |

### Signal #1｜晶片與算力租用股跌幅在開盤後再擴大
**Severity 3/5｜Confidence 中高｜TACTICAL｜Risk Light：YELLOW → YELLOW**

- **事實：** Reuters 記錄開盤，AP 記錄台北 23:10。較早一段賣壓已在開盤前後出現；新增的是開盤後相對跌幅擴大，不是重報原新聞。
- **廣度：** AP 早盤報 NVDA −8.2%、AMD −9.1%、AVGO −8.2%、CRWV −12.2%。較本日更早的交易快照普遍加深；個股不是同秒成交。
- **意外／修正：** 個股報酬無可比共識或修正。Reuters 引述的 10-Q 延後預期與另一條 AI 營收報導須分開；兩者都不是正式財報修正。
- **持續性：** 兩段紀錄支持同日延續，不足以證明收盤趨勢或多日轉折。Guardian 的盤中觀察獨立支持 NVDA 深跌，並非精確同刻核對。
- **失效條件：** 若科技相對跌幅在收盤前收復，且後續文件、指引與同業訂單未轉弱，撤銷本輪戰術警報，不把較早跌勢外推。

#### 機制
同類股在利率回落時仍同步下跌，較符合股權風險溢酬（Equity Risk Premium）上升。大型 AI 投資若要靠未來收入與使用率回收，對回收期的疑慮會先壓縮估值（Valuation）；目前不能確定是長期回報重估還是擁擠部位（Positioning）減碼。

#### 市場定價
下修的是市場願意為尚未驗證的成長支付的價格。日內價格可確認，市場是否下修盈利或現金流預估則未核驗。NVIDIA 的申報時程報導可讓個股跌幅加深，但不能獨力解釋 AMD、Broadcom 與 CoreWeave 同跌。

#### 反向證據
標普多數成分股上漲，住宅建商等利率敏感類股有反向表現。廣泛信用利差（Credit Spread）缺同窗數值；可驗證的較早公債、美元與擔保融資方向，不支持把本輪稱為系統性緊縮。

#### 台灣傳導
即時先看先進製程、封裝與伺服器組裝的相對估值；數週後再看客戶訂單（Order）、交期與庫存（Inventory）是否改變。維持「股價先於基本面調整」的工作假設，直到公司文件或交付量提供反證。

#### 下一確認條件
對齊同一時點的 SOX／標普、台積電 ADR／現貨、VIX 與信用利差。若只見科技相對弱勢，且信用和全市場廣度未惡化，維持戰術層級。

---

## 為何重要（WHY IT MATTERS）

1. **資料與政策：** 非農意外轉負先降低加息尾部預期；本窗新增的是科技股在該背景下仍加速下探。
2. **利率、匯率與信用：** 美債價格上升、美元早盤回落，與「無風險利率全面抬升」的解釋不合。是否出現信用緊縮仍待利差報價。
3. **產業與資金流（Flow）：** 晶片設計、客製晶片與算力租用一起下跌，反映的風險範圍超出單一公司。
4. **盈餘與估值：** 成長折價可領先數季，但股價不足以證明訂單取消或毛利率（Gross Margin）下調。
5. **台灣：** 本地期現貨訊號已分歧。下次開盤若只有高估值電子落後，與外資、台幣及非電子普跌的含意不同。

## 總經與政策細節（MACRO / POLICY DETAIL）

| 訊號族群 | 已核驗觀察 | 對本窗判斷 |
|---|---|---|
| 成長、勞動 | Q3 GDP 年化 4.3%，二估較初值上修 0.9 個百分點；10 月實質 PCE 微降；11 月非農 −6 千、前兩月合計下修 78 千，失業率 4.0% | 成長動能分化，未確認全面需求收縮 |
| 通膨 | 10 月核心 PCE 月增 0.3%、年增 3.3%；密大初值一年通膨預期 3.7% → 3.5%、長期 3.3% → 3.2%；信心 51.5 → 55.7 | 調查預期改善，不等於硬數據已降溫 |
| Fed、殖利率 | 政策區間 3.75–4.00%；媒體報導大幅升息尾部預期減少，未取得可對時的精確 Fed 期貨機率 | 市場定價（Market Pricing）非正式決議；不確認政策轉向 |
| 流動性（Liquidity） | 12/3 SOFR 3.99% → 3.93%；準備金週均約 2.905 兆美元，週減約 582 億；TGA 週均增約 607 億 | 財政吸收值得監看，已公布隔夜價格未同步變緊 |
| 信用、銀行 | 已核驗的 12/2 HY OAS 為 3.48%，前值 3.51%；10 月 SLOOS 僅季度背景 | 滯後資料不能排除本窗壓力，也不能確認壓力 |
| 財政供給 | 下次 30Y 拍賣列 12/10、220 億美元；本窗無新拍賣尾差 | 監看承接與期限溢酬（Term Premium），不先推論失靈 |
| 全球貿易 | NY Fed 日曆列 10:00 ET 發布供應鏈壓力指數；原始頁未曝可核驗數值 | 本期值標 UNAVAILABLE；不把發表日期當數值證據 |
| 中國、日本與亞洲 | 中國官方製造業 PMI 49.3 → 49.4，仍低於 50；日本股跌，日圓則於美數據後走強 | 可放大亞洲科技部位波動，不證實跨幣種融資收縮 |

## 跨資產確認（CROSS-ASSET CONFIRMATION）

| 資產 | 觀察與前值 | 解讀與限制 |
|---|---|---|
| UST 2Y／10Y | 09:14 ET 報 4.802%／5.025%，各約 −5.4／−4.8bp；AP 稍後報 10Y 約 5.00%，就業前約 5.07% | 前中段收益率走低；二年、十年同一快照差約 +22bp |
| UST 30Y／實質殖利率（Real Yield） | 30Y 盤前約 5.40%，本窗同刻未核驗；具可核驗發布時點的 12/2 10Y 實質殖利率 2.91% | 長端／實質曲線不使用未標時動態報價，期限溢酬未辨識 |
| 美元、日圓、歐元 | 09:09 ET 美元指數約 −0.2%，美元兌日圓約 −0.3%，美元兌歐元走弱約 0.2%；台灣早收美元兌台幣 32.981（32.946） | 台幣與紐約美元樣本非同步，不確認美元荒 |
| 金 | 早段約 3,680 美元／盎司、報跌約 2.5%，並非美債觀測同刻 | 不把金跌／債漲直接定調為避險背離 |
| VIX、MOVE、信用 | 開盤附近 VIX 約 19.74 vs 18.46；MOVE 與當窗信用指數 UNAVAILABLE | 股指避險有升溫，不是債市及信用共同確認 |
| SOX、S&P、Nasdaq | 12/3 SOX 約 10,002，12/4 10:10 同刻 SOX 未核驗；採上表權重股與 S&P／Nasdaq 比較 | 代理支持族群弱勢，但不冒充同窗 SOX |
| 亞洲 | 各自本地收盤：KOSPI −5.01%、Nikkei −2.70%、恆生 −1.17%、上證 −1.24%、TAIEX −2.57% | 科技曝險較重市場較弱，時區不同，非同步確認 |

#### 能源與輸入性通膨

| 指標 | 最新可核驗觀察／前值 | 1D／週變動 | 時點及可用性 |
|---|---|---|---|
| JKM（lng_jkm） | 當期 UNAVAILABLE；12/3 代理 26.98 USD/MMBtu | 12/3 報跌 1.69%；12/4 變動不可得 | 代理僅有評估日，未取得官方當日評估時刻 |
| TTF（gas_ttf） | 78.52 vs 隱含前值 81.45 EUR/MWh | 約 −3.6%；週未核驗 | 12/4 05:35 ET 指示性快照，非 ICE 結算 |
| Brent（oil_brent） | 90.66 vs 92.94 USD/bbl | −2.45%；Reuters 10:15 UTC 較早快照本週約 −5% | 12/4 09:33 ET 指示性；本週與精確 5D／7D 不等同 |
| WTI（oil_wti） | 82.33 vs 84.36 USD/bbl | −2.41%；Reuters 10:15 UTC 本週約 −1% | 12/4 09:33 ET 指示性；本週與精確 5D／7D 不等同 |
| 歐盟庫存（eu_gas_storage） | 63.3% vs 63.9% | −0.62 個百分點；7D 相對常態路徑未核驗 | 12/2 氣日；較同日五年常態低約 19–20 個百分點，基準口徑不同 |

未取得五項的連續同口徑 20D 高低、完整 5D／20D 變動或可比歷史分位。油氣雖多數同向下跌，但以同基準快照未滿足當日中度幅度；歐庫遠低季節均值達候選條件，屬既有脆弱性，並非本窗新增警報。Reuters／WSJ 指向庫存與供給預期；能源鏈缺本窗確證的新增中斷、容量占比或跨資產通膨確認。

美國庫存累升與部分亞洲需求偏弱均可能壓低報價。12/3 澳洲至日本航線代理運價持平，歐洲庫存低與近月逆價差仍限制緩和信心。未核驗下一筆相同合約及同步損益兩平通膨率，不能把油氣回落定為確認改善，也沒有把核心通膨的軟硬證據混入能源方向。

## 證據與反向證據（EVIDENCE VS COUNTER-EVIDENCE）

| 類型 | 核驗結果 | 不可外推 |
|---|---|---|
| FACT | Reuters 開盤、AP 10:10 ET 與 Guardian 早盤交叉顯示科技股跌幅深，晶片與算力租用同跌 | 個股不同時點，不代表精確組合報酬 |
| FACT | BLS 就業、密大調查與盤中公債反映成長／政策兩面；官方企業前瞻指引（Guidance）未驗證新增下修 | 利率下行非衰退或轉鴿的獨立證明 |
| MARKET EXPECTATION | 報導稱市場擔心 NVIDIA 申報時點及 AI 投資回收；OpenAI 內部營收數字未獲官方確認 | 不作為會計不當、遲報或資本支出（CapEx）削減事實 |
| INFERENCE | 家數廣度與公債方向反駁廣泛折現率衝擊；集中估值折價比資金失靈更能解釋本窗 | 信用同步資料缺失，不能斷言沒有新壓力 |

## 台灣傳導（TAIWAN TRANSMISSION）

| 通道 | 目前證據與反證 | 時程 |
|---|---|---|
| 估值（Valuation） | TAIEX 40,963.46，275 漲／715 跌；台積電 2,260、約 −2.38%，跌幅小於大盤。TSM ADR 只有不同時點代理，未核驗同刻 SOX 對照 | 即時 |
| 金融條件與外資 | 現貨外資賣超約新台幣 412.18 億元；臺股期貨外資淨空 106,688 → 103,586 口。期現貨訊號不一致 | 即時至數週 |
| 匯率 | 台幣收弱；若開盤再弱且美元融資上行，外資避險才可能放大。美元成本與美元營收不能只看一邊 | 即時、數週 |
| 外需與供應鏈（Supply Chain） | 10 月外銷訂單同比 +78.3%；11 月台灣製造 PMI 58.6、新單 56.6，仍擴張但速度下降。韓國 11 月晶片出口同比 +264.9% | 數週至 1–3 季 |
| 日本與中國放大器 | 日圓、日股與亞洲科技部位可能相互放大；中國 PMI 未回擴張。兩者並非台灣晶圓或伺服器訂單的直接替代指標 | 即時至數月 |
| 能源成本 | LNG 與電力成本視採購合約、匯率與政策定價而異；應把石化原料、航運燃料與科技製造用電分開看 | 數週至 1–3 季 |

## 產業／股票敏感度（INDUSTRY / EQUITY SENSITIVITY）

- **晶圓與先進封裝（Advanced Packaging）：** 台積電第四季前瞻指引仍高於第三季營收。檢查高效能運算投片、封裝交期與資本支出，不用 ADR 下跌代替減單證據。
- **伺服器、電源、散熱與網通：** 算力租用商的股價敏感度較高，但轉成伺服器整機及零件實際出貨必須經過融資、採購與交付三關。
- **記憶體：** TrendForce 的第三季 DRAM 營收成長與部分 NAND 現貨下跌同時存在。HBM／伺服器 DRAM、消費 NAND、資料中心 SSD 應分別追蹤。
- **石化、航運及耗能製造：** 近月油氣價格低不等同 LNG 長約或電價同幅下調。運費、能源採購及用電對毛利傳導時滯不同，未做單股受益／受害判定。

## 市場週期 vs 基本面週期

**市場週期（Market Cycle）：** 盤前至開盤後賣壓可區分為兩段。這次第二段的相對幅度與曝險廣度，足以提示台灣科技開盤風險，但目前只有同日延續。

**基本面週期（Fundamental Cycle）：** NVIDIA 上次正式營收為 1,158 億美元、GAAP 毛利率 74.8%；下季營收指引為 1,300 億美元 ±3%，含額外一週，不宜直接外推單週增速。台積電第三季營收 467.2 億美元，第四季指引 523–543 億。WSTS 為產業預測、不是已實現數字；SEMI 未取得可按本窗認列的新量化發布。

## 分類與風險燈號變化（CLASSIFICATION & RISK LIGHT DELTA）

**分類：TACTICAL → TACTICAL。風險燈號：YELLOW → YELLOW。** 負向變化見於同一科技主題，多檔個股不能當成兩個獨立廣泛市場指標。不認定兩個訊號族群已共振，也沒有持續性、信用／資金同步確認，或基本面反證失效。

## 情境矩陣（SCENARIO MATRIX）

| 情境 | 確認組合 | 對台灣意義 |
|---|---|---|
| 集中重估延續 | 晶片相對股價弱，信用、美元融資與等權／家數廣度未同步轉差 | 高估值供應鏈先壓估值，不預扣實際營收 |
| 擴散至金融條件 | 信用利差與美元融資／全市場廣度至少兩項同步轉差，且能延續 | 外資現貨、台幣與非電子權重都要重估 |
| 回收跌幅 | 科技相對價差收復，正式披露與客戶指引未下修 | 戰術警報失效，回到訂單與出貨驗證 |

## 下一確認條件（NEXT CONFIRMATION）

1. 美股收盤核對 SOX 相對標普、晶片股與等權指數，確認是盤中急跌還是收盤保留。再配對 HY／IG 信用利差、MOVE 和 2Y／10Y／30Y 同窗資料。
2. SEC／NVIDIA 確認實際申報與是否更正；雲端客戶看資本支出（CapEx）、訂單交付、庫存（Inventory）與公司現金流，不採二手消息替代。
3. 下個台灣現貨交易日，比對外資買賣超、TAIFEX 淨部位、台幣與類股廣度；以當地交易時間及匯率換算 ADR，不做隔夜價差的機械推估。
4. 補取官方能源結算、庫存 7 日季節路徑、紐約 Fed 指數本期值，以及 Fed 決議與翌日 CPI；未得同步證據不先升級。

## SOURCE AUDIT

- **本窗市場：** [AP 10:10 ET 觀測](https://apnews.com/article/241e864d287230b0b68d809d508db46d)、[Reuters 開盤](https://www.investing.com/news/stock-market-news/nasdaq-sp-500-open-lower-as-nvidia-falls-on-report-of-delayed-quarterly-filing-5067580)、[Guardian 盤中獨立觀察](https://www.theguardian.com/business/live/2026/dec/04/stocks-ai-bitcoin-crypto-encryption-fears-us-jobs-ftse-100-latest-news-updates)、[WSJ／Tradeweb 利率](https://www.wsj.com/finance/investing/u-s-treasury-yields-decline-as-stock-markets-remain-jittery-employment-data-awaited-67afecc1)、[WSJ 美元](https://www.wsj.com/finance/currencies/yens-danger-zone-seen-at-162-163-per-dollar-cfa0a60b)、[開盤 VIX 代理](https://wiseview.ai/news/stock-market-today-2026-12-04)。僅採可辨識早於 11:00 ET 的觀測，不採之後才產生的收盤欄。
- **官方總經／金融：** [BEA GDP](https://www.bea.gov/sites/default/files/2026-11/gdp3q26-2nd.pdf)、[BEA PCE](https://www.bea.gov/news/2026/personal-income-and-outlays-october-2026)、[BLS](https://www.bls.gov/news.release/empsit.nr0.htm)、[密大調查](https://www.sca.isr.umich.edu/)、[Fed 聲明](https://www.federalreserve.gov/newsevents/pressreleases/monetary20261028a.htm)、[Fed 日曆](https://www.federalreserve.gov/monetarypolicy/fomccalendars.htm)、[Treasury](https://home.treasury.gov/resource-center/data-chart-center/interest-rates)、[拍賣](https://fiscaldata.treasury.gov/datasets/upcoming-auctions/)、[FRED 實質收益](https://fred.stlouisfed.org/series/DFII10)、[ICE HY OAS](https://fred.stlouisfed.org/series/BAMLH0A0HYM2)、[NY Fed SOFR](https://fred.stlouisfed.org/series/SOFR)、[H.4.1](https://www.federalreserve.gov/releases/h41/Current/)、[SLOOS](https://www.federalreserve.gov/data/sloos/sloos-202610.htm)。
- **能源：** [WSJ 油價](https://www.wsj.com/business/energy-oil/oil-prices-extend-losses-as-global-supply-concerns-ease-0ede290f)、[Reuters 週中報價](https://ca.marketscreener.com/news/oil-extends-decline-as-rising-us-supply-offsets-middle-east-disruptions-ce7851d2d98bfe2d)、[EIA 庫存](https://www.eia.gov/petroleum/supply/weekly/)、[ICE TTF](https://www.ice.com/products/27996665/Dutch-TTF-Gas-Futures/data?span=1)、[GIE AGSI+](https://agsi.gie.eu/)、[GIE 派生庫存與價差](https://commoditynews.morgandowney.com/news/2026-12-04)、[季節庫存交叉核對](https://gasradar.io/briefing/daily/2026-12-04/)、[JKM 前日代理](https://jck-newlife.com/energy-daily-2026-12-04/)。ICE/GIE 頁面未曝本輪需用的完整結算／時序。
- **亞洲與台灣：** [TWSE 日盤及廣度](https://www.twse.com.tw/exchangeReport/MI_INDEX?response=html&type=ALLBUT0999)、[TWSE 法人](https://www.twse.com.tw/fund/TWT38U?response=html)、[TAIFEX](https://www.taifex.com.tw/cht/3/futContractsDateExcel)、[央行匯率](https://www.cbc.gov.tw/app.asp?xdUrl=appKeyIndicators.asp)、[國發會 PMI](https://www.ndc.gov.tw/nc_333_40730)、[財政部出口](https://www.mof.gov.tw/Eng/singlehtml/f48d641f159a4866b1d31c0916fbcc71?cntId=25f99a5315f04f15a626000b148eb28d)、[外銷訂單報導](https://focustaiwan.tw/business/202611200021)、[韓國產業通商部](https://english.motir.go.kr/eng/article/EATCLdfa319ada/2816/view?bbsCdN=2&pageIndex=1)、[中國 NBS](https://www.stats.gov.cn/english/PressRelease/202612/t20261201_1965979.html)、[BOJ](https://www.boj.or.jp/en/mopo/mpmsche_minu/index.htm)、[亞洲盤收市快照](https://orderflowfutures.com/en/sessions/nq/2026-12-04)。
- **公司及產業：** [SEC EDGAR](https://www.sec.gov/edgar/browse/?CIK=0001045810)、[NVIDIA 財報](https://investor.nvidia.com/news/press-release-details/2026/NVIDIA-Announces-Financial-Results-for-Third-Quarter-Fiscal-2027/)、[台積電 Q3 法說](https://investor.tsmc.com/english/quarterly-results/2026/q3)、[WSTS 預測](https://www.wsts.org/esraCMS/extension/media/f/WST/7884/WSTS-Autumn-FC-Release-2026-12-01-draft.pdf)、[SEMI](https://www.semi.org/en/news-resources/press-releases)、[TrendForce DRAM](https://www.trendforce.com/presscenter/news/20261201-13333.html)、[TrendForce NAND](https://www.trendforce.com/news/2026/12/02/insights-memory-spot-price-update-512gb-tlc-wafer-spot-prices-fall-8-18-on-weak-nand-demand-outlook-for-the-coming-quarter/)、[NY Fed GSCPI](https://www.newyorkfed.org/research/policy/gscpi)、[原始發布日曆](https://www.newyorkfed.org/research/calendars/i-dec26.html)。預測、代理、尚未核驗的事件與公司披露分開。

## 結論（BOTTOM LINE）

> 這一小時確認的是晶片與算力股在現金盤再次下探，台灣應優先核對電子股的相對表現與外資現貨，而不是假設全球資金鏈已轉壞。信用沒有同窗確認，正式訂單沒有可核驗下修，維持 YELLOW／TACTICAL。
<<<REPORT_END>>>
