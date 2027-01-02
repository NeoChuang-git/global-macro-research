<<<REPORT_BEGIN>>>
---
research_status: COMPLETE
report_type: MACRO_TAIWAN_EARLY_WARNING
run_id: MTW-20270102-0900-middle-east-energy-risk
generated_at_taipei: 2027-01-02T09:07:51+08:00
coverage_start_taipei: 2027-01-02T08:00:00+08:00
coverage_end_taipei: 2027-01-02T09:00:00+08:00
report_name: Global Macro Early Warning
title: Global Macro Early Warning｜中東戰事復燃，能源供給風險重新定價待確認
format_version: 2
trigger_status: TRIGGERED
risk_light: YELLOW
classification: TACTICAL
slug: middle-east-energy-risk
---
# Global Macro Early Warning｜中東戰事復燃，能源供給風險重新定價待確認

## 核心警報摘要（EXECUTIVE TAKE）

> 美以與伊朗衝突重新擴大，已由預期轉為多源確認的事件。新增的風險是能源供給復甦可能逆轉，並透過進口成本、通膨預期、聯準會政策與台灣科技股估值（Valuation）形成第二輪壓力；目前尚未證實新的實際供給損失或事件後跨資產定價，風險燈號維持 YELLOW。

- Reuters 與 AP 均確認事態已發生，不再只是外交撤離或市場傳聞；然而海灣原油與液化天然氣的新增減量仍未知。
- 12/31 Brent 同月結算漲 7.13%、WTI 漲 5.91%，已顯示對供應風險敏感。元旦休市，不能將這些舊結算價當事件後的漲幅。
- 歐洲庫存（Inventory）僅 54.27%，季節性緩衝偏低；天然氣月度價格仍明顯低於 12 月初，需求與美國庫存構成反向證據。
- 台灣 AI 訂單（Order）仍強，但一般記憶體價格轉弱。短期先看長債、美元及能源價格的同步反應，而非直接下修整個半導體基本面。

## 訊號變化總覽（SIGNAL DELTA）

| 訊號 | 前值→目前 | 方向／Delta | 嚴重度 | 信心 | 跨資產確認 | 台灣關聯 |
|---|---|---|---|---|---|---|
| energy_inflation | 可能升級→已確認戰事復燃 | ↘ 惡化：供給風險增加 | 4/5 | 事件高、供給中、定價低 | 既有油、利率壓力；事件後待查 | LNG／電力與估值 |
| us_inflation_momentum | 核心月增0.3→0.2% | ↗ 改善：核心月增；年增仍黏 | 3/5 | 中高 | BE反向上升 | 折現率 |
| rates_shock | 10Y 5.06→5.21%（12/31） | ↘ 既有折現率壓力 | 3/5 | 高／新定價低 | MOVE、USD、Nasdaq | AI估值 |
| asia_export_cycle | 韓出口121.7→141.3bn USD | ↗ 改善：外需 | 2/5 | 高，量價中 | 台灣訂單支持 | 外需 |
| memory_cycle | DDR5 51→46 USD／NAND 28.17→24.25 USD | ↘ 已知反轉 | 3/5 | 高於價格、傳導中 | AI需求反證 | 一般記憶體 |

本輪僅第一列具新增 material delta，其餘屬既有交叉確認或反向證據，非重複觸發。

### Signal #1｜中東能源供給尾部風險上升（energy_inflation）

**Severity 4/5｜Confidence 中（事件高）｜TACTICAL｜Risk Light：YELLOW → YELLOW**

- **FACT：** Reuters、AP 分別報導並引述官方公開聲明確認新一輪衝突。此前只有威脅、外交措施與可能性，現在事件已被確認。
- **FACT：** WSJ 引述 Kpler，至年底中東經荷姆茲及替代航線的原油裝運量約恢復至戰前 80%；不是本輪事件後流量。Petronet 的既有卡達訂量縮減，亦不是此次新增損失。
- **MARKET EXPECTATION：** 油市已對可能的衝突反應，前一個交易日同月 Brent/WTI 都超過日漲 5% 候選門檻。新事件後交易所仍在假日休市。
- **INFERENCE：** 若供應再減、運保費再升，能源成本將推高 headline inflation，強化政策與估值壓力。目前量化新增減量為 UNAVAILABLE，不能直接升級燈號。
- **反證：** 油氣價格仍低於 20 個交易日前；美國原油、天然氣庫存高，日需求、季節性及替代供應可以吸收一部分衝擊。
- **觀測限制：** 同一新聞會隨更新改標題或內容，所列時間為資訊發布／讀取時間，並非事件發生時間；未將社群、無監管週末價格或假日不動報價當成正式期貨市場交易。

#### 機制

能源風險增加不等於實際減產。先觀察航運與供應商提單、裝船、出口量，再觀察現貨與期限結構是否同向緊張；若價格僅包含地緣溢價，隨供給確認可快速回吐。

#### 市場定價

**五項強制能源輸入（ENERGY5）**：以下四價格為 2026/12/31 最近可比較交易日或每日 assessment proxy，並非 1/2 每小時即時成交。JKM 日期列 1/1 值未變且為假日 placeholder，不列交易樣本；TTF 前月亦無新結算。Brent 12/31 為三月合約，昨日同月基準 84.32；連續近月 87.03 為不同交割月，不能當可比的 1D。

| Core input | 現值／單位 | 前比較值 | 1D | 5D | 7日曆日 | 20D |
|---|---:|---:|---:|---:|---:|---:|
| lng_jkm | 20.585 USD/MMBtu | 20.300 | +1.40% | -1.67% | -0.75% | -25.00% |
| gas_ttf | 66.649 EUR/MWh | 63.907 | +4.29% | +0.22% | +4.40% | -23.85% |
| oil_brent | 90.33 USD/bbl | 84.32 同月 | +7.13% | +2.13% | +2.39% | -5.24% |
| oil_wti | 80.87 USD/bbl | 76.36 | +5.91% | -0.52% | -0.07% | -7.04% |
| eu_gas_storage | 54.27%（614.52 TWh） | 54.44%（同標示日舊發布） | -0.17pp 修訂非1D | 約-0.51pp proxy | 約-0.52pp proxy | UNAVAILABLE |

| Core input | 前20日高／低 | Pctl／z（20個日收值） | 來源日期及新鮮度 | 可得性 |
|---|---|---|---|---|
| lng_jkm | 27.445／20.255 | 15%／-1.06 | 12/31每日評估代理；精確評估時刻不可得 | AVAILABLE_PROXY |
| gas_ttf | 87.900／63.100 | 20%／-0.88 | 12/31近月日資料；假日無新結算 | AVAILABLE_PROXY |
| oil_brent | 96.55／82.61 | 70%／+0.33 | 12/31三月結算，Reuters/CME互核 | AVAILABLE |
| oil_wti | 88.09／75.57 | 40%／+0.02 | 12/31二月結算，Reuters互核 | AVAILABLE |
| eu_gas_storage | UNAVAILABLE | UNAVAILABLE | GIE 1/1 06:00（頁面標示CEST）；GasAlpha建頁1/1 23:31 UTC | AVAILABLE；時間口徑待核 |

計算說明：5D、20D 用日期序列排除假日（5D 12/23、20D 12/2）；7日曆日起點12/24。20D high/low 取當日前20個有效日 OHLC 極值，百分位以該20日收值經驗分布，z 為母體標準差。連續近月含換月差（尤其 JKM 12/16、Brent 12/31）；5D/20D／z與歷史高低僅作 proxy，不視為同月交易收益。四價格的同季五年歷史樣本未取得，UNAVAILABLE。Brent 1D 另由 Reuters/CME 核對同月，與連續近月表的 +3.79% 不同。

庫存：GasAlpha 的1/1 gas day 報54.3%／615 TWh、每日減1.0 TWh；與官方 GIE 顯示時間標籤不完全相同，二者同源不得當獨立證據。GasAlpha 同季五年平均約71.4%，差 -17.1pp，12/25 54.79% 與 12/27 約620.25 TWh 換算的比較只作路徑近似。20D 高低、精確同口徑1D及 z 值未取得。

| 候選門檻 | 本次核對 | 判定 |
|---|---|---|
| A LNG/GAS | JKM、TTF 1D均<8%；5D均<15% | 未達 |
| B OIL | Brent、WTI同月日變動≥5%；未達8% | 歷史 MATERIAL，非本輪新成交 |
| C BREADTH | 兩油同向且均達3%、庫存偏低；BE既有上升 | 12/31確認；事件後待驗 |
| D BREAKOUT | 四品種未破前20日高點 | 未達 |
| E EU STORAGE | 同季差 -17.1pp，遠低於-5pp；7D相對正常路徑惡化≥3pp未證實 | 既有壓力，不是新增惡化 |
| F SUPPLY | 已確認衝突復燃；新增裝運減量、受影響設施產能及實現流量未核得 | MATERIAL事件；不單獨升燈 |

#### 反向證據

美國 EIA 截至 12/25 天然氣庫存 3,576 Bcf，低於前週 3,655，但高於五年均值 3,316 Bcf；近期原油庫存增加約496萬桶，蒸餾油亦增加。這反映物理緩衝仍存在，無法確保全球 LNG 可替代。

JOGMEC 12月資料顯示東北亞需求相對弱、庫存充足，卡達供應曾部分恢復；資料截至12月22日前後，不是新事件後證明。Brent 近遠月資料顯示逆價差，尚未獲得新事件後的運費、保費或期限結構，不得以舊逆價差推算新增損失。

#### 台灣傳導

台灣能源署資料顯示天然氣約 99% 需進口，2027 年法定安全存量要求14天，這是最低規範，不等於今日實際庫存。卡達、澳洲與美國來源具有不同運輸風險；若進口 LNG 成本重新上漲，將同時影響發電成本、電力密集產業及外匯需求。

#### 下一確認條件

> 先查原油/LNG實際裝運、航道可用性及供應商公告，再等正常市場報價，確認 JKM/TTF、Brent/WTI、通膨預期及美元／利率至少兩類獨立指標同向走弱。未獲得這些證據前，僅為戰術性風險，不是新一輪全球供給中斷已成事實。

## 為何重要（WHY IT MATTERS）

1. **Data / Policy：** 戰事由風險情境變為確認事件，可能提高能源物流的風險溢價，但供給實際流量仍未知。
2. **Rates / FX / Credit / Liquidity：** 能源漲價若傳到通膨預期（Breakeven Inflation）與 Fed 市場定價（Market Pricing），實質殖利率（Real Yield）及美元可能維持偏高。
3. **Sector / Flows：** 高久期科技及能源進口國可能承壓，外資資金流（Flow）與避險需求可能變動。
4. **Earnings / Valuation：** 電力、物流與原料成本可能壓縮毛利率（Gross Margin）；若能轉嫁成本或訂單強，盈利衝擊可低於估值衝擊。
5. **Taiwan：** 先看台幣、期現貨與日韓股市，再看科技製造及外銷訂單（Export Orders）是否出現數週以上的實質下滑。

## 總經與政策細節（MACRO / POLICY DETAIL）

**美國成長與通膨（FACT）：** Q3 GDP 年化4.3%，但 Atlanta Fed Q4 GDPNow 0.8%（12/23，先前1.5%）；11月核心 PCE 月增降至0.2%，年增3.4%。初領失業救濟18.8萬，較前週18.2萬增加，仍未呈現大規模勞動市場崩壞。

**Fed（FACT vs EXPECTATION）：** 12/9 將利率調至4–4.25%，12/30紀要支持後續緊縮，2027 SEP 4.6%（先前4.1%）。市場對1月升息的高概率為事件前估計（約85–87%，非官方概率）；目前沒有新的可核驗期貨定價。

**方向分拆：** 核心月增放緩屬去通膨因素，↗ 改善；新能源供應風險屬 headline re-inflation，↘ 惡化。兩條傳導不可相互覆蓋。若油氣持續上行而實質殖利率及BE同升，估值風險較單獨核心通膨降溫更迫切。

**信用與資金（FACT）：** 12/31 Fed H.4.1顯示週平均準備金上升，但截至12/30單點下降約518億美元。年末SRF取用205億美元，低於11月底約420億，SOFR 4.20%。信用利差（Credit Spread）最新12/30，HY 3.56%（前3.51%）、IG 0.96%未變。

**財政（FACT）：** 美國2、5、7年期標售投標倍數均偏弱；7年期尾差約1.4bp，不能僅以此判定流動性危機。沙國2027借款需求SAR253bn（原始計畫217bn；2026實際/修訂297bn）、包含191bn預算赤字及62bn本金到期。現時尚無新增發債壓力的跨市場驗證。

**政策／供應鏈（FACT）：** S.6088官方 GovInfo 仍為ENR，最後行動12/22；新聞推測即將成法，正式生效、執行範圍及中國反制並未核實。精煉銅15%關稅已知於1/1實施，不另作本輪新增訊號。

## 跨資產確認（CROSS-ASSET CONFIRMATION）

下表以最近正式可用交易日（美台多為12/31、印度1/1）為準。假日行情或無獨立來源的週末價格不列成交確認。

| 資產／觀測 | 最近有效值 | 前值／變化 | 解讀 |
|---|---|---|---|
| UST 2Y／10Y／30Y | 4.98／5.21／5.59% | +15／+15／+12bp | 既有政策與折現率壓力 |
| Real 5Y／10Y／30Y | 2.82／3.01／3.40% | 10Y +11bp | 不是單純通膨預期 |
| 2s10s／10s30s | +23／+38bp | 前+23／+41 | 無新曲線急劇陡化 |
| 10Y breakeven | 2.20% | 2.16% +4bp | 能源通膨預期 |
| DXY／JPY／EUR | 107.45–50／162.55–75／1.0544 | DXY約+0.4% | 薄量、日圓日期口徑不一 |
| USD/TWD | 33.088 | 33.050 | 台幣貶約0.11%，12/31 |
| Gold futures | 3,588.90 | 約+1.56% | 與殖利率同升，可能避險 |
| VIX／MOVE | 17.69／100.29 | 16.82／88.64 | 波動上升，非事件後定價 |
| S&P／Nasdaq／SOX | 7265.61／24493.17／9339.92 | -0.90／-0.96／-1.60% | 半導體相對弱 |
| HY／IG OAS | 3.56／0.96%（12/30） | +5bp／0 | 12/31未取得、非新信用危機 |
| HYG／LQD | 75.58／101.57 | -0.66／-1.07% | 久期與信用共同影響 |
| 亞洲 | KOSPI 5177.8、Nikkei 61060.46、上海3610.97、恒生22773.48 | -1.16、+0.50、+0.76、+0.22% | 日期不同，未反映新事件 |
| 印度1/1 | Nifty25275.50、INR93.55、VIX約13.3 | -0.14%、前93.46、VIX較低 | 輕度弱勢，非廣泛恐慌 |

**台灣市場：**

| 指標 | 最新 | 比較 | 意義 |
|---|---|---|---|
| TAIEX | 38835.27 | -240.64/-0.62% | 封關日 |
| 上漲／下跌／持平 | 554／412／96 | 廣度正 | 集中股壓力大於全面賣壓 |
| 外資（現貨） | -214.71億 NTD | -164.41億 | 連二日賣超 |
| 外資期貨淨部位（Positioning） | -102,910口 | -104,552 | 減空1,642口，反證 |
| 台半／電子／櫃買 | -0.92/-0.61/+0.75% | SOX -1.60% | 非同步市場 |
| TSM ADR／台股 | 339.09 USD／2150 NTD | -0.67/-1.15% | 非同步折算溢價約4.37% |
| 台指夜盤 | 38366 | -509（-1.31%） | 1/4交易日歸屬，事件前 |
| 產業相對強度 | 電纜+3.27%、塑膠-5.28%、航運+1.07%、金融-0.96% | 12/31 | 成本／部位分化，非單股因果 |

## 證據與反向證據（EVIDENCE VS COUNTER-EVIDENCE）

| 證據 | 支持方向 | 反向證據／缺口 | 判定 |
|---|---|---|---|
| Reuters、AP確認衝突復燃 | 供應風險重新升高 | 新增供給損失無可核實量 | 事件高信心 |
| WSJ/Kpler：年底原油流量約戰前80% | 復甦可能逆轉 | 戰前基準與最新實現流量不同 | 情境風險 |
| Petronet 年量7.5→5 Mt | 卡達既有供給壓力 | 非本輪新增損失；Qatar已部分恢復 | 既有結構脆弱性 |
| GIE低庫存 | 放大冬季天然氣壓力 | 近期提取較早冬緩和；同日修訂 | 風險存量 |
| 油氣同向、BE與實質殖利率上升 | 年末已定價部分風險 | 事件後市場關閉；20D仍負 | 歷史確認 |
| 美EIA庫存、JOGMEC需求 | 緩衝供給與季節性衝擊 | LNG搬運、替代能力不完全 | 反證有效 |
| 韓出口與台灣訂單強 | 緩衝盈利衝擊 | 成長集中，記憶體價格分化 | 非全面需求崩壞 |

**供給量級：** Petronet 已公告卡達年度合約量減250萬噸（約原合約33.3%、卡達77 Mt既有年產能的3.25%）；至12/31尚未接到1月裝運安排。這是既有預告與已披露合同風險，不代表此次新增損失。新一輪實際受影響的產能、原油／LNG流量、持續時間與運保費均 UNAVAILABLE。

## 台灣傳導（TAIWAN TRANSMISSION）

| 傳導 | Horizon | 機制與重點 |
|---|---|---|
| 估值（Valuation） | 即時 | 利率及風險溢價推高折現率；追蹤SOX及ADR相對台股 |
| 外需 | 數週至1–3季 | 亞洲與美國能源進口成本若壓抑需求，台灣訂單可能延後 |
| 金融條件／流動性（Liquidity） | 即時／數週 | USD與波動同步上升時才加強外資流出判斷 |
| 匯率 | 即時／數週 | 美元偏強、TWD若再弱，能源進口以NTD計價成本上升 |
| 日本／中國放大器 | 數週至數月 | JPY與輸入成本；中國PMI收縮及出口管制的不確定性 |
| LNG／電力與輸入性通膨 | 數週至1–3季 | 實際採購、合約價格、費率調整與政策補貼決定傳遞程度 |

台灣11月出口92.73bn USD（+44.8% yoy），外銷訂單130.976bn（+79.4%）；領先指標103.08，月減0.18%且連兩月下降。PMI 58.6（62.5→58.6）與新訂單56.6（63.2→56.6）顯示增速放慢，不是外銷已衰退。

## 產業／股票敏感度（INDUSTRY / EQUITY SENSITIVITY）

| 產業 | 敏感因子 | 反向因素／證據界線 |
|---|---|---|
| 半導體製造、先進封裝 | 電力、實質利率、美元 | 長期合約、定價力；須公司毛利率與前瞻指引確認 |
| 伺服器ODM、AI供應鏈 | 資本支出（CapEx）、運輸與交期 | AI訂單仍強；不推定客戶取消 |
| 一般記憶體／PC | 庫存、DRAM/NAND ASP | HBM與enterprise不同；不得全面重估所有記憶體 |
| 台塑化／化工 | 原油原料、裂解價差、成品價格 | 價格轉嫁與庫存損益雙向，單純油升不表示獲利升 |
| 航運 | 燃料、保費、運價、改道成本 | 運價與成本可能同升，不以油價推論單股受益 |
| 電力密集製造 | LNG、電力與TWD | 電價政策、避險與合約未知，不估算確切EPS |

## 市場週期 vs 基本面週期

**市場週期（Market Cycle）：** 年末SOX與Nasdaq相對弱、美元/實質殖利率/MOVE上升，較符合折現率及部位調整。新事件確認後尚無外匯、利率、股票、信用與能源正式市場同步反應，不能視為已發生全球 risk-off。

**基本面週期（Fundamental Cycle）：** 韓國12月出口141.3bn USD（+103.3% yoy，預期87.9%），晶片74.45bn（+258.5%），佔52.7%。成長值含價格與量；一般記憶體合約價格轉弱，PC庫存7–10週增至12–15週。WSTS預估2026銷售1.8tn、2027 2.6tn，屬預測而非已實現營收（Revenue）；SEMI Q3設備48.84bn，+45% yoy。

TSMC Q4指引營收52.3–54.3bn、GM65–67%、全年CapEx60–64bn，Micron FQ1 63.61bn、GM87%、FQ2指引68±1.5bn。兩公司尚有強勁AI需求反證；故新能源事件可先影響估值，而非直接證明獲利週期轉折。

## 分類與風險燈號變化（CLASSIFICATION & RISK LIGHT DELTA）

| 判斷次序 | 結果 |
|---|---|
| Growth vs Inflation | 供給端通膨尾部風險增，需求破壞尚未實現；核心去通膨反證留存 |
| Discount-rate vs Funding | 既有折現率壓力，未驗證新增融資失靈 |
| Global vs Sector/Factor | 能源風險廣泛潛力，實際全球同步risk-off不足 |
| Market vs Fundamental | 市場風險先行，訂單與毛利率尚未因本輪改變 |
| Persistence/breadth | 事件已確認，持續性與新增供給減量待查 |
| Taiwan transmission | LNG/電力、TWD、估值及外需皆有路徑 |

**Classification：TACTICAL（新事件）｜Risk Light：YELLOW → YELLOW。**

觸發理由不是僅憑頭條或盤中價格：多源獨立確認的新實際事件，與此前油價雙資產達門檻及低庫存、已知LNG供給脆弱性構成材料級風險。兩個市場指標目前未同步證實新的惡化，且尚未跨足兩個獨立signal families的持續性共振。不可判 REGIME_SHIFT。

## 情境矩陣（SCENARIO MATRIX）

| 情境 | 觸發確認 | 通膨／金融條件 | 台灣風險 | 分類／燈號 |
|---|---|---|---|---|
| 基準／局勢未明 | 裝船流量尚未證實再降；油氣波動 | 風險溢價、估值敏感 | LNG成本、外資短期波動 | TACTICAL / YELLOW |
| 惡化 | 供給量可量化減少；油氣及BE、美元/信用同向確認 | 再通膨／利率重估 | 估值與成本雙壓 | 評估ORANGE，不預設 |
| 緩和 | 航運與裝船恢復；油氣溢價退且利率穩 | 輸入成本壓力緩解 | 外資與科技估值支撐 | 保持或評估改善 |
| 需求破壞 | 油氣上後回落而訂單、信用同步惡化 | 通膨上行轉向成長損失 | 外需與盈餘下修 | 另行判定 growth shock |

## 下一確認條件（NEXT CONFIRMATION）

- 能源：供應商公告、可比裝運數據、AGSI+新日庫存與運保費；分清既有卡達減量與新增、未核實的減量。
- 市場：1/4正常交易後對比同月合約，油股、利率、實質殖利率、BE、DXY/JPY/TWD、VIX/MOVE與OAS；不可用非官方週末價格替代。
- 台灣：外資期現貨、廣度、TSM ADR溢價的同步口徑、各類半導體相對強度與能源進口實際成本。
- 核心反證：若新增物理減量未出現、能源廣度退潮且跨資產未再惡化，撤銷新增戰術性警戒；如實物流量損失與市場確認同向且持續，重新評估橘燈。
- 1月：美國PMI、1/8就業、TSMC月營收及1/14法說；政策僅以可核實發布與已生效規則認定。

## SOURCE AUDIT

本輪查詢窗口為09:00週期附近；數據所屬日各列明。Fact、Market Expectation、Inference 區隔。未取得的即時交易、精確發布時間、正式共識／修訂及新增供給流量均列 UNAVAILABLE／未核得。以下來源於本輪重新查詢，檢索到更新後新聞與最新可驗證日值，而非直接複製上輪狀態。

| 來源 | 資料時間／範圍 | 核對與限制 |
|---|---|---|
| [Reuters 中東事件](https://www.reuters.com/world/europe/iran-renews-threats-hit-global-economy-if-us-strikes-again-2027-01-01/) | 1/1發布、更新版 | 多方公開聲明；新增供給損失缺值 |
| [AP 中東事件](https://apnews.com/article/989bc103c9a9f0e54d0ee41d0ba50824) | 1/1發布、更新版 | 獨立編採確認事件；不引用作業細節 |
| [WSJ/Kpler](https://www.wsj.com/livecoverage/us-iran-war-latest-news/card/renewed-strikes-threaten-oil-market-s-fragile-recovery-TA5i1XCBzLhAyKADEdU0) | 1/1 23:56 UTC | 80%年底流量基線，非事件後 |
| [FCDO](https://www.gov.uk/foreign-travel-advice/iran?pg=2) | 1/1更新 | 外交安全措施，非產能資料 |
| [Reuters 油價](https://www.reuters.com/business/energy/oil-prices-rise-more-than-2-after-fresh-houthi-strikes-riyadh-2026-12-31/) | 12/31 結算版 | 三月Brent／二月WTI |
| [CME Brent](https://www.cmegroup.com/markets/energy/crude-oil/brent-crude-oil-last-day/settlements?videoId=6374482091112) | 12/31標示更新 | Financial futures，與Reuters同月值核對 |
| [JKM日表](https://www.investing.com/commodities/lng-japan-korea-marker-platts-futures-historical-data) | 12/31；1/1未變 | 近月評估代理，換月 |
| [TTF日表](https://ca.investing.com/commodities/ice-dutch-ttf-gas-c1-futures-historical-data) | 12/31 | 近月連續；標頭與日結算不同 |
| [Brent日表](https://www.investing.com/commodities/brent-oil-historical-data)／[WTI日表](https://www.investing.com/commodities/crude-oil-historical-data) | 12/31 | 20D統計；Brent連續換月 |
| [GIE](https://www.gie.eu/)／[GasAlpha](https://gasalpha.com/eu-storage) | 1/1 06:00頁面標籤、1/1 23:31 UTC建頁 | 同源，日期／修訂與四捨五入差異 |
| [12/24–25庫存](https://finance.yahoo.com/energy/articles/europes-gas-stores-edge-above-150617561.html) | 12/25 | 同源季節性反證 |
| [JOGMEC](https://journal.jogmec.go.jp/oilgas/nglng-en/previous-articles/202612.html) | 12月至22日前後 | 不是本輪即時需求 |
| [EIA](https://www.eia.gov/naturalgas/storage/) | 12/25週 | 美國區域庫存，非歐亞實物流 |
| [Petronet公告](https://nsearchives.nseindia.in/corporate/PETRONET_31122026153822_CorpDisclforcemajeure31122026sign.pdf)／[Reuters](https://www.reuters.com/business/energy/indias-petronet-renews-force-majeure-lng-supplies-qatar-disruption-persists-2026-12-31/) | 12/31 | 既有供應中斷與年合約減量 |
| [Fed FOMC](https://www.federalreserve.gov/monetarypolicy/fomcminutes20261209.htm)／[SEP](https://www.federalreserve.gov/monetarypolicy/fomcprojtabl20261209.htm) | 12/30紀要、12/9 SEP | 官方政策；期望非即時 |
| [Treasury nominal](https://www.treas.gov/resource-center/data-chart-center/interest-rates/TextView?type=daily_treasury_yield_curve)／[real](https://www.treas.gov/resource-center/data-chart-center/interest-rates/TextView?type=daily_treasury_real_yield_curve) | 12/31 | 官方及索引核對；BE相減 |
| [FRED HY](https://fred.stlouisfed.org/series/BAMLH0A0HYM2)／[IG](https://fred.stlouisfed.org/series/BAMLC0A0CM)／[SOFR](https://fred.stlouisfed.org/series/SOFR) | 12/30 | 12/31未發布 |
| [Fed H4.1](https://www.federalreserve.gov/releases/h41/current/default.htm)／[H8](https://www.federalreserve.gov/releases/h8/current/default.htm?mode=light)／[SLOOS](https://www.federalreserve.gov/data/sloos/sloos-202610.htm) | 12/31、10月 | 官方、不同頻率 |
| [NY Fed repo](https://www.newyorkfed.org/markets/desk-operations/repo)／[7Y auction](https://fiscaldata.treasury.gov/static-data/published-reports/auctions-query/results/R_20261229_2.pdf) | 12/31、12/29 | 季末與舊標售 |
| [BEA PCE](https://www.bea.gov/news/2026/personal-income-and-outlays-november-2026)／[GDPNow](https://www.atlantafed.org/research-and-data/data/gdpnow)／[DOL](https://oui.doleta.gov/press/2026/123126.pdf)／[BLS](https://www.bls.gov/news.release/empsit.nr0.htm) | 11月、12/23、12/31 | 頻率不同 |
| [Census advance](https://www.census.gov/econ/indicators/2026/advance_report2611.pdf)／[GovInfo S.6088](https://www.govinfo.gov/app/details/BILLS-119s6088enr) | 11月、12/22 ENR | 生效未證實 |
| [市場資料](https://markets.digantdc.com/macro/gauges/board/)／[市場綜合](https://globicus.com/daily-markets-2026-12-31/) | 12/31 | 次級，現貨／期貨口徑不同 |
| [TWSE行情](https://www.twse.com.tw/en/exchangeReport/MI_INDEX?response=html&type=ALLBUT0999)／[外資](https://www.twse.com.tw/en/trading/foreign/bfi82u.html?report1=month)／[TAIFEX](https://www.taifex.com.tw/enl/eng3/futContractsDate)／[CBC](https://www.cbc.gov.tw/en/lp-700-2-1-40.html) | 12/31 | 指數、資金、期貨、台幣 |
| [CNA市場](https://www.cna.com.tw/news/afe/202612310215.aspx)／[WantGoo期貨](https://www.wantgoo.com/newsletter/daily/fast)／[TSM ADR](https://www.investing.com/equities/taiwan-semicond.manufacturing-co-historical-data) | 12/31 | 日值，非同步溢價 |
| [NDC領先指標](https://www.ndc.gov.tw/en/nc_199_40804)／[CIER PMI](https://www.cier.edu.tw/en/institution-en/33987/)／[MOEA外銷訂單](https://www.moea.gov.tw/Mns/english/news/News.aspx?kind=6&menu_id=176&news_id=124902) | 11月 | 官方與研究機構 |
| [能源署](https://www.moeaea.gov.tw/ECW/English/content/Content.aspx?menu_id=8677) | 法定安全庫存2027 | 安全存量要求非實際庫存 |
| [中國官方PMI](https://english.www.gov.cn/archive/statistics/202612/31/content_WS6b360818c6d00ca5f9a0f2cd.html)／[日本IP Reuters](https://www.reuters.com/markets/asia/japan-november-factory-output-edges-up-02-month-on-month-2026-12-28/) | 12月／11月 | 日中最新宏觀資料 |
| [RBI swap](https://media.rbi.org.in/press-releases/2027-01/press-release-fed_01-01-2027.pdf#page=1)／[Reuters INR](https://www.reuters.com/world/india/rupee-poised-muted-kickoff-2027-94-support-tipped-draw-rbi-defence-2027-01-01/) | 1/1 | 印度局部反應非事件後 |
| [MOTIR韓出口／價格](https://www.motir.go.kr/attach/down/095a2dda9c864e1d90d751f7668a1117/1f9c3c1c10b8ae0e72679c5f1f729af3#page=1)／[Reuters韓出口](https://www.reuters.com/world/asia-pacific/south-korea-exports-post-best-year-more-than-half-century-ai-boom-2027-01-01/) | 1/1 | 官方分項、獨立報導 |
| [TrendForce](https://www.trendforce.com/presscenter/news/20261229-13376.html) | 12/29 | 季度預估非實現値 |
| [WSTS](https://www.wsts.org/esraCMS/extension/media/f/WST/7884/WSTS-Autumn-FC-Release-2026-12-01-draft.pdf)／[SEMI](https://www.semi.org/en/semi-press-release/global-semiconductor-equipment-billings-increased-45-percent-year-over-year-in-q3-2026-semi-reports) | 12月 | 市場預估／已實現設備數 |
| [TSMC IR](https://investor.tsmc.com/english/quarterly-results/2026/q4)／[Micron IR](https://investors.micron.com/news/press-release/2026/Micron-Technology-Inc--Reports-Record-Results-for-the-First-Quarter-of-Fiscal-2027/) | Q4指引／FQ1 | 公司資料 |
| [Saudi funding plan](https://www.ndmc.gov.sa/documents/644549/0/27_ABP_AR.pdf/82bff631-5af6-5580-1a28-d7bdd26a5b7a?t=1798806793438#page=18)／[Reuters](https://www.reuters.com/world/middle-east/saudi-arabia-approves-67-billion-borrowing-plan-2027-economy-comes-under-2027-01-01/) | 1/1 | 年度計畫非已發行 |

### 完整研究覆蓋稽核（12 families / 21 canonical signals）

以下為每項候選訊號的研究欄位，只有 energy_inflation 為本輪觸發卡。表格分組以避免超寬；資料欄中 N/A 指不適用，未核得則不代入猜測值。資料日期如上。

#### 現況、比較與持續性

| id | family | what_changed | current | prior | consensus | revision |
| --- | --- | --- | --- | --- | --- | --- |
| us_growth_momentum | Growth | 無新公布；Q3 GDP與Q4 nowcast分歧 | Q3 4.3% q/q年化；Q4 GDPNow 0.8% | Q3此前2.2%；Q4 1.5% | GDPNow非共識；Q3共識未核得 | 私人需求5.5%前5.8% |
| us_inflation_momentum | Inflation | 無新核心通膨，能源尾部壓力上升 | 11月PCE headline +0.1% m/m,3.8% y/y; core +0.2%,3.4% | core +0.3% m/m,3.3% y/y | 未核得 | 未核得 |
| labor_market_cooling | Labor | 無新勞動數據 | 188k初領、11月非農-6k、失業4.0% | 182k初領、10月+144k | 初領188–190k | 前週182k由181k修正 |
| fed_policy_tightening | Fed / Monetary Policy | 紀要確認既有緊縮；假日無新決議 | 政策區間4.00–4.25%；2027 SEP 4.6% | 2027 SEP 4.1% | Jan升息85–87%市場估計，非官方 | 無新SEP |
| rates_shock | Rates / Term Premium | 休市，無事件後殖利率 | 2Y 4.98,10Y 5.21,30Y 5.59,10Y real 3.01 | 4.83,5.06,5.47,2.90 | N/A | 無 |
| gold_treasury_divergence | Rates / Term Premium | 無新金價；末日金價與利率同升 | gold futures 3588.90,10Y5.21% | gold約3533.60,10Y5.06% | N/A | 現貨/期貨來源不同 |
| usd_liquidity | Liquidity / Market Plumbing | 無新Fed操作；年末季節性 | 平均準備金2962.022bn；點2954.369；SRF20.5bn；SOFR4.20% | 平均2950.373；點3006.153；11/30 SRF約42bn；SOFR4.21% | N/A | 無 |
| credit_cycle | Credit / Bank Credit | 12/31信用利差未公布，無新 | HY OAS 3.56%, IG .96% (12/30) | 3.51%, .96% | N/A | 無 |
| bank_credit_tightening | Credit / Bank Credit | H8最新12/31無本輪修訂 | 11月年化bank credit9.8%, loans6.7%, C&I9.6% | 6.3%,8.5%,11.8% | N/A | 未核得 |
| treasury_supply_stress | Fiscal / Treasury Supply | 年末拍賣壓力已知；無新拍賣 | 7Y $44bn 4.985% cover2.30; 2Y4.864 cover2.47;5Y4.888 cover2.26 | 7Y 2.43;2Y2.65;5Y2.37 | WI 4.971% (7Y) | N/A |
| fx_funding_stress | FX / Global Dollar | 印度假日交易證實弱勢有限 | DXY107.45–50, USDJPY162.55–162.75, EURUSD1.0544, USD/TWD33.088; INR93.55 | DXY約107.03; TWD33.050; INR93.46 | N/A | 來源價差 |
| energy_inflation | Commodities / Inflation Chain | 官方聲明與Reuters/AP確認戰事復燃，從可能性變為已發生；休市 | JKM20.585,TTF66.649,Brent90.33,WTI80.87,EU54.27% | 20.300,63.907,84.32同月,76.36,54.44%同日期舊發布 | 未核得；非交易所假日報價不採 | GIE同日修訂；Brent換月 |
| semiconductor_relative_weakness | China / Asia / Taiwan Cycle | 無新SOX交易 | SOX9339.92 -1.60%; Nasdaq -0.96%; 台半 -0.92% | SOX約9491.79; 台半前值約1343.63 | N/A | 無 |
| ai_fundamental_cycle | China / Asia / Taiwan Cycle | 已知AI出口強、價格反轉分化 | TSM Q4指引52.3–54.3bn GM65–67%；MU FQ1 rev63.61bn GM87% CapEx11.73bn; FQ2 68±1.5bn | TSM Q3 46.72bn；MU前54.23bn | 公司指引非共識 | 無新公司指引 |
| memory_cycle | China / Asia / Taiwan Cycle | Jan1 MOTIR已披露；本輪無新assessment | DDR5 16Gb 46、NAND128Gb24.25；PC庫存12–15w | 51、28.17；7–10w | PC DRAM Q1 forecast0–5 vs3–8% | 未核得 |
| asia_export_cycle | Global Trade / Supply Chain | 韓國12月出口已知創高 | 141.3bn +103.3% yoy; chip74.45bn+258.5%; 16/20品項 | 121.7bn +100.3%; chip62.98+264.9% | +87.9% yoy | Nov revised as reported |
| global_trade_cycle | Global Trade / Supply Chain | 美中法案未核實成法；銅稅已實施；新中東物流風險 | US goods deficit162.7bn; ECMA ENR; refined copper15% | 149.7bn; prior no tariff | deficit150bn | prior149.5→149.7bn |
| china_cycle | China / Asia / Taiwan Cycle | 無新中國PMI | PMI49.5, new49.3, new export48.5; Nov profits+4.9% | 49.4,49.4,48.9;+20.1% | PMI49.5 | 未核得 |
| japan_cycle | China / Asia / Taiwan Cycle | 無新BOJ；休市 | BOJ 1.5%; Nov IP +0.2%, retail +2.2% | IP -1.4%, retail +3.7% | IP+1.2–1.6%; retail+2.7% | retail prior revised |
| taiwan_foreign_flow | China / Asia / Taiwan Cycle | 無新現貨或期貨交易 | foreign -214.71億; OI -102910; TAIEX38835.27; TW semi -0.92%; TWD33.088 | -164.41億; OI -104552; TAIEX39075.91; TWD33.050 | N/A | 無 |
| taiwan_leading_cycle | China / Asia / Taiwan Cycle | 無新台灣景氣資料 | leading103.08 -0.18%; NDC39; PMI58.6; orders130.976bn+79.4% | leading連2降；NDC40；PMI62.5；new orders63.2→56.6 | orders共識上緣123.82bn | leading經修訂 |

#### 變動、機制與交叉驗證

| id | rate_of_change | persistence | breadth | market_reaction | causal_mechanism | cross_asset_confirmation |
| --- | --- | --- | --- | --- | --- | --- |
| us_growth_momentum | GDPNow -0.7pp | Q3強、Q4降速 | Dallas生產20.2 vs 4.4；Chicago PMI 53.9 vs57.4 | 假日無新成交 | 需求減速或緩和折現率，實質消費+0.3%支撐 | 12/31股債同跌非典型純成長衝擊 |
| us_inflation_momentum | core m/m -0.1pp, y/y +0.1pp | 核心月增放緩，年增仍黏 | 油、BE支持能源而非核心再加速 | 12/31 10Y BE+4bp | 短期去通膨與能源再通膨並存 | 10Y real+11bp，BE+4bp |
| labor_market_cooling | 初領+6k，四週186250 vs184500 | 非農放緩，初領仍低 | 持續申領1.637m vs1.638m | 12/31無新增薪資意外 | 勞動減速降低薪資壓力或拖累收入 | 收益率升、股跌反映折現率較強 |
| fed_policy_tightening | SEP +50bp | 多數認為續緊縮 | 實質殖利率、美元與MOVE | 12/31 2Y+15bp | 能源壓力若持續延後政策轉向 | 2Y/10Y同升，Nasdaq/SOX下跌 |
| rates_shock | 15/15/12/11bp | 年末折現率壓力延續 | 長短端同升、10Y BE2.20 vs2.16 | S&P -0.90%、SOX -1.60% | 折現率與通膨風險溢酬；不能直接證明期限溢酬 | 美元+、MOVE+；信用OAS晚一日 |
| gold_treasury_divergence | 金約+1.56%，10Y+15bp | 單次避險與折現率共存 | 美元亦升 | 金強、股票弱 | 可能避險溢價而非寬鬆預期 | BE與MOVE上升，未有新金價 |
| usd_liquidity | 平均+11.649，點-51.784bn | 跨年現金需求，尚非持續融資失靈 | TGA+52.664bn，RRP日22.276bn | SOFR未跳升 | TGA吸收準備金，SRF緩衝季末融資 | repo與SOFR反證危機 |
| credit_cycle | HY +5bp, IG flat | 有限擴張 | HYG -0.66%, LQD -1.07% (12/31) | 債ETF受久期與risk-off共同影響 | 高利率滲透信用成本 | MOVE升，但OAS不支持廣泛風險急升 |
| bank_credit_tightening | 信用+3.5pp、貸款-1.8pp、C&I-2.2pp | 信貸總量擴張，結構偏向證券 | SLOOS小企/CRE偏緊，大中持平 | 銀行資金面未急凍 | 貸款成本拖累實體，總信貸不等同企業貸款 | H8證券年化17.6% vs.9%; SOFR穩 |
| treasury_supply_stress | 7Y tail1.4bp cover-0.13 | 三券投標偏弱 | 7Y間接50.5 vs58.2%, dealer15.5 vs8.6% | 12/31長債跌、MOVE升 | 供給與風險承擔成本推高利率 | 短端亦升，不能把升幅全歸供給 |
| fx_funding_stress | DXY約+0.4%, INR跌約0.10% | 美元強，非新一輪全面funding shock | RBI swaps166.883bn；reserves702.429 vs700.869bn | 印度Nifty-0.14%, India VIX略降 | 美元與高油價壓亞洲進口國、流入緩衝 | TWD年末弱、信用OAS未廣幅擴張 |
| energy_inflation | 油歷史+7.13/+5.91%; TTF+4.29%; JKM+1.40%; storage-0.17pp修訂 | 年末能源衝擊復燃；實物流量尚無事件後觀測 | 兩油同向達門檻；低庫存；Qatar已知供應受限 | 新事件後無正式行情；不能將12/31定價冒充1/2成交 | 物流保險與供給風險→headline/BE→政策/估值；若需求破壞則成長下行 | 12/31油、BE與實質殖利率升；Jan1 INR微弱；事件後確認待開盤 |
| semiconductor_relative_weakness | SOX相對Nasdaq -0.64pp；周SOX約-4.14% | 短期弱、非已證實盈利衰退 | ADR -0.67%, TAIEX -0.62%, OTC +0.75% | 12/31相對弱勢 | 長久期估值與部位調整，記憶體價格分化 | TSM ADR溢價4.37%非同步；亞洲出口仍強 |
| ai_fundamental_cycle | MU營收+17.3% q/q | 高成長但估值修正 | WSTS 2026 1.8tn；SEMI Q3設備48.84bn +45% | SOX弱、股價未驗證訂單逆轉 | 資本支出與先進封裝需求支撐，能源/利率擠壓擴建 | 韓出口與設備支撐；一般memory反證 |
| memory_cycle | DDR5 -9.80%, NAND -13.92% m/m | 連續高價至12月反轉；一般memory非AI全體 | PC DRAM/NAND弱；DDR4 8Gb28 flat；enterprise SSD flat預估 | 休市無新記憶體股價 | 高價需求破壞與庫存調整→ASP/毛利率；HBM/AI差異 | 韓國晶片出口創高，MU guidance強 |
| asia_export_cycle | 總值+16.1% m/m、chip+18.2% | 數月高增，價格貢獻大 | 非半導體+約37%；8/9地區 | 休市，未有韓股對新事件反應 | AI需求支撐亞洲出口；油氣/政策可能增成本 | 台灣orders高，PC價格弱 |
| global_trade_cycle | gap+8.7% | AI設備進口高、摩擦增加 | 資本貨物與能源、稀土風險不同來源 | 銅已定價，無新事件後交易 | 貿易與運費抬高供應鏈成本、訂單遞延 | 同時韓出口創高；未證實新訂單取消 |
| china_cycle | PMI+.1，new-.1, export-.4 | 三月收縮，產出51.2 | 服務50.2 vs49.7、SME47 | 上海+0.76% last close | 需求弱→亞洲中游訂單，政策及匯率放大 | 股市反彈、服務改善 |
| japan_cycle | IP+1.6pp、retail-1.5pp | 產出修復但低於預期 | 日圓弱、設備鏈前景分化 | Nikkei last+0.5%, USDJPY162.55–75 holiday | 油價與日圓雙重進口壓力、設備成本 | 日本股市上升，BOJ無新決議 |
| taiwan_foreign_flow | 現貨多賣50.30億、空單減1642、TAIEX-0.62% | 連二日現貨賣出，期貨減空 | 上漲554、跌412、平96，OTC+0.75% | 夜盤38366 -509，ADR -0.67% | 外資估值/流動性調整，非全面賣出 | 廣度正、期貨減空；休市後不可沿用為即時 |
| taiwan_leading_cycle | PMI-3.9pp, orders+79.4% y/y | 領先放慢，當前出口高成長 | coincident+1.02%, exports92.73bn+44.8% | 股市半導體弱，廣度反證 | 當期強、未來需求邊際降速；能源成本與外需共同影響 | 韓國出口與AI CapEx較強 |

#### 證據、台灣傳導與下一條件

| id | evidence | counter_evidence | taiwan_transmission | severity | confidence | next_confirmation | kill_condition |
| --- | --- | --- | --- | --- | --- | --- | --- |
| us_growth_momentum | BEA、Atlanta Fed、Chicago PMI | 資本貨物進口增；消費仍增 | 數週至1–3季：美國訂單 | 2 | 中 | 1/4 PMI、1/8 payroll、GDPNow | 新訂單與消費同步回升 |
| us_inflation_momentum | BEA、Treasury | 實質消費增，core m/m降 | 數週至數月：折現率與輸入成本 | 3 | 中高 | 下一CPI/PCE、BE、能源開盤 | 核心持續下行且能源回落 |
| labor_market_cooling | DOL、BLS | 初領低於200k且續領持平 | 數週至1–3季：外需 | 2 | 中 | 1/8非農、失業與薪資 | 新增職位廣泛反彈 |
| fed_policy_tightening | FOMC minutes、Treasury、Reuters | 核心月增降溫、假日無重新定價 | 即時至數月：成長股估值 | 3 | 高(紀要)/中(定價) | 1/8 jobs、1/27 Fed、油氣開盤 | Fed定價與實質殖利率同步下修 |
| rates_shock | Treasury、FRED、market data | 曲線2s10s仍23bp；新風險尚未交易 | 即時：高久期半導體估值 | 3 | 高(收盤)/低(事件後) | 1/4 2Y/10Y real/BE | 實質利率與波動退回事件前 |
| gold_treasury_divergence | Market data、Treasury | 金價前一日下跌、薄量，無因果獨識 | 即時：避險流與估值 | 2 | 中 | 同日金、TIP、DXY與信用 | 金價與油氣溢價同時回落 |
| usd_liquidity | Fed H4.1、NY Fed repo、FRED | 平均準備金上升、使用量低於11/30 | 即時：美元融資與外資 | 2 | 高 | 1/4 SRF到期與SOFR/EFFR | 季末後壓力消散 |
| credit_cycle | FRED HY/IG、market data | IG持平、HY非危機範圍 | 數週至數月：公司融資 | 2 | 中 | 12/31及1/4 OAS、違約與發債 | HY收窄且IG持平 |
| bank_credit_tightening | Fed H8、SLOOS | 銀行信用總額增長 | 數週至1–3季：企業融資 | 2 | 中 | 下一H8、SLOOS與信用利差 | 工商貸款與授信條件同步改善 |
| treasury_supply_stress | Treasury auction、Reuters | 短期券仍有需求、repo有緩衝 | 即時至數月：TSM/AI估值 | 3 | 中高 | 1月拍賣、TIP與ACM期限溢酬 | 投標、tail與dealer share復常 |
| fx_funding_stress | Reuters、RBI、CBC、market data | RBI流入、印度股市跌幅有限 | 即時：美元與台幣／能源成本 | 3 | 中 | 1/4 DXY、JPY、TWD及basis | 美元回落、亞洲FX和利差回穩 |
| energy_inflation | Reuters/AP、WSJ/Kpler、GIE、ICE/Investing、EIA、Petronet | 20D油氣跌、EIA庫存+、季節性與供應修復；新增損耗未知 | 即時、數週至1–3季：電力/LNG、TWD、製造毛利率 | 4 | 高(事件)/中(風險)/低(損耗) | 新裝船、throughput、運保費；1/4全部正式價格、BE與FX | 航運及裝船證明無新增損耗且油氣溢價退 |
| semiconductor_relative_weakness | TWSE、market data、CNA | 廣度554/412/96；韓出口強 | 即時與一季：半導體估值、訂單 | 3 | 中高 | 1/4 SOX/TWSE relative、TSM 1/14 guidance | 半導體相對績效轉正且展望維持 |
| ai_fundamental_cycle | TSMC IR、Micron IR、WSTS、SEMI、MOTIR | PC庫存增加、資金成本高 | 1–3季：AI供應鏈營收/GM | 3 | 中高 | TSM 1/14、CSP CapEx/訂單 | 訂單取消、CapEx/GM廣泛下修 |
| memory_cycle | MOTIR、TrendForce、Micron | 先進AI強、部分模組價格穩 | 數週至1–3季：一般記憶體與PC/ODM | 3 | 高(價格)/中(傳導) | Jan4 spot、季度合約、公司庫存 | PC庫存正常化且合約持續回升 |
| asia_export_cycle | MOTIR、Reuters、MOEA | 量價難拆；display/mobile弱 | 數週至1–3季：台灣外需 | 2 | 高(值)/中(量) | 韓早期出口量價、台灣月營收 | 出口量與新訂單廣泛下修 |
| global_trade_cycle | Census、GovInfo、Reuters、MOEA | 實際法規/出口中斷未知 | 數週至1–3季：電子供應鏈 | 3 | 中 | 官方立法/反制、運輸、訂單 | 貿易風險緩和且訂單正常 |
| china_cycle | NBS、Reuters | 產出擴張，政策支持 | 1–3季：傳產與中國需求 | 3 | 中高 | 1/4 private PMI、稀土出口政策 | 新訂單及中小企業PMI連續擴張 |
| japan_cycle | Reuters、BOJ/METI | 生產轉正 | 數週至數月：設備、carry/FX | 2 | 中 | 1/4日本FX/股票、IP、BOJ | 日圓穩、產出及訂單改善 |
| taiwan_foreign_flow | TWSE、TAIFEX、CBC、CNA、WantGoo | 台股訂單/現貨廣度支撐 | 即時：TWD、外資與高估值股票 | 3 | 中高 | 1/4 TWSE breadth/foreign flow/OI / FX | 現貨回流且期貨減空持續 |
| taiwan_leading_cycle | NDC、CIER、MOEA、CNA | 仍在擴張；非全面反轉 | 數週至1–3季：出口及EPS | 3 | 中高 | 1月月營收、PMI、電子訂單、TSM guidance | 領先指標與新訂單重加速 |

## 結論（BOTTOM LINE）

> YELLOW維持，但重要的新警報是中東衝突確認復燃，能源供給恢復的假設受到挑戰。此刻最有決策價值的證據是可量化的油氣裝運及正常交易恢復後的跨資產反應，而不是把休市前的價格當成新事件的市場反應。

完成十二類、二十一個 canonical signals 與五項能源強制更新嘗試。新供應損失及即時市場反應仍不可得，研究判定為 TACTICAL；不升級為橘燈或結構性轉折。保留 AI 外需及核心月度通膨降溫的反向證據。
<<<REPORT_END>>>
