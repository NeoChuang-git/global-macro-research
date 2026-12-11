<<<REPORT_BEGIN>>>
---
research_status: COMPLETE
report_type: MACRO_TAIWAN_EARLY_WARNING
run_id: MTW-20261211-2200-repo-passthrough
generated_at_taipei: 2026-12-11T22:04:11+08:00
coverage_start_taipei: 2026-12-11T21:00:00+08:00
coverage_end_taipei: 2026-12-11T22:00:00+08:00
report_name: Global Macro Early Warning
title: Global Macro Early Warning｜升息後首筆美元回購貼近政策利率，股市賣壓未擴散至隔夜融資
format_version: 2
trigger_status: TRIGGERED
risk_light: YELLOW
classification: TACTICAL
slug: repo-passthrough
---
# Global Macro Early Warning｜升息後首筆美元回購貼近政策利率，股市賣壓未擴散至隔夜融資

## 核心警報摘要（EXECUTIVE TAKE）

> 升息生效首日，美國隔夜回購利率（SOFR）隨政策基準上移，兩者利差由 +1 個基點收至零。這是對「股市賣壓已蔓延成美元融資緊縮」的直接反證，不表示資金更便宜，也不足以解除黃燈。

- **新證據是紐約聯準銀行次日公布的成交資料。** 回購與無擔保聯邦基金利率（EFFR）同日大致跟足政策升幅，未超額上衝。
- **成交量沒有縮水。** 較廣口徑回購量增加，極高價成交的利率尾端未相對準備金利率走高；但分布下端更低，不宜宣稱市場全面改善。
- **股期反彈與融資沒有急壓相容，不能證明因果。** 美股尚未開盤，科技估值（Valuation）及企業中長期信貸仍須獨立驗證。
- **台灣仍是股票資金流（Flow）與避險部位（Positioning）分歧。** 日盤外資現貨賣超，台指期外資淨空反而收窄；沒有可核驗的同步夜盤反轉。

## 訊號變化總覽（SIGNAL DELTA）

| 訊號 | 前值→目前 | 方向／Delta | 嚴重度 | 信心 | 跨資產確認 | 台灣關聯 |
|---|---|---|---|---|---|---|
| `usd_liquidity` | 12/9→12/10：SOFR–IORB +1→0bp；尾端 +9→+8bp | ↗ 改善：下修急性隔夜融資風險判斷，不代表降息 | 3/5 | 高：成交及基準；中：延續性 | EFFR、BGCR 同日；股期弱反彈；信用待補 | 即時降低美元融資連鎖風險；不撤估值及外資警戒 |

### Signal #1｜隔夜美元回購未超額反映升息
**Severity 3/5｜Confidence 中高｜TACTICAL｜Risk Light：YELLOW → YELLOW**

- **事實：** 紐約聯準銀行例行於美東約 08:00 公布 SOFR。本次公布的是 12/10 生效日的成交，並非 12/11 盤中的回購報價。
- **事實：** SOFR 從 3.91% 至 4.15%（↑24bp），準備金利率（IORB）從 3.90% 至 4.15%（↑25bp）；原始利率上升與政策調整後的利差收窄可同時成立。
- **廣度：** 廣義一般抵押品利率（BGCR）3.89%→4.13%；無擔保 EFFR 3.89%→4.14%。三者不同成交口徑，但 BGCR 是 SOFR 的部分來源，不計作兩個獨立確認指標。
- **預期／修正：** 政策調升 25bp 是已公告基準，並非回購市場共識；未取得可靠 SOFR 案前共識，首批資料無修正標記。
- **持續性：** 只有一個升息後有效日。過去數日相對政策基準約 +1bp，有助建立比較基準，不是升息後的連續證據。

#### 機制

股跌可能反映較高折現率、AI 專案融資疑慮或股票去槓桿。若已形成抵押美元短缺，應觀察到扣除政策基準後的回購利差、昂貴成交尾端及其他融資市場共同上升。本次中位利差未抬高，上尾也沒有超額上行；因此下調急性隔夜美元不足的邊際風險，而非推斷信用條件全面放鬆。

#### 市場定價

| 資金指標 | 12/9 | 12/10 | 政策調整後解讀 |
|---|---|---|---|
| SOFR 交易量 | 3.255 兆美元 | 3.303 兆美元 | ↑480 億美元（+1.47%）；交易量不等於借款需求或供給單獨變化 |
| SOFR 第99百分位 | 3.99% | 4.23% | 相對 IORB +9→+8bp |
| SOFR 第25／75百分位 | 3.89%／3.96% | 4.13%／4.21% | 中段跨度 7→8bp；不是整體分布收窄 |
| EFFR | 3.89% | 4.14% | 相對 IORB 均 −1bp；與 SOFR 差 2→1bp |
| BGCR | 3.89% | 4.13% | 相對 IORB −1→−2bp；成交量 1.345→1.341 兆美元 |

#### 反向證據

SOFR 第1百分位由 3.85% 至 3.95%，與第99百分位的差由 14bp 增至 28bp，擴大主要來自較低的下端，而非上端超額抽緊。這不排除抵押品、對手方或時段分層；未核得同日跨幣基差（Cross-currency Basis）、更新的非銀行長端信用或同步利率波動率（MOVE）。

#### 台灣傳導

美元回購市場沒有明顯急性惡化，有利於把日盤台股賣壓與美元隔夜短缺分開看。台灣企業仍面對較高的美元融資絕對成本；銀行報價、企業避險或美元債发行不必與隔夜回購同步。

#### 下一確認條件

看 12/11 有效日及月底的 SOFR、EFFR 與有擔保回購成交分布，依各自同日政策基準比較。若利差與高端尾部連續擴張，並得到跨幣基差或信用利差（Credit Spread）同向確認，則撤銷本輪「尚未蔓延」判斷。

## 為何重要（WHY IT MATTERS）

1. **數據／政策：** 先剔除已知的政策跳升，再判讀隔夜利率的新資訊。
2. **利率／流動性（Liquidity）：** 同日有擔保與無擔保市場未出現超額上行，降低對流動性失序的疑慮；殖利率（Yield）水準仍高。
3. **產業／資金流：** 科技股盤前回穩不是信用市場確認，也不把昨日的板塊落後歸因於單一政策消息。
4. **獲利／估值：** 折現率高企和 AI 專案籌資仍可能壓低估值（Valuation）；隔夜回購沒有替個別企業解決資本支出（CapEx）融資。
5. **台灣：** 比較外資現貨、期貨、台幣及美元債市場；不要從現貨賣超直接推算匯出或信用收縮。

## 總經與政策細節（MACRO / POLICY DETAIL）

| 家族 | 截止前可驗證觀察 | 判斷 | 待補證據 |
|---|---|---|---|
| 成長 | 美國 Q3 GDP 年化 +4.3%；英國 10 月 GDP 月增 0.0%，前 +0.2% | 短期外需不均，非本輪廣泛成長衝擊 | 美國零售、工業產出 |
| 通膨 | 美國 11 月 CPI 月 −0.1%、年 +3.7%；核心月 +0.2%、年 +2.9% | 能源壓低總體；住房仍上漲，核心不可被油價掩蓋 | 核心 PCE、同步通膨補償 |
| 就業 | 11 月非農 −6 千、10 月修訂 +144 千；初領 193 千、續領 166.1 萬 | 招聘偏弱、續領回落，尚非裁員與信用共振 | 下一就業與失業救濟組合 |
| Fed | 目標 4.00%–4.25%，2027 中位點陣 4.6%（前 4.1%） | 新的是傳導首筆，政策方向不是本輪新增 | OIS 調整、官員訊息 |
| 利率／期限溢酬（Term Premium） | 2Y／10Y／30Y 前收見下；盤前 10Y 曾至 4.87%、12:30Z 約 4.907% | 名目利率低於前收；未分離期限溢酬與政策預期 | 最新實質率、期限溢酬與長端同頻 |
| 流動性 | SOFR、EFFR、BGCR 首筆；準備金週值 3.043 兆美元，前 2.911 兆 | 財政部帳戶下降約 1,216 億美元是背景，不是 QE 或同日因果 | 明細尾端、常設回購用量、跨月 |
| 信用／銀行信貸 | 截止前 ICE/FRED 12/9 HY 365bp、IG 95bp；前日 360／95bp | 高收益先擴、投等未跟；10 月 SLOOS 的房地產與高風險貸款緊度是慢變量 | 12/10–11 信用、同頻 HYG/LQD |
| 財政／公債供給 | 30 年債得標 5.300% vs 5.441%，投標倍數 2.57 vs 2.36；參院尚未完成撥款法案 | 招標指標沒有共同走差；表定參院程序投票不是通過，更非簽署 | 發行前交易（WI）、票決與簽署 |
| 匯率／美元 | 美元自前一日高位回吐；EUR 約 1.082、JPY 約 161.1；台幣收 33.096 | 報價異步，不可視為區域美元缺口 | JPY／CNH／TWD 及跨幣基差 |
| 商品／通膨鏈 | 原油同日大跌後部分反彈；TTF 跌幅較小，歐洲儲量季節偏低 | 油價降低進口成本的條件性利好，不延伸成天然氣供給改善 | 到期結算、亞洲實體評估、運價 |
| 全球貿易／供應鏈（Supply Chain） | 台灣 11 月出口 +44.8% 年增低於調查 +52.55%；韓國前十日晶片實績仍強 | 金額、工作日與價格混合，無全域需求下滑證據 | 實體量、外銷訂單及管制生效文本 |
| 中國／亞洲／台灣 | 中國 11 月 CPI +0.6%、PPI +5.3%；同月新貸實績未核實。日本企業物價 +7.7%、台灣股票承壓 | 中國新增貸款 1,450 億元只是 Reuters 共識；日本匯率與價格可能放大區域波動 | 人行實際數據、BOJ、台灣夜盤與次日成交 |

## 跨資產確認（CROSS-ASSET CONFIRMATION）

| 市場 | 已知觀察 | 時鐘／辨識限制 | 核對結果 |
|---|---|---|---|
| 美國公債／實質殖利率（Real Yield） | 12/10 2Y 4.78%、10Y 4.93%、30Y 5.30%、實質10Y 2.80%；2s10s 15bp | 前日 4.78／4.92／5.31、實質2.81；盤前名目報價不與官方日值合併 | 未見同步上行式折現率新衝擊 |
| 美股／波動率 | 12/10 S&P 500 −2.91%、Nasdaq −3.03%、SOX −4.69%、VIX 26.23（前20.73） | 12/11 台北 22:00 尚未開始美股正規盤；13:23Z Nasdaq 期貨小升約 0.2%，大型股指期約平；MOVE 未核 | 反彈幅度小，非全面風險反轉 |
| 美元／日圓／歐元／台幣 | 美元指數前收約105.70；早盤回到約105.1；EUR/USD回升、USD/JPY仍在161附近；台幣前33.008→33.096 | 兩個海外市場截點與台幣收盤時間不同 | 台幣較弱，不等於全球美元資金枯竭 |
| 黃金 | 09:37Z 現貨約3,722.36美元／盎司，+1.1%；盤前黃金期貨亦曾小升 | 期貨與現貨分列、時間窗不同 | 早盤金債背離部分收斂；信心中低 |
| 亞洲現貨 | Nikkei −3.76%、KOSPI −5.36%、上證約 −0.65%；港股科技相對韌性 | 假設以各地最後可核資料為準，不混用同步報價 | 風險賣壓跨區域，但幅度與板塊不一 |
| 台灣 | TAIEX 36,814.39、−5.31%；櫃買 −6.31%、電子約 −5.74% vs 金融 −2.85%；近月日盤收36,554，日結算36,522 | 近月收盤與日結算是不同欄位；夜盤即時價／廣度、同期 ADR 未核得 | 外資現貨弱、淨空未擴大；不是新同步融資訊號 |

### 能源通膨（ENERGY5）

| 核心輸入 | 當前／可得性 | 前值 | 1D／5D／7D | 20D 與季節性 | 資料時鐘 |
|---|---|---|---|---|---|
| `lng_jkm` | 新評估 UNAVAILABLE；最近期貨代理 26.62 USD/MMBtu | 同代理 26.54 | +0.30%／UNAVAILABLE／約 −1.33%（12/3 26.98 至 12/10） | 精確20D、z分數、同季基準 UNAVAILABLE；代理月變動 −7.13% 非20個交易日 | 12/10 22:20Z 延遲代理，不是新現貨，也不是即時成交 |
| `gas_ttf` | 75.150 EUR/MWh，ICE C1 延遲頁日列 | 78.225 | −3.93%／−6.30%／−6.30%（12/4） | 同一未換月20D高低／percentile未驗；可核日內低74.520，仍高於12/7低74.120 | 12/11延遲截面；時區未核，不用可能在截止後的頁頭時間 |
| `oil_brent` | 85.50 USD/bbl，前月盤中 | 90.18 結算 | −5.19%／−6.69%／−6.69%（12/4 91.63） | 同合約20D高低、percentile與季節均值未核 | 12/11 13:13Z WSJ報導口徑，非結算；Reuters 12:25Z 為84.87 |
| `oil_wti` | 77.91 USD/bbl，前月盤中 | 81.91 結算 | −4.88%／−6.30%／−6.30%（12/4 83.15） | 同合約20D高低、percentile與季節均值未核 | 12/11 13:13Z WSJ報導口徑，非結算；Reuters 12:25Z 為77.29 |
| `eu_gas_storage` | 58.3%（AGSI+衍生，10日氣日） | 前觀察58.85% | 約−0.55pp／UNAVAILABLE／約−4.24pp（12/3 62.54%；跨擷取） | 12/9同日五年差約−20.2pp；近日期維持季節性壓力。精確20D及當日歷史分位未核 | 日頻氣日；GIE小工具與次日發布不同，不當即時 |

5D 採前一週同工作日的盤中對前收比較，並未將時間序列偽作同一固定合約完整近月。油價早些時候均越過單日材料門檻，WTI 後收回門檻內；無 8% 單日極端、無 10% 五日跌幅，也沒有新的氣價極端對應。歐洲儲量大幅低於季節基準是累積壓力，不是本輪新失速。

## 證據與反向證據（EVIDENCE VS COUNTER-EVIDENCE）

- **支持：** 紐約聯準銀行同一生效日的有擔保與無擔保成交，配合聯準會公告的 IORB 校正，是最直接的制度與價格證據；不能把同一發布者的不同指標當成完全獨立資料機構。
- **獨立市場對照：** WSJ、Reuters 的股指期市場截面及美元回吐方向，與系統性急性美元短缺不相稱；其作用是反證檢查，不是回購市場因果驗證。
- **反向：** 最新信用市場落後；昨日股票跌勢集中於科技卻波及多板塊。AI 專案借款成本、庫存（Inventory）及訂單（Order）並未由隔夜正常成交得到解答。
- **能源反證：** IEA 冬季與 2027 供給修訂、歐洲低庫存與 EIA 美國油品累庫屬不同口徑。價格下跌可含需求預期轉弱、風險溢價減少及年末深度不足。未確認新的可量化供給恢復、同步運價或近遠月結構扭轉，不把航運消息等同流量變動。

## 台灣傳導（TAIWAN TRANSMISSION）

| 通道 | 機制 | 視野 | 下一驗證 |
|---|---|---|---|
| 估值（Valuation） | 系統性隔夜溢價未增加；美國較高實質率和科技風險溢價仍壓估值 | 即時 | SOX、台灣電子、ADR與美債同頻 |
| 外需 | 11 月台積電營收（Revenue）5,619 億元，月 −4.3%、年 +63.5%；台灣出口低於預期但仍強 | 1–3季 | 外銷訂單（Export Orders）、出貨量、前瞻指引（Guidance） |
| 金融條件 | 外資現貨賣超501.88億元（前82.98億元），外資大台淨空96,653口（前100,001口） | 即時至數週 | 兩者不同市場、不能推同一對手；追蹤夜盤與企業美元價差 |
| 匯率 | 台幣較前贬約0.27%，可能抵銷部分美元計價能源跌幅；美元融資成本仍高 | 即時至數週 | TWD、進口計價、期限與避險成本 |
| 日本／中國放大器 | 日圓波動推動區域資金重配；中國新增貸款實績若偏弱，才有較強需求反證 | 數週至1–3季 | BOJ、PBOC實績及區域訂單 |

## 產業／股票敏感度（INDUSTRY / EQUITY SENSITIVITY）

| 產業 | 先反映什麼 | 尚缺基本面證據 | 核對時點 |
|---|---|---|---|
| 晶圓代工／先進封裝 | 折現率、ADR與現貨溢價；費半跌幅大於Nasdaq | 台積電季度毛利率（Gross Margin）、CapEx與AI先進封裝訂單 | 美股現貨與下次財報 |
| 記憶體／伺服器 | 報價與估值反應不等；高價DRAM現貨近期小跌，韓國晶片出口近十日強 | HBM／DRAM／NAND長約、終端出貨及庫存 | 幾週至下一季 |
| 雲端及電力供應鏈 | 美元成本與可交付容量是兩道門檻 | 已簽採購、負債期限、實際開工與現金回收 | 數週至1–3季 |
| 石化／航運／高用電製造 | 油跌有條件減輕原料與燃料成本；LNG及台幣走勢可抵銷 | 進口合約、航運運價、電價政策、各公司轉嫁能力 | 數週至數月 |

## 市場週期 vs 基本面週期

**市場週期（Market Cycle）：** 台股及亞洲現貨的拋售與美國科技前一交易日落後是已發生的價格動作；美股期貨收窄反彈和隔夜資金市場有序，不是廣度或股價底部已確認。台積電現貨及 ADR 在不同交易地點和除息口徑下的變動，不據此算作新增同時價差。

**基本面週期（Fundamental Cycle）：** WSTS、SEMI 及韓國名目出口仍提供產業需求反證；台積電 11 月及聯發科月營收也未直接指向結構性轉弱。WSTS 的平滑銷售、設備交付、晶片出口金額與個別公司前瞻指引不能互換，仍需比對庫存、出貨量及資本支出兑现。

## 分類與風險燈號變化（CLASSIFICATION & RISK LIGHT DELTA）

**分類：TACTICAL。風險燈號：YELLOW → YELLOW。** 真正的增量是本輪取得的政策生效首日成交，推翻隔夜利率原始上升即代表超額壓力的讀法。只有一天，其他信貸尚未齊，未確認兩項獨立市場指標同步惡化，也未確認跨家族、持續的改善。

## 情境矩陣（SCENARIO MATRIX）

| 情境 | 驗證條件 | 台灣反應重點 | 判斷 |
|---|---|---|---|
| 隔夜平穩、估值壓力延續 | 兩類隔夜利差平穩，SOX或電子仍落後 | 用個別公司獲利與訂單區分風險 | 原判斷維持 |
| 融資壓力蔓延 | SOFR–IORB與上尾多日擴大，HY/OAS或美元基差同期走差 | 台幣、離岸籌資及融資依賴企業需重估 | 重新評估升級，不單用股跌 |
| 市場修復擴散 | 美股現貨、信用與台灣夜盤／台幣跟隨，且資金正常 | 估值修復先於實質訂單，持續查證 | 可確認改善，但非既定結果 |

## 下一確認條件（NEXT CONFIRMATION）

> 下一輪以「同一有效日、同一政策基準」校正隔夜利差，再看美股現貨和信用；若只是股票反彈或油價下跌，不以此取代資金市場驗證。

1. 美股正規盤確認費半相對Nasdaq、VIX及實質殖利率；開盤波動先與昨日收盤及本日盤前分列。
2. 取得更新ICE HY/IG利差、紐約聯準銀行隔夜利率/尾端及常設工具用量，觀察是否形成獨立一致的美元資金壓力。
3. 台指期夜盤、台積電ADR、台灣下一筆外資及台幣，依時間／除息口徑對照；另追蹤油收盤、亞洲氣價新評估及AGSI+。

## SOURCE AUDIT

| 來源 | 原始時間／角色 | 已使用 | 限制 |
|---|---|---|---|
| [NY Fed SOFR](https://markets.newyorkfed.org/api/rates/secured/sofr/last/5.json)、[BGCR](https://markets.newyorkfed.org/api/rates/secured/bgcr/last/5.json)、[EFFR](https://markets.newyorkfed.org/api/rates/unsecured/effr/last/5.json) | 12/10有效日；12/11次晨發布 | 利率、分布與量 | TGCR原始端點未讀；OBFR最新可證仍12/9 |
| [Fed實施公告](https://www.federalreserve.gov/newsevents/pressreleases/monetary20261209a1.htm)、[H.4.1](https://www.federalreserve.gov/releases/h41/current/)、[SLOOS](https://www.federalreserve.gov/data/sloos/sloos-202610.htm) | 決議12/9、週表12/10、季度調查 | 校正政策與準備金；銀行授信 | 公布週值不等當日餘額 |
| [美財政部](https://home.treasury.gov/resource-center/data-chart-center/interest-rates/TextView?data=yield)、[標售結果](https://www.treasurydirect.gov/auctions/auction-results/)、[參院議程](https://www.dailypress.senate.gov/?gsid=479a2fa3-e553-4660-a25d-a2e252b9bf79) | 12/10日值及招標、12/11表定 | 名目/財政，交叉核官方時鐘 | WI、同步實質殖利率未核 |
| [ICE/HY](https://fred.stlouisfed.org/series/BAMLH0A0HYM2)、[ICE/IG](https://fred.stlouisfed.org/series/BAMLC0A0CM)、[SOX](https://indexes.nasdaq.com/Index/Overview/SOX)、[Cboe](https://www.cboe.com/tradable-products/vix/vix-historical-data) | 指數各自截止日 | 信用與股票風險 | OAS 最新可讀12/9；MOVE不可得 |
| [WSJ期貨](https://www.wsj.com/finance/stocks/nasdaq-futures-down-as-stock-market-selloff-set-to-continue-4929e23b)、[Reuters全球市場](https://www.reuters.com/world/china/global-markets-wrapup-1-2026-12-11/)、[Barron's盤前](https://www.barrons.com/articles/s-p-500-futures-up-in-premarket-trading-healthequity-maase-lead-000dd798) | 13:23Z／分時／12:30Z | 盤前、亞洲現貨與美債 | 非美股現貨、避免因果倒推 |
| [WSJ原油](https://www.wsj.com/business/energy-oil/oil-tumbles-amid-broader-risk-off-mood-supply-outlook-5d2fd3b0)、[Reuters原油](https://www.reuters.com/world/middle-east/oil-falls-after-us-house-vote-curb-iran-war-netanyahu-ouster-2026-12-11/)、[IEA](https://www.iea.org/reports/oil-market-report-december-2026)、[EIA](https://www.eia.gov/outlooks/steo/report/global_oil.php) | 13:13Z／12:25Z／月度 | 期貨、供需與庫存分拆 | 盤中非結算；Reuters 本次全文讀取未成功，時間按可核摘要 |
| [GIE](https://www.gie.eu/)、[QHSEnergy](https://qhsenergy.com/data/)、[TTF](https://www.investing.com/commodities/ice-dutch-ttf-gas-c1-futures-historical-data)、[JKM代理](https://beyondex.asia/price/jkm-lng-platts) | EU氣日／延遲／12/10期貨 | ENERGY5 標記來源與新鮮度 | 延遲、口徑與換月限制；不足欄位保留 |
| [BLS](https://www.bls.gov/news.release/cpi.htm)、[DOL](https://www.dol.gov/ui/data.pdf)、[ONS](https://www.ons.gov.uk/economy/grossdomesticproductgdp/bulletins/gdpmonthlyestimateuk/october2026/pdf)、[Reuters 中國貸款](https://www.reuters.com/markets/asia/chinas-new-bank-lending-likely-returned-growth-november-demands-remain-weak-2026-12-09/) | 11月／12月週值／10月／調查 | 宏觀背景與共識 | 貸款共識不可當實際值 |
| [TAIFEX外資](https://www.taifex.com.tw/cht/3/futContractsDate)、[CBC](https://www.cbc.gov.tw/tw/lp-645-1.html)、[經濟日報外資](https://money.udn.com/money/story/5607/9934564?from=edn_hottestlist_rank)、[CNA期指](https://www.cna.com.tw/news/afe/202612110131.aspx) | 台灣日盤 | 部位、匯價、期指收盤 | 現貨外資取可追來源交叉核，不聲稱已直接讀得交易所原始明細 |
| [台積電](https://pr.tsmc.com/english/news/3361)、[聯發科](https://www.mediatek.com/investor-relations/financial-information#monthly-reports)、[SEMI](https://www.semi.org/en/semi-press-release/global-semiconductor-equipment-billings-increased-45-percent-year-over-year-in-q3-2026-semi-reports)、[WSTS/SIA](https://www.semiconductors.org/global-semiconductor-sales-increase-5-9-month-to-month-in-october/)、[Yonhap韓國海關](https://en.yna.co.kr/view/AEN20261211002251320?section=k-biz%2Findex) | 當期公司公告與產業發布 | 基本面與台灣反證 | 技術週期不能由單日股價翻正或下跌推斷 |

## 結論（BOTTOM LINE）

**先排除一種錯誤診斷：隔夜利率上升並不等於本輪美元短缺。** 政策基準校正後，首批成交沒有顯示超額上衝。黃燈仍由股票估值、未確認的信用傳導與台灣現貨賣壓支持；待現貨和信用證據補齊，不提前宣告風險反轉。
<<<REPORT_END>>>
