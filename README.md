# Shenwan L2 Sector Radar

## 飞书行业排序口径（2026-11-18起）

一级行业、二级行业按表格行情日期同日的申万公布总市值
`sw_daily.total_mv` 降序，与项目2.2全览图一致；不再汇总入选公司或
全行业公司市值作为行业排序依据。没有同日官方行情的二级分类放在所属
一级行业末尾，按行业代码确定顺序，不用旧报价或公司汇总替代。
个股继续按 `daily_basic.total_mv` 降序（A股价×总股本，含H股股本），
入选门槛、二级前二及只增不减规则沿用此公司市值。

已对2026-11-17表移动整行完成重排，保留480家公司及其笔记、锁定值和格式。

Local research tool for identifying Shenwan 2021 level-2 sectors that are:

- starting to strengthen before they become crowded
- already in a confirmed trend
- hot enough that new entries deserve caution
- losing trend quality after a strong run

## Run

The pipeline reads `TUSHARE_TOKEN` from the environment. If it is missing, it
prompts for the token without echoing it.

```bash
.venv/bin/python scripts/build_sector_radar.py
```

The first run fetches and caches Shenwan daily sector data, current Shenwan L2
members, recent A-share daily rows for breadth, and financial-indicator report
periods under `data/raw/`. Later runs reuse cached history and refresh the
latest requested window.

## Outputs

- `reports/latest.html`: browsable sector radar
- `reports/YYYYMMDD.html`: dated report snapshot
- `exports/sector_scores_latest.csv`: full Shenwan level-2 score table
- `exports/startup_candidates_latest.csv`: sectors that look early or improving
- `exports/risk_warnings_latest.csv`: sectors that look crowded or weakening
- `exports/stage_migrations_latest.csv`: current stage and recent stage changes

## Current Scope

The current scoring model uses:

- Shenwan level-2 index action: relative trend versus the Shenwan A-share
  index, 20/60/120-session return, ranking improvement, turnover attention,
  volatility, and PE/PB temperature where available
- constituent breadth: member stocks above 20/60/120-session averages, positive
  member returns, fresh 60-session highs, and leader-versus-median spread
- financial prosperity summary: current constituent coverage for revenue
  growth, profit growth, profit improvement versus the prior available report
  period, and operating-cash-flow quality

Funding persistence and event/catalyst evidence are the next validation layers.
The report already separates confirmation from refutation so those evidence
sources can be added without hiding the reasoning in a single score.

## Feishu all-stock business composition

The `2026-10-8（全部）` sheet now includes four business-composition columns in
`AX:BA`: 2025 revenue, 2025 profit, 2026 revenue forecast, and 2026 profit
forecast. The result covers 446 companies and is available in
`exports/business_composition/2026-10-08-all.json`.

The calculation follows the reviewed `3.2 飞书筛选器（精选）` method. It uses
Tushare `fina_mainbz` and `income`, removes duplicate parent/child disclosures,
reconciles segment totals, uses gross-profit composition for non-financial
companies and operating-profit composition for banks, brokers, and insurers.
2026 uses comparable half-year growth where reliable and otherwise retains the
latest defensible structure with an explicit assumption in the cell text.
Tushare is the default source and is therefore omitted from cell text; only
non-default sources are labeled explicitly.

Run the four phases below. Raw responses and Feishu snapshots stay under the
ignored `work/` directory. `apply_composition.py` writes only `AX:BA`, verifies
all cells by reading them back, preserves `A:AW`, and checks conditional formats,
filters, and frozen panes.

```bash
.venv/bin/python scripts/business_composition/prepare_source.py
.venv/bin/python scripts/business_composition/fetch_raw.py
.venv/bin/python scripts/business_composition/build_composition.py
.venv/bin/python scripts/business_composition/apply_composition.py
```

## 2026-10-09 all-stock refresh

The `2026-10-12（全部）` copied sheet was refreshed with the latest complete
close from 2026-10-09. Selection is additive: all 446 prior companies remain,
and newly qualifying companies are appended before the full list is resorted
by Shenwan L1 market capitalization, Shenwan L2 market capitalization, and
company market capitalization. A company that later falls below the threshold
is retained.

The refresh preserves personal notes in column B and the Q3 locked comparison
baseline by stock code. It refreshes annual actual/consensus profit
and quarterly actual/forecast profit for every company. The change audit in
`exports/refresh_20261009/forecast_changes.csv` records the old value, new
value, and percentage change for every changed forecast. Existing business
composition remains unchanged on daily refreshes; it is recalculated for new
entrants once and otherwise only after interim or annual reports.
Industry row coloring explicitly excludes column B, whose personal-note
background and font colors are preserved independently by stock code.
Column Q records every annual forecast changed by the current refresh in the
form `20XX年（旧值XXX，+X.X%）`; multiple years are separated with a Chinese
semicolon, and a newly available forecast is labeled `新增预测`. Its font is
green for an increase and red for a decrease. When multiple years changed,
the nearest changed year determines the color; a change without an old value
uses black.

Q3 profit uses two adjacent comparison columns. The locked column compares the
reported actual with the fixed Q3 snapshot (`锁定预测`), while the normal Q3
column compares the same actual with the last rolling forecast immediately
before disclosure (`未锁定预测`). Repeated refreshes retain both original
baselines. Once every selected company has a Q3 actual and Q4 actuals have not
started, the refresh inserts `2026Q4锁定预测(亿元)` immediately before the normal
Q4 column and copies that refresh's Q4 forecasts into it. Later Q4 actuals use
the same locked-versus-rolling two-column comparison.

```bash
.venv/bin/python scripts/refresh_all_20261012.py prepare
.venv/bin/python scripts/refresh_all_20261012.py apply
```

## 2026-10-13 intraday refresh

The `实时数据（26.10.13 11点30分）` sheet uses the 11:30 intraday snapshot.
Selection remains additive: 451 existing companies were retained and two new
qualifiers were added. Only market fields in `G:Q` are recalculated for
existing companies; `A:F` are preserved by stock code, with identification
fields populated once for new entrants. Intraday market capitalization comes
from the live quote, TTM PE scales the latest Tushare daily PE by the intraday
price, and trailing returns use the intraday price against historical closes.

Industry background colors are keyed by Shenwan L1 and L2 using the most
recent dated all-stock sheet, `2026-10-12（全部）`, as the reference. Column B
keeps its independent personal-note colors. The sheet title includes the quote
timestamp after every refresh.

```bash
.venv/bin/python scripts/refresh_realtime_20261013.py prepare
.venv/bin/python scripts/refresh_realtime_20261013.py apply
```

## 2026-10-16 all-stock refresh

The copied `2026-10-16（全部）` sheet was refreshed with the 2026-10-16 close.
The refresh is additive: all 451 companies from `2026-10-12（全部）` remain, and
`301660.SZ` was added because its market value exceeded CNY 600bn while
`600323.SH` was added as the second-largest company in the Shenwan level-2
environmental-governance group. The final sheet contains 453 companies.

Annual and quarterly profit values were refreshed. The annual forecast audit
contains 143 changes across 60 companies in
`exports/refresh_20261016/forecast_changes.json`; the annual-change column uses
the nearest changed year for the font direction: 29 green, 30 red, and one
black entry with no comparable old value. Personal notes, decision notes, the
Q3 archive, and business-composition columns are preserved. Industry row
colors use `2026-10-12（全部）` as the reference. Returns are formatted as
percentages with one decimal place, and the 13 existing conditional-format
rules remain in place.

## 2026-10-23 all-stock refresh

`2026-10-23（全部）` was copied from the latest dated sheet before its values
were refreshed with the 2026-10-23 close. All 453 existing companies remain
and seven newly qualified companies were added, producing a final list of 460.
The additions are recorded in `exports/refresh_20261023/additions.json`.

Annual and quarterly profits were refreshed together. The complete old value,
new value, and percentage change audit is stored in
`exports/refresh_20261023/forecast_changes.json`. There are 280 annual forecast
changes across 109 companies; the annual-change column is green for 56 nearest
year increases and red for 53 decreases. Both personal-note columns, the Q3
archive, and existing business composition are preserved by stock code.
Industry colors use `2026-10-16（全部）` as the latest reference. Market value,
growth, year-on-year profit, return, and dividend-yield number formats were
verified across all 460 rows, together with the 15 conditional-format rules.

## Feishu full-copy refresh completion

For each new dated sheet, duplicate the previous complete sheet **in Feishu's UI**
first. Confirm that the new copy has the same nonzero number of conditional
formatting rules as the source. Run the date-specific `prepare` step, then
finish the copied sheet with `finalize_copied_sheet.py` instead of writing
values separately. This step writes the prepared values, reapplies value-based
font colors (PE in I:L: below 30 green, above 50 red; R:U: annual
profit forecast changes at least +3% green, at most -3% red, otherwise black;
AN:BA: quarterly actual profit above forecast green, below forecast red,
equal or without a comparison black), restores industry row fills by the
current D/E industry pair while leaving B/C note fills independent, restores
A-column stock-name font color and bold plus both note columns' colors by
stock code, reads all values
back, and verifies the conditional formatting count again. It stops if any
required style input or rule is missing.

For the 2026-11-06 run, the command is:

```bash
.venv/bin/python scripts/refresh_all_20261106.py prepare
.venv/bin/python scripts/fill_dividend_payload.py \\
  --input work/refresh-all-20261106/payload.json \\
  --output work/refresh-all-20261106/payload_dividends.json \\
  --asof 2026-11-06
.venv/bin/python scripts/finalize_copied_sheet.py \\
  --sheet-id <new-copied-sheet-id> \\
  --payload work/refresh-all-20261106/payload_dividends.json \\
  --note-styles config/personal_note_colors_20261102.json \\
  --industry-colors config/industry_color_map_20261102.json \\
  --stock-name-styles config/stock_name_font_styles_20261102.json \\
  --expected-rules 15
```

Use the actual new copied sheet ID and source rule count on later dates.
Do not use the API sheet-copy operation for this workflow; its 2026-11-06
result had zero conditional formatting rules. A successful value readback
alone does not establish that the sheet's colors are correct.

Dividend columns are checked before the copied sheet is written. BB is the
Tushare trailing dividend yield; a verified absence of paid dividends in the
last 12 months is 0. BC uses implemented 2025 fiscal-year pre-tax cash
dividends divided by the mean of 2025 trading-day market values. BD is an
explicit estimate from the 2025 payout ratio, 2026 profit forecast and current
market value when those inputs are comparable. Otherwise the cell states why
it cannot be estimated, and BE records the evidence or assumption. The
backfill writes an audit next to its output payload. Do not treat a missing
forecast as a zero dividend.

## Verified Chrome UI copy (2026-11-17)

The user authorizes automatic full-sheet copying on refresh. With Chrome Apple
Events JavaScript enabled, use `scripts/copy_feishu_sheet_ui.py --window-id <window-id> --tab-id <id>
--source-id <latest-sheet-id> --title <new-date>`. It operates the visible
Feishu sheet menu, verifies values and conditional formats against the source,
and renames the new sheet. Do not use the API copy operation as a fallback.
The Chinese macOS menu is **显示 → 开发者 → 允许 Apple 事件中的 JavaScript**.
Discover current tab IDs each session; do not reuse stale IDs. No additional
confirmation is needed for the already-authorized sheet copy.

## 2026-11-20 refresh

已从2026-11-17通过浏览器原生菜单完整复制为[2026-11-20](https://my.feishu.cn/wiki/DlRmwrJOgiWIVhkWZtsc6h0Bnnd?sheet=Ttv1Y7)，使用11月20日收盘行情。

原有480家公司全部保留，新增1家：胜科纳米，现有481家。新增原因及市值见additions.json，无剔除。
年度预测变化174项，涉及71家公司，旧值、新值和变化比例见annual_changes.csv。
年度与季度合计校验1443组通过；原有Q4锁定值、三列个人笔记与既有主营构成保持，新增公司补充主营构成。

一级/二级行业按同日sw_daily公布市值降序，与项目2.2一致；个股市值及筛选继续使用daily_basic.total_mv。
先移动原生复制行再填写数据，使个人字体和数字格式跟随公司。17条条件格式、字体/配色/数字格式和29px行高已核验。
导出的原始工作簿和个人笔记不入库。

## 2026-11-27 refresh

已从2026-11-20通过浏览器原生菜单完整复制为[2026-11-27](https://my.feishu.cn/wiki/DlRmwrJOgiWIVhkWZtsc6h0Bnnd?sheet=WVCcnu)，使用11月27日收盘行情（全市场5576只）。

原有481家公司全部保留，新增4家：四川长虹、融捷健康、钒钛股份、丸美生物，均为所属申万二级行业市值前二，现有485家。新增原因及市值见additions.json，无剔除。
年度预测变化292项，涉及112家公司，旧值、新值和变化比例见annual_changes.csv。
年度与季度合计校验1455组通过；原有Q4锁定值、三列个人笔记与既有主营构成保持，新增公司补充主营构成。107家外部研报补查均完成，无请求失败。

一级/二级行业按同日sw_daily公布市值降序，与项目2.2一致；个股市值及筛选继续使用daily_basic.total_mv。
先移动原生复制行再填写数据，使个人字体和数字格式跟随公司。17条条件格式、字体/配色/数字格式和29px行高已核验。
新增公司主营利润列使用毛利口径并标明；未单列业务以差额披露，全年构成预测注明模型假设。导出的原始工作簿和个人笔记不入库。

## 2026-12-04 refresh

12月7日盘中刷新，采用当时最新完整收盘数据。以11月27日表原生复制出[2026-12-04](https://my.feishu.cn/wiki/DlRmwrJOgiWIVhkWZtsc6h0Bnnd?sheet=jRK7LC)。

共488家公司。新增江丰电子、燕东微（总市值超过600亿元）和高新发展（房屋建设Ⅱ市值第2）。原有485家公司全部保留。

92家公司有247项年度预测变化，旧值、新值和变动比例见 annual_changes.csv。1464组年度与季度利润合计核对通过。新增公司的主营构成已补齐，109家外部研报补查均完成。

行业按同日申万公布市值排序。三列笔记、2026年利润预测存档、Q4锁定值、17条条件格式和29px行高均核验通过。新入选公司的11月27日历史存档留空。

## 2026-12-11 refresh

从12月4日表复制出新表并刷新至12月11日收盘。[飞书新表](https://my.feishu.cn/wiki/DlRmwrJOgiWIVhkWZtsc6h0Bnnd?sheet=WOAj2J)

共491家公司。新增蓝晓科技、孩子王、上海家化，保留原有488家公司。新增范围及入选原因见 additions.json。

54家公司有132项年度预测变化。年度利润与四个季度之和共核对1473组。旧值、新值及变动比例见 annual_changes.csv。

行业按当日申万公布市值排序，新增公司已补充主营构成。三列笔记、11月27日预测存档、Q4锁定值、18条条件格式和29px行高均已核验。新增公司的历史预测存档留空。

## 2026-12-15 refresh

从12月11日表复制出新表并刷新至12月15日收盘。[飞书新表](https://my.feishu.cn/wiki/DlRmwrJOgiWIVhkWZtsc6h0Bnnd?sheet=beOOmf)

共494家公司。新增洋河股份、深圳燃气、确成股份，保留原有491家公司。新增范围及入选原因见 additions.json。

46家公司有114项年度预测变化。年度利润与四个季度之和共核对1482组。旧值、新值及变动比例见 annual_changes.csv。

行业按当日申万公布市值排序，新增公司已补充主营构成。三列笔记、11月27日预测存档、Q4锁定值、18条条件格式和29px行高均已核验。新增公司的历史预测存档留空。

## 2026-12-18 refresh

从12月15日表复制出新表并刷新至12月18日收盘。[飞书新表](https://my.feishu.cn/wiki/DlRmwrJOgiWIVhkWZtsc6h0Bnnd?sheet=xx4bCA)

保留全部494家公司，无新增或移除。

32家公司有79项年度预测变化。年度利润与四个季度之和共核对1482组。旧值、新值及变动比例见 annual_changes.csv。

行业按当日申万公布市值排序。三列笔记、11月27日预测存档、Q4锁定值、18条条件格式和29px行高均已核验。

## 2026-12-30 refresh

从12月18日表复制出新表并刷新至12月30日收盘。[飞书新表](https://my.feishu.cn/wiki/DlRmwrJOgiWIVhkWZtsc6h0Bnnd?sheet=SIsO4b)

共499家公司。新增亿联网络、华翔股份、峨眉山Ａ、行动教育、国脉科技，保留原有494家公司。新增范围及入选原因见 additions.json。

78家公司有200项年度预测变化。年度利润与四个季度之和共核对1497组。旧值、新值及变动比例见 annual_changes.csv。

行业按当日申万公布市值排序，新增公司已补充主营构成。三列笔记、11月27日预测存档、Q4锁定值、18条条件格式和29px行高均已核验。新增公司的历史预测存档留空。
