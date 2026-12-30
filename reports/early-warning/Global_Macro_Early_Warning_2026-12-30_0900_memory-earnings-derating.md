<<<REPORT_BEGIN>>>
---
research_status: COMPLETE
report_type: MACRO_TAIWAN_EARLY_WARNING
run_id: MTW-20261230-0900-memory-earnings-derating
generated_at_taipei: 2026-12-30T09:06:29.957+08:00
coverage_start_taipei: 2026-12-30T08:00:00+08:00
coverage_end_taipei: 2026-12-30T09:00:00+08:00
report_name: Global Macro Early Warning
title: Global Macro Early Warning｜韓國記憶體雙雄出貨與獲利預估下修，估值折價加深但北美長約尚穩
format_version: 2
trigger_status: TRIGGERED
risk_light: YELLOW
classification: TACTICAL
slug: memory-earnings-derating
---
# Global Macro Early Warning｜韓國記憶體雙雄出貨與獲利預估下修，估值折價加深但北美長約尚穩

## 核心警報摘要（EXECUTIVE TAKE）

> 新訊號不是記憶體合約價已崩跌，而是出貨量與估值的預期同時下修：新韓證券調降三星電子及 SK hynix 2027 年獲利預測及目標價，韓國兩檔股票早盤跌幅也顯著大於大盤；然而北美長約、HBM 高階產品與台灣外銷訂單仍是重要反證。維持 YELLOW。

- 新韓證券今晨公開研究摘要的兩家公司目標價分別下調約29%與37%，明顯大於獲利預估下修幅度。這是券商預測，不是公司財報或正式降指引。
- SK hynix 第四季 DRAM/NAND 位元出貨成長預測雙雙降低4個百分點；另一家券商 Hana 早前亦下修短期出貨，交叉支持中國客戶調整及消費端需求疲弱。
- 韓國 KOSPI 開低1.49%，記憶體雙雄早盤相對更弱，延續美國記憶體股昨日壓力；日本股市較穩，台灣現貨開盤新數未能可靠核驗。
- 台灣傳導目前以風險溢價和記憶體模組庫存最直接。晶圓代工與 AI 伺服器的訂單不能從韓國兩家公司目標價機械推導。

## 訊號變化總覽（SIGNAL DELTA）

| 訊號 | 前值→目前 | 方向／Delta | 嚴重度 | 信心 | 跨資產確認 | 台灣關聯 |
|---|---|---|---|---|---|---|
| memory_cycle | SK 出貨估計 DRAM +24%→+20%、NAND +5%→+1% | ↘ 惡化：量與倍數修正 | 4/5 | 中高 | 三星、SK、MU、SOX 相對弱 | 記憶體、模組、供應鏈 |
| semiconductor_relative_weakness | 昨日韓股反彈→今日雙雄落後指數 | ↘ 惡化：佐證 | 3/5 | 中高 | 韓股、昨日美股晶片 | 即時估值 |
| asia_export_cycle | 韓11月產量與庫存分歧→市場佐證 | ↘ 惡化：既有警報延續 | 4/5 | 中高 | 韓國晶片相對弱 | 外需與產業週期 |

只有 memory_cycle 本次展開。昨日 NAND 合約預測下降及今日08:00 韓國產量警報不是獨立的新觸發；此次是企業獲利及估值預期的新增確認，不重複計算同一事實。

### Signal #1｜記憶體出貨、獲利預測及估值同步下修

**Severity 4/5｜Confidence 中高｜TACTICAL｜Risk Light：Yellow → Yellow**

- FACT：新韓證券研究摘要標示韓國時間12/30 07:28/07:29已獲公開核准，於早盤市場確認時重新核驗。摘要為原始券商資料，完整報告 PDF 本輪未取得。
- MARKET EXPECTATION：SK hynix 第四季營收（Revenue）約123.9兆韓元、營業利益100兆韓元，較市場預期各低約3.2%；三星營業利益124兆韓元，低於126.4兆韓元共識。
- MARKET EXPECTATION：三星2027年營收、營業利益估計下修4.6%、6.2%；SK hynix 2027年利益估計下修3%。非實際公司營收或每股盈餘（EPS）更新。
- FACT：KOSPI 今晨開於5,160.62，三星與 SK hynix 早盤分別約跌2.71%、3.72%。日韓市場年底封關，成交不足以排除部位因素。
- INFERENCE：市場對中國客戶訂單延期和消費性產品調整的折價已由現貨報價擴散至獲利預測，但高階產品合約平均售價（ASP）預測並未同步下修。

| 項目 | 前值 | 目前估計 | 修正幅度 | 口徑 |
|---|---:|---:|---:|---|
| 三星目標價 | 450,000韓元 | 320,000韓元 | −28.89% | 新韓券商 |
| SK hynix 目標價 | 3,000,000韓元 | 1,900,000韓元 | −36.67% | 新韓券商 |
| 三星2027營收 | 未直接取得原值 | 935.35兆韓元 | −4.6% | 券商估計 |
| 三星2027營業利益 | 未直接取得原值 | 590.39兆韓元 | −6.2% | 券商估計 |
| SK 2027獲利 | 未直接取得原值 | 原值下調 | −3% | 券商摘要 |
| SK Q4 DRAM 位元出貨成長 | +24% | +20% | −4pp | QoQ 券商估計 |
| SK Q4 NAND 位元出貨成長 | +5% | +1% | −4pp | QoQ 券商估計 |
| SK Q4 DRAM/NAND ASP | +9% / +11% | +9% / +11% | 0pp | QoQ 券商估計 |
| 三星 Q4 DRAM/NAND ASP | +10% / +7% | +10% / +7% | 0pp | QoQ 券商估計 |

#### 機制

晶片銷售額近似位元出貨量乘單位售價。出貨率下修即使售價不變，也會壓低收入；庫存與固定成本進一步影響毛利率（Gross Margin）和現金流量。

Hana 12/28 報告同樣觀察到中國雲端客戶資料中心擴建受限制、PC與手機需求偏弱。Hana 的2027年假設仍維持，說明「訂單延後或改由其他地區吸收」與「需求永久消失」是不同情境。

#### 市場定價

新韓以2027年每股淨值約145,537韓元乘2.2倍目標 P/B 評估三星；SK hynix 以903,920韓元乘2.1倍。目標價修正遠大於盈餘修正，包含同業倍數與風險溢價調整，不能將目標價下調解讀為同幅度的獲利崩落。

兩檔韓國股票的相對弱勢可確認當前市場對此風險重新定價；但同一交易時段的各資料商快照未同步，不能實施精確事件回歸或斷言單一研究摘要造成全部跌幅。

#### 反向證據

- 新韓兩家公司投資評等仍維持買進；預測三星第四季營業利益季增約15%、SK 季增約20%，並未預測總獲利衰退。
- Hana 持續預測 SK 2027年營收及營業利益年增54%、60%，其第四季下修並未延伸成2027年全面下修。
- 新韓與 Hana 均認為北美客戶可能吸收延遲量，但還未有實際交付數據證明。HBM4E 已進入客戶驗證級量產而非已確認大規模商業交貨。
- TrendForce 仍估一般 DRAM 合約價2027Q1上升3–8%，NAND 下跌3–8%；不可把兩者合併為所有記憶體跌價。
- 台灣11月外銷訂單與設備需求仍具強勢，尚未出現公司實際訂單及毛利大幅下修的同步證據。

#### 台灣傳導

即時：記憶體族群的估值（Valuation）及短期部位（Positioning）會較容易受到韓美同行下跌拖累。數週至數月：中國客戶位元採購調整若延長，可能使相關模組、控制器、封測的庫存（Inventory）周轉及議價承壓。1–3季：需驗證北美高階需求能否吸收延期量與台灣製造訂單。

#### 下一確認條件

公司實際第四季出貨與毛利率、2027Q1 DRAM/NAND 合約價、中國 CSP 資本支出（CapEx）及美國核准發放。若出貨預估重新上修且長約價穩、韓臺半導體相對強度回升，即削弱本次警訊；若公司下修指引且信用、外資、匯率同步惡化，重新評估風險升級。

## 為何重要（WHY IT MATTERS）

1. **Data/Policy：** 中國雲端服務商採購縮減及終端消費較弱是兩家券商的共同預估。出口限制的實施、許可與實際減量需分開核對。
2. **Rates/FX/Credit/Liquidity：** 美國長債殖利率（Yield）高位與美元偏強會提高股票所需風險補償；信用利差（Credit Spread）尚未給出新壓力確認。
3. **Sector/Flows：** 韓國記憶體權值股相對弱勢與美國 SOX 昨日走跌，顯示市場對半導體估值的容忍度下降。
4. **Earnings/Valuation：** 價格仍高不代表出貨與獲利必然超預期。目標價調整結合預測獲利與估值倍數，不能當作已發生的損失。
5. **Taiwan：** 台灣供應鏈同時服務北美與亞洲，須分清高階先進製程、傳統記憶體與消費端曝險。關注實際訂單、產能利用率及庫存天數。

## 總經與政策細節（MACRO / POLICY DETAIL）

| 家族 | 當前最新可驗證資訊 | 經濟解讀 | 本輪變化 |
|---|---|---|---|
| Growth | 美國Q3 GDP 4.3% vs Q2 2.2%；私人最終銷售修至5.5% | 需求仍有韌性，Q4估計放緩 | 非新發布 |
| Inflation | 11月PCE核心月升0.2% vs0.3%；年升3.4% | 核心邊際降溫，未回目標 | 非新發布 |
| Labor | 11月非農−6千 vs 10月修後+144千 | 單期降溫，需下一次就業 | 非新發布 |
| Fed / Monetary Policy | 12/9利率4–4.25%；紀要台北12/31 03:00 | 市場Jan升息約85%，尚無新決策 | 等待 |
| Rates / Term Premium | 10Y5.07%；亞洲報價約5.058% | 長端偏高，微幅回落 | 未新跳升 |
| Liquidity / Market Plumbing | Fed H4.1週均準備金約2.95兆美元、TGA約0.90兆 | 年末流動性（Liquidity）需追蹤 | 未見新增異常 |
| Credit / Bank Credit | HY OAS 3.52%、SOFR4.22%（12/28） | 尚非信用危機 | 最新12/29未得 |
| Fiscal / Treasury Supply | 2/5/7Y標售需求均較前次弱 | 期限溢酬（Term Premium）上行壓力 | 已警報、無新標售 |
| FX / Global Dollar | DXY約106.77、JPY近163 | 美元偏高但未急升 | 亞盤近持平 |
| Commodities / Inflation Chain | 四能源價格日跌，EU儲氣仍低 | 價格寬鬆與儲氣脆弱並存 | 不新增升級 |
| Global Trade / Supply Chain | 韓國12月出口預期+87.9%；新晶片規則仍待生效 | 區域需求重新配置 | 券商新確認 |
| China / Asia / Taiwan Cycle | 韓國晶片量弱、台灣訂單強 | 產業內及地域分化 | 記憶體預估下修 |

美國12月Dallas服務業與住房偏弱，但銀行貸款仍增加；這不等同需求突然停止。中國11月工業利潤增幅降至4.9%，整體與高科技部門分化。日本11月工業生產僅月增0.2%，仍低於預期；日圓偏弱與設備外需是台灣額外放大器。

### 能源通膨固定檢查（energy_inflation）

| Core input | 刷新值及日期 | 前值 | 1D | 5D / 7D / 20D | 20D範圍、分位／z |
|---|---|---|---|---|---|
| lng_jkm | 20.455 USD/MMBtu；12/29延遲Feb參考 | 20.665 | −1.02% | −2.32% / −4.10% / −25.43%* | 20.255–27.445；10%, z−1.23 |
| gas_ttf | 64.550 EUR/MWh；12/29 Jan日資料 | 66.748同一來源 | −3.29% | −5.66% / −7.91% / −24.79% | close63.84–87.529；10%, z−1.34 |
| oil_brent | Feb89.37 USD/bbl；12/29 settlement | 90.15 | −0.87% | 同合約5D/7D/20D UNAVAILABLE | 同合約UNAVAILABLE |
| oil_wti | Feb78.93 USD/bbl；12/29 settlement | 79.89 | −1.20% | 同合約5D/7D/20D UNAVAILABLE | 同合約UNAVAILABLE |
| eu_gas_storage | 54.6%、618TWh，gas day12/29 | 54.7%、619TWh | −0.1pp／−1.1TWh | 完整5/7/20D同口徑 UNAVAILABLE | 5年均71.9%、差−17.3pp |

* JKM 12/16連續合約換月跳變，20D變動不能直接當同合約需求衝擊。價格序列為最近20個交易日收盤經驗分位（含目前值）；z為同窗母體標準差。節假日重複報價及週末薄量不列入交易日計算，7D為相隔7日曆日報價。TTF早先版本前值66.305，較新歷史來源為66.748，紀錄來源差異，不當作官方修訂。

| 補充代理 | 12/29 | 前值 | 1D／5D／7D／20D | 20D範圍／分位 |
|---|---:|---:|---|---|
| Brent March延遲連續代理 | 87.13 |87.99 | −0.98% / −3.84% / −7.21% / UNAVAILABLE | 83.17–95.33，25%，z−0.74 |
| WTI連續代理 | 78.57 |79.89 | −1.65% / −3.80% / −6.84% / −4.65% | 76.08–86.99，25%，z−0.97 |
| WTI 亞洲盤12/30 |78.72 |78.57 | +0.19%（供應商連續報價） | 尚非結算 |

亞洲盤WTI報價為延遲或盤中代理，不與結算混用。Brent February 結算可靠；最新同合約盤中報價未獲取。JKM、TTF 標注為日度 assessment/futures proxy，精確官方 assessment 時間未取得。EU資料為 GIE/AGSI+ 轉載，建頁時間12/29 23:32 UTC（台北12/30 07:32），與另一來源的日切時間有差別。

**門檻：** LNG/gas 1D<8%、5D<15%；油1D<5%、已知代理5D<10%；四種同向下跌但未有一種達中度門檻，因此未符合 breadth 或 breakout。庫存差−17.3pp跨越5pp門檻但較前日−17.4pp微收斂，為持續性既有壓力而非新增事件，未升級。正式評估仍包含需求、供應及通膨市場。

**反向證據：** EU 7日 LNG輸出4,231 GWh/d，去年同期4,036；部分國家出現回補，加上較溫和天氣減輕即時壓力。API原油庫存預報增850萬桶、Reuters共識減52.5萬桶，正式 EIA 今晚確認。地緣供應風險未消失，但受影響流量/容量比例、運價、個別遠期曲線與供給恢復量化未取得，不據此直接升級。

能源信號方向：既有儲氣不足增加輸入性通膨風險，價格回落與庫存證據相抵；本輪邊際 → 中性，核心通膨降溫另外呈現。台灣電力、LNG、塑化、航運及科技製造成本須看實際採購合約與匯率，不能推導特定公司得失。

## 跨資產確認（CROSS-ASSET CONFIRMATION）

| 資產 | 最新 / 時點 | 變化 | 判讀 |
|---|---|---|---|
| UST2Y/10Y/30Y | 4.85/5.07/5.46% 12/29官方 | 0/+3/+2bp | 期限供給偏弱 |
| 曲線 2s10s | +22bp | 前日+19bp | 長端偏弱 |
| Real 10Y、BE | 2.87%、約2.17% 12/28 | 12/29未取得 | 不冒充即時 |
| 亞洲UST2Y/10Y/30Y | 4.856/5.058/5.455% indicative | 10Y比官方close低約1bp | 未新上衝 |
| DXY、JPY、EUR | 106.77；約162.7；1.063 | 美元近持平/前日升 | 仍偏高 |
| Gold | spot約3545.5；Feb3553.5 | 期貨約−0.3% | 暫非避險急升 |
| HY OAS、SOFR | 3.52%、4.22% 12/28 | OAS前值3.53% | 信貸壓力未擴 |
| MOVE、VIX | 88.69 12/28；15.55 12/29 | MOVE+5.96舊值；VIX+0.78% | 不同交易日 |
| S&P500 / Nasdaq | 7393.40 /24936.33 12/29 | −0.34%/−0.61% | 估值偏壓 |
| SOX / MU | 9634.80 /712.35 12/29 | −1.96%/−4.54% | 晶片相對落後 |
| KOSPI | open5160.62；早盤5165.94 | −1.49%/−1.38% | 昨日漲1.93%後回落 |
| Samsung / SK | 176200 /1114000 KRW 延遲早盤 | −2.71%/−3.72% | 落後KOSPI |
| Nikkei | 約60727 CFD指示價 | −0.05%，開盤報導約60603 | 日韓分化 |
| 上證/恆生 | 3562.50/22496.09 12/29 | +0.25/+0.50% | 今日尚未開盤 |
| TAIEX / Taiwan semi | 38774.44/1326.22 12/29 | +2.39%/+1.88% | 昨日廣泛反彈 |
| TX night | 38709 12/30 05:00 | −370/−0.95% | 盤前參考 |
| 台積電 ADR / spot | 342.59美元 /2140元 12/29 | −1.56%/+0.94% | 不同步價格 |
| USD/TWD | 33.025 12/29 CBC | 33.031→33.025 | 前收新台幣微升 |

> 韓美半導體走弱是兩個地區的產業價格確認，不等於全球風險資產與信用市場同時惡化。台灣現貨今日剛開盤，資料商仍返回前一交易日，故不推估當日廣度或即時新台幣成交。

## 證據與反向證據（EVIDENCE VS COUNTER-EVIDENCE）

| 支持證據 | 反向證據 | 性質 | 信心 |
|---|---|---|---|
| Shinhan公開摘要：兩公司出貨/獲利/目標價調降 | ASP與買進評等維持 | 原始券商預測 | 高其存在，中實現 |
| Hana獨立報告：Q4出貨疲弱、中國CSP投資受限 | 2027價格及出貨假設未改 | 獨立券商預測 | 中高 |
| TrendForce 12/29 NAND下跌預測及DRAM漲幅放緩 | 高階HBM、DRAM合約仍正 | 產業研究預測 | 中高 |
| 韓國11月官方半導體產量連2月下降 | 半導體生產年增21.5%，出口額仍增 | 實際數據 | 高 |
| 韓兩記憶體股早盤相對弱，美國MU昨日重挫 | 年底薄量、昨日反彈，日股跌幅較小 | 市場價格 | 中高 |
| 台灣領先指標連2月下降 | 外銷訂單130.976bn美元、年增79.4% | 官方實際 | 高 |

來源獨立性：Yonhap、News1、EToday只是對同一新韓報告的獨立報導，不當作彼此獨立的基本面研判。Hana 自身公開研究及 TrendForce 產業研究為不同機構；股價為另一市場觀測。沒有客戶確認取消量、公司新的正式盈利指引或官方合約價，不宣稱已實現。

## 台灣傳導（TAIWAN TRANSMISSION）

| 通道 | 潛在風險 | 反向條件 | Horizon |
|---|---|---|---|
| 估值 | 晶片、記憶體和高估值硬體折價 | 台股晶片相對回升 | 即時 |
| 外需 | 中國CSP、PC/手機減量與延單 | 北美訂單及先進製程新增需求 | 數週至數月 |
| 金融條件 | 高長債殖利率與期貨避險提高風險溢價 | 台灣外資現貨持續流入、信用穩 | 即時/數週 |
| 匯率 | 美元偏強影響進口與美元融資 | TWD穩定及出口美元收入 | 即時 |
| 日本放大器 | 設備供應鏈需求、日圓及利率變動 | 日本股票與設備訂單回穩 | 數週至1–3季 |
| 中國放大器 | 先進運算限制、庫存調整 | 需求轉地區且訂單不取消 | 1–3季 |
| 能源 | LNG/電力合約、匯率與成本通膨 | 能源價格下降、庫存差收斂 | 數週至1–3季 |

### 台灣固定檢查

- TWSE：12/29外資買超約224.44億元、連4買；上漲832、下跌167、平盤73。當日12/30收盤統計未出。不同市場報導口徑含鉅額及ETF，不混算。
- TAIFEX：12/29外資台指期淨空101,994口，前98632口，增加3362口；現股買超與期貨加空並存，並不必然為裸空。今日夜盤偏弱已確認。
- SOX與台灣半導體異步：12/29台半+1.88%落後TAIEX 0.51pp，而美國SOX隔夜落後NASDAQ約1.35pp。今日台股盤中尚無可靠同時點價量。
- TSM ADR/spot 換算比率（5股）：342.59 × 33.025 / 5 ≈2262.81元，較前日現貨2140約5.74%溢價，非同步可交易價差。
- WSTS/SIA：2026年市場規模預測約1.8兆美元、2027年約2.6兆美元；SEMI三季設備出貨48.84bn美元、年增45%，仍是上游反證。
- 台灣11月出口約92.73bn美元、年增44.8%；外銷訂單130.976bn美元，電子與資通訊主導。領先指標103.08，下降0.18%，與同時指標上升1.02%分化。
- 主要公司：TSMC Q4營收指引52.3–54.3bn美元、毛利65–67%、全年CapEx 60–64bn美元；MU FY27Q2營收指引68bn±1.5bn美元、調整後毛利預估87%。此為最近既有公司指引而非今日新公布。
- 韓國11月半導體出口約62.98bn美元、年增264.9%；同時實質產量下降，不可混同價格、量及終端需求。12月實際出口待1/1。
- 記憶體最新合約價為 TrendForce 預測；現貨12/29 DDR4 16Gb約63.625、下跌1.36%，新12/30逐項日盤未得。需繼續監控是否從傳統產品擴散至高階。

## 產業／股票敏感度（INDUSTRY / EQUITY SENSITIVITY）

| 產業 / 觀測標的 | 敏感度 | 可能機制 | 觀察重點 |
|---|---|---|---|
| 韓美記憶體（Samsung、SK、MU） | 高 | 出貨、ASP、產品組合、倍數 | Q4實績與Q1長約 |
| 台灣記憶體及模組 | 高但方向依曝險 | 庫存成本、轉售議價、終端訂單 | 實際庫存週轉及毛利 |
| 封測、控制器 | 中高 | 位元出貨及客戶產品組合 | 產能利用率與訂單 |
| 先進晶圓代工與封裝（TSMC） | 中 | AI資本支出與折現，非純DRAM | 1/14公司法說 |
| 伺服器、電源與散熱 | 中 | 中國與北美訂單分化 | 實際CSP資本支出 |
| 消費電子 | 中 | PC/手機成本、價格彈性 | 需求及存貨 |
| 金融、傳產、航運、塑化 | 間接 | 利率及能源成本 | 信用、電力與運輸價格 |

不能從同業目標價直接推出台灣個股 EPS；需各家公司營收組合、庫存、採購條件和前瞻指引（Guidance）。本表不構成交易建議。

## 市場週期 vs 基本面週期

市場週期（Market Cycle）已出現再定價：韓記憶體雙雄較市場弱、隔夜美國記憶體股大跌、券商目標倍數下降。此組合支持估值調整的警訊。

基本面週期（Fundamental Cycle）較不一致：出貨預期下修與實際韓國產量下降，但合約ASP仍預估上升、高階產品資格驗證推進，台灣外銷訂單及設備需求強。

> 全球AI基本面尚未證實轉空。此階段應把獲利上修幅度縮小、預期增速放緩與獲利絕對值衰退分開，並等待公司實際出貨數據。

## 分類與風險燈號變化（CLASSIFICATION & RISK LIGHT DELTA）

- TRIGGERED：新增且具實質性的企業預測修正；新韓原始摘要與Hana獨立預測，再加韓國盤中股票確認。即使公告核准時間早於08:00，今輪新取得的早盤市場確認及企業預測細節尚未在前輪產量警報評估，並非重複同一事件。
- TACTICAL：目前以市場估值、區域性庫存/出貨調整為主。尚無多家正式公司指引、持續信用壓力和實際終端需求下降共振。
- Risk Light：**YELLOW → YELLOW**。即使韓國兩家公司同跌，集中於同一產業與市場，尚不足支持全球跨資產風險升級；獨立的兩項全球性惡化、市場持續性和反證失效仍待確認。
- 排序：成長/通膨雙向 → 折現壓力大於美元融資壓力 → 產業/因子/年底部位而非已確認全面風險規避 → 基本面有局部訊號但整體仍分化 → 台灣傳導以估值和訂單核驗。

## 情境矩陣（SCENARIO MATRIX）

| 情境 | 驗證條件 | 可能傳導 | 燈號 |
|---|---|---|---|
| 基準：局部修正 | DRAM長約穩、北美吸收遞延，中國需求仍受限 | 記憶體股波動、台灣AI鏈分化 | YELLOW |
| 下行：出貨與價皆弱 | 公司下修Q1指引、DRAM/NAND價格擴散下跌、台外資/信用走弱 | EPS及風險溢價同時承壓 | 符合跨資產才ORANGE |
| 緩和：需求轉移 | 北美長約吸收、庫存天數下降、台訂單驗證 | 估值折價收斂 | YELLOW，後續再評估 |
| 尾部：美元融資/供給 | 美債長端與信用同步惡化，能源供給量化中斷 | 估值、外需、匯率、成本共振 | 依證據升級 |

## 下一確認條件（NEXT CONFIRMATION）

| 觀察項 | 時點 | 正向反證/緩解 | 惡化條件 |
|---|---|---|---|
| 韓、臺半導體相對與成交量 | 今日盤中及收盤 | 相對價量回穩 | 雙邊持續落後及廣度轉弱 |
| 外資現貨、TAIFEX、TWD | 台灣收盤 | 現貨續買且空單收斂 | 賣超、加空及匯率同步 |
| FOMC minutes | 12/31 03:00台北 | 升息共識緩和 | 更廣泛鷹派及收益率反應 |
| 美國 EIA 原油 | 今晚 | 庫存增加/供應穩 | 庫存大跌與供應中斷 |
| 韓國出口、晶片設備許可 | 1/1及政策公布 | 訂單與實際量正常 | 延遲變成取消、許可收緊 |
| TSMC/SK/其他財報 | 1/14、1/28等 | 訂單、毛利、CapEx符合預期 | 公司正式降指引 |
| DRAM/NAND合約、CSP | 1月 | ASP支撐、延期量被吸收 | 多來源下修及存貨惡化 |

## SOURCE AUDIT

本輪擷取時間約台北09:00至報告編製期間；觀察時點按原始資料日期列示，公開摘要、券商預估、官方實際與即時報價分開。盤中報價為當前可得延遲快照，若資料商時區不明則不假稱精確撮合時刻。官方日統計尚未發布的12/30台灣資料保持UNAVAILABLE。

| ID | 來源與連結 | 時點/範圍 | 品質與限制 |
|---|---|---|---|
| S1 | [Shinhan research](https://t.me/s/shinhanresearch) | 12/30 07:28–07:29 KST公開核准 | 原始摘要，完整PDF未取 |
| S2 | [Shinhan Samsung PDF reference](https://bbs2.shinhansec.com/board/message/file.pdf.do?attachmentId=355709) | 12/30 | UNAVAILABLE原檔 |
| S3 | [Shinhan SK PDF reference](https://bbs2.shinhansec.com/board/message/file.pdf.do?attachmentId=355708) | 12/30 | UNAVAILABLE原檔 |
| S4 | [Hana Securities SK preview PDF](https://file.hanaw.com/download/research/FileServer/WEB/industry/enterprise/2026/12/24/SKH_4Q26Pre.pdf) | 文件內12/28 | 獨立原始券商 |
| S5 | [Yonhap](https://www.yna.co.kr/amp/view/AKR20261230025500008) | 12/30 08:38 KST | 核對目標與假設 |
| S6 | [News1](https://www.news1.kr/finance/general-stock/6402500) | 12/30 09:06 KST | SK財測，非獨立來源 |
| S7 | [EToday](https://www.etoday.co.kr/news/view/2666633?trc=sub_list_news) | 12/30 07:51 KST | 三星財測 |
| S8 | [Financial News Korea](https://www.fnnews.com/news/202612300903130448) | 12/30 09:04 KST | KOSPI open |
| S9 | [Newsis](https://nwww.newsis.com/view/NISX20261230_0003928730) | 12/30 09:01 KST | KRX開盤交叉 |
| S10 | [KOSPI](https://www.investing.com/indices/kospi) | 12/30早盤 | 供應商報價 |
| S11 | [Samsung](https://www.investing.com/equities/samsung-electronics-co-ltd) / [SK](https://www.investing.com/equities/sk-hynix-inc) | 12/30早盤 | 延遲快照、非同步 |
| S12 | [Nikkei](https://www.investing.com/indices/japan-ni225) | 12/30早盤 | CFD指示，非正式收盤 |
| S13 | [Korea output Yonhap](https://en.yna.co.kr/view/AEN20261230001351320) | 12/30 08:10 KST | 官方數據轉述 |
| S14 | [Korea briefing](https://m.korea.kr/briefing/pressReleaseView.do?newsId=156795911&pWise=mMain&pWiseMain=L1) | 11月工業，12/30發布 | 直接開啟本輪失敗 |
| S15 | [TrendForce](https://www.trendforce.com/presscenter/news/20261229-13376.html) / [2027 outlook](https://www.trendforce.com/research/download/RP261223JX) | 12/29、12/24 | 估計 |
| S16 | [SK HBM4E Reuters](https://www.reuters.com/world/asia-pacific/sk-hynix-starts-hbm4e-chip-production-samsung-rivalry-intensifies-2026-12-27/) | 12/27 | 公司說法，未量化商業交貨 |
| S17 | [Korea Dec export poll](https://www.reuters.com/world/asia-pacific/south-korea-december-exports-seen-rising-879-chip-boom-endures-2026-12-29/) | 12/29 | 預期非實際 |
| S18 | [Taiwan MOEA orders](https://www.moea.gov.tw/Mns/DOS_E/Publish/wHandPublish_File.ashx?pub_id=3408) | 11月 | 原始數據 |
| S19 | [NDC indicators](https://www.ndc.gov.tw/nc_332_40803) | 12/28 | 原始國發會 |
| S20 | [Taiwan TWSE](https://www.twse.com.tw/rwd/zh/afterTrading/MI_INDEX?response=html&type=IND) | 12/29 | 官方收盤 |
| S21 | [TAIFEX](https://www.taifex.com.tw/enl/eng3/futContractsDate) / [Night futures](https://money.udn.com/money/story/11112/9969834) | 12/29–30 | 期貨時點區分 |
| S22 | [CBC FX](https://www.cbc.gov.tw/en/lp-700-2-1-60.html) | 12/29 | 官方收盤 |
| S23 | [TWSE intraday](https://www.twse.com.tw/app/zh/home/ir-charts-taiex.html) | 12/29返回 | 12/30 UNAVAILABLE |
| S24 | [Taiwan breadth/foreign flows](https://sixdusts.com/tw) | 12/29及12/30盤前 | 報價及廣度代理 |
| S25 | [NASDAQ SOX](https://indexes.nasdaq.com/index/overview/sox) | 12/29 | 指數發布者 |
| S26 | [TSMC](https://investor.tsmc.com/english/quarterly-results/2026/q3) / [Micron](https://investors.micron.com/news/press-release/2026/Micron-Technology-Inc--Reports-Record-Results-for-the-First-Quarter-of-Fiscal-2027/) | 最近正式財報 | 公司原始指引 |
| S27 | [WSTS](https://www.wsts.org/esraCMS/extension/media/f/WST/7884/WSTS-Autumn-FC-Release-2026-12-01-draft.pdf) / [SEMI](https://www.semi.org/en/semi-press-release/global-semiconductor-equipment-billings-increased-45-percent-year-over-year-in-q3-2026-semi-reports) | 12月/3Q | 產業原始 |
| S28 | [BEA PCE](https://www.bea.gov/news/2026/personal-income-and-outlays-november-2026) / [GDP](https://www.bea.gov/sites/default/files/2026-12/gdp3q26-3rd.pdf) | 12/23 | 官方 |
| S29 | [BLS jobs](https://www.bls.gov/news.release/empsit.nr0.htm) / [GDPNow](https://www.atlantafed.org/research-and-data/data/gdpnow) | 11月/12月 | 官方，估計分開 |
| S30 | [Fed calendar](https://www.federalreserve.gov/monetarypolicy/fomccalendars.htm) / [H4.1](https://www.federalreserve.gov/Releases/H41/current/default.htm) | 12/28 | 原始 |
| S31 | [H8](https://www.federalreserve.gov/releases/h8/current/) / [SLOOS](https://www.federalreserve.gov/data/sloos/sloos-202610.htm) | 12/16/10月 | 原始 |
| S32 | [UST Treasury](https://home.treasury.gov/resource-center/data-chart-center/interest-rates/TextView?type=daily_treasury_yield_curve) / [7Y auction](https://www.treasurydirect.gov/instit/annceresult/press/preanre/2026/R_20261229_2.pdf) | 12/29 | 原始 |
| S33 | [Real yield](https://fred.stlouisfed.org/series/DFII10) / [HY OAS](https://fred.stlouisfed.org/series/BAMLH0A0HYM2) / [SOFR](https://fred.stlouisfed.org/series/SOFR) | 12/28 | 12/29未發布 |
| S34 | [Census trade](https://www.census.gov/econ/indicators/2026/advance_report2611.pdf) | 12/28 | 原始預估統計 |
| S35 | [China NBS](https://english.www.gov.cn/archive/statistics/202612/27/content_WS6b30c261c6d00ca5f9a0f1c2.html) | 12/27 | 官方 |
| S36 | [Reuters dollar](https://www.reuters.com/world/africa/dollar-stands-strong-strikes-cuba-lift-safe-haven-demand-yen-lingers-2026-12-29/) / [gold](https://www.reuters.com/world/india/gold-holds-steady-markets-await-fed-minutes-rate-clues-2026-12-30/) | 12/29–30 | 市場報導 |
| S37 | [JKM history](https://www.investing.com/commodities/lng-japan-korea-marker-platts-futures-historical-data) | 12/29 | 延遲日度 |
| S38 | [TTF history](https://in.investing.com/commodities/ice-dutch-ttf-gas-c1-futures-historical-data) | 12/29 | 延遲，前值異版 |
| S39 | [Brent](https://www.investing.com/commodities/brent-oil-historical-data) / [WTI](https://www.investing.com/commodities/crude-oil-historical-data) | 12/29–30 | 滾動代理與結算分開 |
| S40 | [Reuters oil](https://www.reuters.com/business/energy/oil-edges-up-hormuz-attacks-stoke-supply-concern-2026-12-29/) / [WSJ oil](https://www.wsj.com/world/middle-east/oil-futures-little-changed-as-market-weighs-iran-cuba-events-a5b275ba) | 12/29 | Feb結算與API |
| S41 | [GIE](https://www.gie.eu/) / [GasAlpha GIE](https://gasalpha.com/eu-storage) | gas day12/29 | 原始及轉載，時區不同 |

### Canonical signals 全覆蓋（固定21項；詳細研究欄位不省略）

下表並非額外訊號卡片。當前觀測數據與歷史比較、來源時點限制均以本輪重新查取得的內容為主；UNAVAILABLE 不代為填補。

| 訊號 | 變化與目前 | 前值／共識／修訂 | 速度／持續性 | 廣度／市場反應 |
| --- | --- | --- | --- | --- |
| rates_shock | 美債長端偏高，亞盤略回落；12/29 2Y4.85/10Y5.07/30Y5.46；亞洲10Y5.058、2Y4.856 | 4.85/5.04/5.44；共識 非經濟發布；N/A；修訂 12/29 real/OAS未發布 | 0/+3/+2bp; 2s10s22vs19；多日高位，非本小時新跳升 | 長端較短端弱；SOX−1.96%；韓股開低 |
| fed_policy_tightening | 等待紀要；無新決策；4–4.25%（12/9）；Jan升息約85% LSEG | 4–4.25%；共識 市場預期約85%，非Fed承諾；修訂 無 | 本輪無新政策；12月升息後維持 | USD/長債；DXY約106.77 |
| gold_treasury_divergence | 金價早盤穩而殖利率小回落；XAU約3545.5；Feb3553.5；10Y5.058 | 前日金逾−1%；10Y5.07；共識 N/A；修訂 無 | 金現貨約+0.07%、期貨−0.3%；前日美元／利率壓力 | 未見金債雙避險異常；S&P期小跌 |
| semiconductor_relative_weakness | 韓國晶片雙雄相對弱，市場確認早晨報告；Samsung176200−2.71%, SK1114000−3.72%, KOSPI5165.94−1.38%；SOX9634.80−1.96% | Samsung181100、SK1157000、KOSPI5238.44；SOX9825.07；共識 無價格共識；KOSPI盤前預計5095–5200；修訂 報價供應商時區未揭露 | 相對KOSPI−1.33/−2.34pp；SOX相對NASDAQ−1.35pp；12/28跌、12/29反彈、12/30再跌 | 韓美記憶體，日股輕跌；外資/機構韓早盤賣；美股已收 |
| ai_fundamental_cycle | 中國CSP投資受限但HBM/北美仍有契約支撐；TSMC Q4 guidance52.3–54.3bn GM65–67; MU FQ2 rev68bn±1.5 GM87%; HBM4E qualification | Q3 TSM guidance; MU FQ1 63.61bn；共識 市場預期不同；未取得新公司指引；修訂 無本輪公司下修 | MU前瞻年季成長仍正；強勢，局部中國延期 | HBM/eSSD vs消費 NAND；記憶體股跌，NVDA−1.23% |
| memory_cycle | 新券商獲利/出貨修正與韓股同步弱；非只昨日期格價差；Shinhan：Samsung 450k→320k；SK 3m→1.9m；2027 profit−6.2%/−3%；SK DRAM/NAND B/G20/1% | Samsung450k SK3m；SK B/G24/5%；共識 Q4 Samsung op126.4tn vs124; SK Q4 revenue/op各低3.2%；修訂 目標−28.9/−36.7%；Samsung rev−4.6% op−6.2%；SK earnings−3% | SK B/G各−4pp；目標壓縮大於獲利修正；Hana12/28已下修Q4，Shinhan今晨再確認 | Samsung、SK、消費+中國CSP；北美契約未變；Samsung−2.71、SK−3.72；MU−4.54昨日 |
| asia_export_cycle | 韓11月產量/庫存前警報的價格確認；semi output−1.9%m/m +21.5%y/y; inventory+1.7%m/m +45.7%y/y；Korea Nov chip exports+264.9% | output−7.4%m/m; inventory/manuf +4.1%；共識 工業+1.7% vs−.2%（非semi共識）；修訂 全工業10月−2.1→−1.6 | 兩月semi−9.16%；2mo產量跌，領先3mo跌 | 工業、零售、投資弱；服務增；KOSPI−1.38%，夜盤已弱 |
| china_cycle | 出口新規仍待生效；中國CSP調整屬券商估計；Nov industrial profit+4.9% y/y；inventory+13%；受限AI加速器供應 | Oct+20.1%；共識 UNAVAILABLE；修訂 UNAVAILABLE | −15.2pp；近月利潤減速 | 傳統業與電子分化；上海前收+0.25%；本日未開 |
| japan_cycle | 日股小幅低開、日圓弱勢未加速；Nikkei約60727 vendor−0.05%；開60603附近來源差；BOJ1.5%；Nov IP+.2 | 60755.81、IP−1.4；共識 IP+1.2/1.3 consensus（來源差）；修訂 UNAVAILABLE | +0.2% MoM，低於預期；未現新政策 | 半導體設備/匯率；Nikkei跌幅小於韓 |
| taiwan_foreign_flow | 現貨買盤與期貨空單分歧，當日尚無新官方統計；12/29外資+224.44億；TX foreign net −101994；CBC33.025 | 12/28 +17.06億含鉅額；−98632；33.031；共識 N/A；修訂 scope差，不混用 | 期空增加3362口；連4買；4日買超、期空仍多 | 昨日832漲167跌73平；TX night38709−.947%；當日現貨未核驗 |
| energy_inflation | 四價格偏弱、EU庫存仍遠低季節平均；JKM20.455; TTF64.55; Brent Feb89.37, WTI Feb78.93; EU54.6%/618TWh | 20.665/66.748/90.15/79.89/54.7%；共識 API預估−.525m 實+8.5m；修訂 TTF vendor prior66.748 vs66.305異版 | −1.02/−3.29/−.87/−1.20%; gas−.1pp；EU deficit持續−17.3pp | 四價格同向，未達中度門檻；WTI亞洲78.72；美元持穩 |
| fx_funding_stress | 美元高位無新跳升；DXY106.77、USDJPY約162.7、EURUSD1.063、USDTWD收33.025 | DXY106.76 prior close、JPY162.63、TWD33.031；共識 N/A；修訂 無 | DXY近持平；多日美元強 | JPY/KRW承壓；TWD前收穩；金持平，HY未擴 |
| us_growth_momentum | 無新宏觀公布，經濟仍分化；GDP Q3 4.3%; real PCE Nov+.3%; GDPNow Q4 .8; home prices Oct−.6% | Q2 2.2%, PCE−.1%, private final5.8→5.5；共識 FHFA+.1；GDP第三估值同前；修訂 private final−.3pp | PCE+.4pp MoM差；Q3強Q4放緩 | 住房/服務弱、製造/消費支持；利率高位、股小跌 |
| us_inflation_momentum | 核心通膨較前溫和但年率高；PCE Nov +.1/.2% headline/core; 3.8/3.4% y/y | +.3/.3% m/m；共識 UNAVAILABLE本輪；修訂 7–10月更新 | −.2/−.1pp；單月放緩 | 能源/核心分離；Fed仍被預期續升 |
| labor_market_cooling | 本時段無新勞動發布；Nov payroll−6k; claims181k Dec17 latest verified | Oct revised+144k；共識 next claims185k expectation Dec31；修訂 Oct修訂；精確原值不可得 | −150k m/m差；單月波動 | Dallas service employment8.4vs.5反證；年末量薄、Fed hawkish |
| usd_liquidity | H4.1最近週均準備下降，無新日度異常；reserve avg2950.373bn, TGA900.374bn; SOFR4.22 | reserve−45.34bn; TGA+50.698bn；共識 N/A；修訂 UNAVAILABLE | −45.34bn/+50.698bn；季末波動 | HKMA窗口已還，無新續借；DXY高，HY相對平穩 |
| treasury_supply_stress | 標售需求偏弱前警報延續，無新標售；7Y44bn 4.985% cover2.30, dealer15.5%; 2/5Y2.47/2.26 | 7Y4.708%, cover2.43 dealer8.6%；共識 WI4.970–4.971, tail1.4–1.5bp；修訂 無 | yield+27.7bp vs prior; cover−.13；2/5/7Y三期限 | 長端供給壓力；10Y5.07，亞洲5.058 |
| credit_cycle | 最新公開高收益利差仍微收斂；HY OAS3.52% Dec28 | 3.53% previous；共識 N/A；修訂 12/29未更新 | −1bp；無明顯新信用惡化 | 企業信用尚未廣泛擴；股跌但信用未同步 |
| bank_credit_tightening | H8貸款增加與SLOOS緊縮並存；Dec16 bank credit20255.4bn, C&I+7.7bn; Oct small C&I/CRE/NDFI standards tighter | 20260.4bn; large firms unchanged；共識 N/A；修訂 UNAVAILABLE | aggregate−5bn while C&I+7.7bn；慢變 | 局部產業集中；沒有新銀行壓力 |
| global_trade_cycle | 新政策尚未生效、兩券商指中國出貨受限制；US Nov goods deficit162.7bn, exports210.9 imports373.6; Korea exports121.64bn+100.3% | 149.7bn/217.5/367.1；共識 Korea Dec +87.9% expectation；修訂 UNAVAILABLE | deficit+8.7%; Taiwan orders+79.4% y/y；地區產業量價分化 | 美中貿易、CSP；韓半導體跌 |
| taiwan_leading_cycle | 領先指標連2月降但外銷訂單仍強；NDC leading103.08−.18%, score39; Nov exports92.73bn+44.8%; orders130.976bn+79.4% | score40; orders123.820bn；共識 Nov MOEA forecast upper bound低實際（精確本輪未核）；修訂 UNAVAILABLE | orders+5.8% MoM；領先2mo弱、coincident連14mo升 | electronics/ICT主導；昨日台股+2.39% |

| 訊號 | 機制 | 跨資產 | 證據 | 反證 |
| --- | --- | --- | --- | --- |
| rates_shock | 期限供給與政策折現 | 美元強、信用未同步擴 | Treasury/FRED/Investing | 亞洲10Y回落約1bp，HY 3.52% 12/28 |
| fed_policy_tightening | 利率維持較高，提高折現及融資 | PCE核心降溫抵消 | Fed calendar/BEA/Reuters | 紀要未發布 |
| gold_treasury_divergence | 無息資產受高實質利率限制 | 美元106.77側向 | Reuters 12/30/Investing | 美元未加速，油降 |
| semiconductor_relative_weakness | 需求/估值下修、年底部位 | 韓股、MU、SOX；台股當日未核驗 | Investing/FN News/Shinhan/Hana | 12/29台半+1.88%、台指+2.39%；非全球廣泛信貸 |
| ai_fundamental_cycle | 訂單區域轉移，供應限制雙向 | WSTS/SEMI/台灣訂單強 | TSMC/Micron/Hana/Reuters | Hana 2027維持；北美吸收僅預測 |
| memory_cycle | 出貨延後、庫存調整、P/B倍數壓縮；非確認終端需求崩塌 | 韓股相對弱；TrendForce NAND−3–8%與此方向一致 | Shinhan公開摘要/Yonhap/EToday/News1；獨立Hana PDF | 兩券商維持買進；ASP +10/+7、+9/+11不變；Hana 2027不變 |
| asia_export_cycle | 量價分離，名目出口受ASP支撐 | 韓晶片、SK券商出貨下修 | 韓官方11月、Yonhap、Shinhan/Hana | 出口/設備投資年增強 |
| china_cycle | 中國外需/供應限制與消費放緩 | Shinhan/Hana同方向 | NBS/Hana/Shinhan | 電子利潤仍強，高端需求可能轉移 |
| japan_cycle | 弱日圓進口通膨、BOJ政策，設備鏈 | JPY近163，日股較穩 | METI/Reuters/Investing | 出口利潤匯率支撐 |
| taiwan_foreign_flow | 避險可能非單純看空 | TWD收穩、昨日OTC+4.11 | TWSE/TAIFEX/CBC/UDN | 現期時點不同；日盤成交未得 |
| energy_inflation | 供應緩衝偏薄，但現貨價格回落/需求因素 | 儲氣赤字與溫暖天氣、LNG補充反向 | GIE via GasAlpha/Investing/Reuters | LNG sendout 4231vs4036 GWh/d、API庫增；運價/受影響量不可得 |
| fx_funding_stress | 利差驅動非已證實美元荒 | SOFR4.22、HY3.52(12/28) | Reuters/FRED/CBC | 交叉貨幣基差、repo最新不可得 |
| us_growth_momentum | 增長韌性限制降息，住房受壓 | 信用無明顯廣幅惡化 | BEA/FHFA/Atlanta Fed | 非衰退確認 |
| us_inflation_momentum | 核心降溫改善折現，年率仍遠於2% | 油下跌、real yield高 | BEA/Fed | 非持續回到2% |
| labor_market_cooling | 就業降溫增長風險/政策抵消 | 高利率未因就業轉向 | BLS/Dallas Fed/calendar | claims未顯示急速惡化 |
| usd_liquidity | TGA吸收準備金 | SOFR/信用無確認 | Fed H4.1/FRED/HKMA | Wed point reserve+86.68bn |
| treasury_supply_stress | 期限溢酬估值壓力 | 信用未共振 | TreasuryDirect/WSJ | 短券需求改善、亞洲yield回落 |
| credit_cycle | 市場風險目前估值多於信貸 | SOFR4.22 | FRED/H8 | 利率高仍可拖累再融資 |
| bank_credit_tightening | 信貸標準限制小企業投入 | OAS未升 | Fed H8/SLOOS | 實際貸款仍增 |
| global_trade_cycle | 限制需求與供應，重配置 | 韓產量/台訂單相反 | Census/Korea/MOEA/Hana | 北美需求可吸收但未證實 |
| taiwan_leading_cycle | 量價/產業集中度警戒，AI訂單反證 | 韓庫存及CSP弱 vs 台訂單強 | NDC/MOEA/MOF | 實際新訂單仍增 |

| 訊號 | 台灣傳導及時間尺度 | 程度／信心 | 下一確認 | 失效條件 |
| --- | --- | --- | --- | --- |
| rates_shock | 即時 高久期電子估值 | 3/5；中 | 10Y實質、FOMC紀要、信用 | 收益率回落且信用穩定 |
| fed_policy_tightening | 即時 估值，數週 外需 | 3/5；高政策/中預期 | 12/31 03:00 Taipei FOMC minutes | 市場升息定價顯著撤回且通膨放緩 |
| gold_treasury_divergence | 即時 風險偏好間接 | 2/5；中 | 金與UST real同時大異動 | 正常負相關恢復 |
| semiconductor_relative_weakness | 即時 台記憶體及高估值晶片; 圖譜非全面 | 3/5；中高 | 台股半導體相對及外資、韓股收盤 | 晶片相對強度回穩、價格上修 |
| ai_fundamental_cycle | 1–3季 先進製程/封裝/伺服器外需 | 3/5；中 | TSMC 1/14、SKH 1/28、訂單轉換 | 北美訂單吸收及實際售罄 |
| memory_cycle | 即時 估值；數週–數月記憶體/模組庫存與毛利；1–3季北美吸收 | 4/5；中高（估計有據，實際未公布） | 公司Q4實績、1Q27合約、客戶CapEx、台股相對 | 出貨恢復、契約價及盈利上修 |
| asia_export_cycle | 數週–1–3季 台外需及競爭 | 4/5；中高 | 1/1 Korea December trade、出貨 | 產量庫存比反轉及新單確認 |
| china_cycle | 數週 外銷訂單及競爭 | 3/5；中 | 12/31 PMI、AI設備許可 | 訂單與盈利恢復 |
| japan_cycle | 即時套利；1–3季設備需求 | 3/5；中 | 日債、JPY干預、設備訂單 | Yen穩定與工業回升 |
| taiwan_foreign_flow | 即時 台指權值/匯率 | 3/5；中 | 收盤流量、期貨口數、匯率 | 期空收斂且價量改善 |
| energy_inflation | 即時 TWD能源成本；數週電力/塑化/航運/科技毛利 | 3/5；中 | EIA今日23:30、供應流/TTF | 庫存季節差收斂、價格不再加速 |
| fx_funding_stress | 即時 匯率/資金流；進口成本 | 3/5；中 | cross currency basis、美元/信用同步 | DXY回落且資金市場正常 |
| us_growth_momentum | 數週至季 台美外需 | 3/5；中高 | GDPNow Jan4/ISM Jan6 | 需求及就業廣泛回升 |
| us_inflation_momentum | 數週 折現/輸入成本 | 3/5；高 | 12月CPI 1/13，PCE 1/28 | 核心重新加速 |
| labor_market_cooling | 數週 台灣終端消費 | 2/5；中 | Dec31 claims; Jan8 payroll | 持續就業/工時回升 |
| usd_liquidity | 即時 金融條件與外資流 | 3/5；中 | repo SOFR-IORB、準備金、年末 | SOFR正常與TGA回落 |
| treasury_supply_stress | 即時 科技估值/融資 | 3/5；高 | Jan auctions，repo信用 | 標售cover與間接投標回升 |
| credit_cycle | 數週 企業融資/外資 | 2/5；中 | 12/29 OAS、IG/銀行 | 持續收斂 |
| bank_credit_tightening | 數月至季 台訂單/融資 | 2/5；中 | 下一H8、SLOOS | 標準鬆綁、貸款廣增 |
| global_trade_cycle | 數週–季 台供應鏈與外需 | 3/5；中 | Jan1規則與Korea export | 貿易限制抑或需求改善 |
| taiwan_leading_cycle | 數月至季 需求與估值 | 3/5；中 | 12/31 China PMI、1月台灣營收 | 領先與出口同步回升 |

## 結論（BOTTOM LINE）

> 研究完成，記憶體企業獲利預估及估值折價形成新的戰術警訊，Risk Light 維持 YELLOW。下一步看台灣早盤與收盤、公司實際出貨及合約價，以及北美是否吸收中國延後量；在證據未擴及信用與全球需求前，不宣告 Regime Shift。
<<<REPORT_END>>>
