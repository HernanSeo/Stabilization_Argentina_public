# Methodology

This note explains how the database is built: which programs it includes and how they are dated and classified, where each series comes from, and how the outcomes in the tables and figures are calculated. It is meant to be read by people. The code in `scripts/` does exactly what is described here. The full bibliography is in [REFERENCES.md](REFERENCES.md).

## 1. Purpose

The database puts Argentina's program of December 2023 next to the historical record of stabilization programs. It asks what usually happens to output, private consumption, real wages, the real exchange rate and inflation in the three years after a government launches a large stabilization program. It also asks whether the answer depends on the kind of program (a fiscal consolidation or an inflation stabilization) and on the exchange-rate regime chosen at launch (fixed or flexible).

## 2. Which programs are included

The database covers **173 programs launched between 1797 and 2024**. A program enters the list when a published source documents it as a deliberate, discrete policy package aimed at stopping inflation or correcting a large fiscal imbalance. The lists come from the following sources, and each row cites its own sources in the `sources` column of `data/episodes/episodes.csv`:

| Block | Programs | Where the list comes from |
|---|---|---|
| Latin America 1970-2020 | 46 | Palazzo, Rapetti & Waldman (2025), Tables 1, 2 and 7. This is the most systematic catalogue of stabilizations in chronic-inflation countries. |
| Post-communist transition, 1990-95 | 25 | Fischer, Sahay & Végh (1996), Table 1, which also gives the start date and the fixed or flexible regime. |
| Hyperinflations, 1797-2018 | 24 | Hanke & Krus (2013) for the list of hyperinflations, and Sargent (1982), Makinen (1984), Bomberger & Makinen (1983), Makinen & Woodward (1989) and others for the dating of the stabilization. |
| Other inflation stabilizations | about 35 | Country studies: Israel 1985, Turkey (1980, 1994, 1999, 2001, 2023), Latin America before 1970, Africa, Asia and recent cases such as Egypt, Ghana and Sri Lanka. |
| Post-war currency reforms | 3 | Dornbusch & Wolf (1990) and Casella & Eichengreen (1993): West Germany 1948, Italy 1947, Japan 1949. |
| Advanced-economy disinflations | 9 | The Volcker disinflation, the UK in 1975 and 1980, France 1983, Italy 1981, Spain 1977, Iceland 1990, New Zealand 1990, Canada 1991. |
| Fiscal-consolidation episodes | 32 | Devries et al. (2011), Giavazzi & Pagano (1990), and IMF program documents and the literature for crisis-era programs; see section 3.4. |

These blocks describe where the list of programs comes from. They are not the groups used in the tables and figures, which are defined by the rules in section 3.

### 2.1 Dating

Each program has a **start month** (`start_date`): the month the package was announced or took effect, as described in the cited sources. When the announcement and the first measures are in different months, the month the central measures (the new anchor, the currency reform or the budget) took effect is used.

The column `date_confidence` records how secure the date is:

- **high** (116 programs): the date is a law, a decree or an announcement with a precise date.
- **medium** (51): the sources agree on the month but the package was phased in.
- **low** (5): the sources disagree, or the date is inferred.
- **q_data** (1, Finland 1991): the start quarter was set from the quarterly fiscal data, because the narrative record lists measures spread over several budgets.

Outcomes are measured on two clocks:

- **Annual clock.** "Year 1" (`t0`) is the calendar year of the start month if the program began between January and September, and the following year if it began in October-December. A program launched in December 2023 therefore has 2024 as its year 1. The comparison year is `t0 - 1`, the last full year before the program. "Year 3" is `t0 + 2`.
- **Quarterly clock.** The **base quarter** is the quarter before the start quarter. For Argentina, December 2023 falls in 2023Q4, so the base quarter is 2023Q3. Horizons Q4, Q8 and Q12 are 4, 8 and 12 quarters after the base quarter, which are roughly the ends of years 1, 2 and 3. Figures show the path from 4 quarters before to 12 quarters after the base.

## 3. Classification of programs

Programs are grouped in two independent ways: by **type of program** (sections 3.1 and 3.2) and by **exchange-rate regime at launch** (section 3.3). Both type groups are defined by **standard rules from the literature**, applied mechanically to the same data for every program, so that no program is placed by judgment. The two type groups **overlap**: a program that stopped high inflation and also made a large fiscal adjustment, such as Argentina 2024, is in both. Every program also belongs to the "All programs" group.

The rules are applied in `scripts/build_database.py` (`classify_groups`), and the result is stored in `data/processed/episodes_full.csv` (columns `grp_*`) and `output/groups/group_membership.csv`.

| | Fiscal consolidations | Inflation stabilizations |
|---|---|---|
| Programs in the group | 96 | 98 |
| In both groups | 42 | 42 |
| Not classifiable (no data) | 34 | 9 |

21 programs are in neither group: inflation was below 40% and either the fiscal balance did not improve by 1.5% of GDP in any year or there are no fiscal data.

### 3.1 Fiscal consolidations (96 programs)

A program is a **fiscal consolidation** if, in its first three years (`t0` to `t0 + 2`), at least one of the following holds:

1. **Action-based.** The tax increases and spending cuts that governments legislated to reduce the deficit, as recorded by **Devries, Guajardo, Leigh & Pescatori (2011)**, add up to at least 1.5% of GDP. This IMF dataset covers 17 OECD countries in 1978-2009 and is built from budget documents and IMF, OECD and central-bank reports of the time. It measures what governments decided, not the change in the deficit, which also moves with the business cycle (`fc_devries_cum_t0_t2`).
2. **Outcome-based.** The fiscal balance improves by at least **1.5% of GDP in one year**. This is the threshold that **Alesina & Ardagna (2010)** use to define a large fiscal adjustment. The balance is the first one available, in this order (`grp_bal_measure`):
   - the OECD's **cyclically-adjusted primary balance**, which removes interest and the effect of the business cycle (OECD Economic Outlook; 25 of the 96);
   - the general-government **primary balance** (IMF WEO, from 1980; 33);
   - the general-government **overall balance** (WEO, then the Global Macro Database for earlier years; 38).

78 programs qualify through the balance only, 15 through both criteria and 3 through the Devries measures only (`grp_fiscal_basis`). The largest one-year improvement is in `grp_bal_max_1y_improve`.

Two caveats. Outside the OECD the balance is not cyclically adjusted, so a revenue windfall or a recovery can produce a 1.5-point improvement without deliberate tightening; in high-inflation countries, a fall in inflation also raises the real value of tax revenue (the Olivera-Tanzi effect). And 34 programs have no fiscal data at all, mostly before 1950 or in the transition economies of 1990-95; they are left out of the group rather than guessed. The 2024 update of the Devries dataset by Adler, Allen, Ganelli & Leigh, which extends it to 2020 and to Latin America, is not merged yet because the IMF publishes no data file for it.

**Argentina 2024** qualifies through the balance: the general-government primary balance improved by 4.9% of GDP in 2024.

### 3.2 Inflation stabilizations (98 programs)

A program is an **inflation stabilization** if either:

1. **High inflation.** Annual CPI inflation in the year before the program (`t0 - 1`) was **at least 40%**. This is the threshold **Bruno & Easterly (1998)** use for a high-inflation crisis, above which they find that growth falls sharply. If the annual figure is missing, 12-month inflation from monthly data before the start month is used instead (`grp_infl_pre`, `grp_infl_pre_src`).
2. **Hyperinflation.** The program started during a hyperinflation listed by **Hanke & Krus (2013)**, or within 12 months after it ended (`grp_hyper`; 38 programs). Hanke & Krus follow Cagan (1956) in defining hyperinflation as monthly inflation of at least 50%. One of these, Bulgaria 1991, had inflation below 40% in 1990, because its hyperinflation (February-March 1991) began in the start year. Three programs linked to a Hanke-Krus episode fall outside the timing rule and are not counted as hyperinflation stabilizations: Brazil 1989 and Tajikistan 1995 started before their episode began, and Bosnia and Herzegovina 1997 started four years after its episode ended. Brazil 1989 and Tajikistan 1995 are still in the group through the 40% rule.

The figures and tables split the group into **hyperinflations** (38) and **other high-inflation programs** (60).

One data value is treated as missing: Kyrgyzstan's 1992 inflation is −71% in both the Global Macro Database and the World Bank inflation database. That cannot be right in the year of price liberalization (the IMF reports +1,086% for 1993); it is most likely a break in the CPI index. Kyrgyzstan 1993 is therefore unclassified for inflation.

### 3.3 Fixed and flexible exchange rates

The exchange-rate regime is the **announced arrangement at launch** (`fx_arrangement`): the regime the program said it would follow, hand-coded from the program sources. The announced regime is the one that matters for the comparison, because a fixed exchange rate as the nominal anchor ("exchange-rate-based stabilization") is the central design choice the literature discusses (Kiguel & Liviatan, 1992; Calvo & Végh, 1999). The categories are grouped as follows:

| Group | Arrangements included | N | Idea |
|---|---|---|---|
| **Fixed** | dollarization, currency board, monetary union, fixed peg, commodity (gold or silver) standard, pre-announced crawling peg, crawling peg, crawling band, band | 106 | The program commits to a path for the nominal exchange rate, which becomes the anchor for prices. |
| **Flexible** | float, managed float | 63 | The exchange rate is not committed. The anchor, if there is one, is money, an inflation target or the budget. |
| Excluded | dual or multiple exchange rates; other | 4 | Argentina 1988, China 1950, Indonesia 1966 and Venezuela 2018 cannot be placed in either group. |

Crawling pegs and bands count as **fixed**, because they announce the path of the exchange rate, even though that path allows depreciation. Argentina's December 2023 program, with a pre-announced crawl of 2% a month, is therefore "fixed" under this definition.

**De facto cross-check.** Next to the announced regime, the database gives the de facto regime of **Ilzetzki, Reinhart & Rogoff** (IRR) for the month before launch and for 12 and 24 months after (`irr_*` columns). The IRR classification is based on what the exchange rate actually did, including parallel-market rates. The two often differ, and the reader should know this:

- Of the 95 announced-fixed programs with an IRR code 12 months after launch, 51 are de facto pegs or narrow crawls (IRR coarse codes 1-2). Another 37 are "freely falling" (code 5).
- IRR labels any regime with 12-month inflation above 40% as freely falling, whatever the announced arrangement. Many stabilizations are still above that threshold one year in, so the label partly reflects the inflation that the program had not yet brought down rather than the absence of a peg.
- For that reason the groups use the announced regime. The IRR codes are there for anyone who wants to regroup by de facto behaviour.

### 3.4 Descriptive labels (not used for the groups)

Each program also carries a hand-coded `category`, a short description of its historical context. It records how the literature describes the program, and it is **not** used to form the groups. The labels are:

| Sub-category | N | Definition | Main sources |
|---|---|---|---|
| **Chronic or high inflation** (`inflation_stabilization`) | 80 | Programs against inflation that was high (usually above 20-30% a year) and persistent, but not hyperinflation. Such inflation is typical of Latin America, Israel and Turkey from the 1970s to the 1990s: it lasts for years and is sustained by indexation. Examples are the Austral, Cruzado and Real plans, Convertibility, the Israeli plan of 1985 and the Turkish programs. | Palazzo, Rapetti & Waldman (2025); Kiguel & Liviatan (1992); Calvo & Végh (1999); Bruno et al. (1988); country studies |
| **Hyperinflation** (`hyperinflation_stabilization`) | 24 | Programs that ended a hyperinflation, defined by Cagan (1956) and Hanke & Krus (2013) as monthly inflation of at least 50% for at least one month. Examples are Germany 1923, Hungary 1946, Bolivia 1985, Peru 1990, Bulgaria 1997, Zimbabwe 2009 and Venezuela 2018. | Hanke & Krus (2013); Sargent (1982); Sachs (1986); Makinen and co-authors |
| **Post-communist transition** (`transition_stabilization`) | 25 | Stabilizations at the start of the transition from central planning, 1990-95, which came together with price liberalization and large changes in relative prices: Poland 1990, Czechoslovakia 1991, the Baltic states, Russia and other former Soviet republics. Their output falls cannot be attributed to the stabilization alone. | Fischer, Sahay & Végh (1996) |
| **Post-war currency reform** (`postwar_stabilization`) | 3 | Monetary reforms after the Second World War that removed a monetary overhang left by price controls, such as Germany's 1948 currency reform. | Dornbusch & Wolf (1990); Casella & Eichengreen (1993) |
| **Advanced-economy disinflation** (`advanced_disinflation`) | 9 | Deliberate reductions of moderate inflation (roughly 10-25%) in rich countries through a change in the monetary regime or an incomes agreement: Volcker, Thatcher, Mitterrand's "tournant de la rigueur", the Moncloa Pacts, the first inflation targets in New Zealand and Canada. | Sargent (1983); Goodfriend & King (2005); Britton (1991); central-bank documents |

The column `also_category` records a second label when one applies, for example a hyperinflation stabilization that was also a transition program.

The 32 programs labelled `fiscal_consolidation` entered the list from three sources: Devries et al. (2011), the largest multi-year consolidations in their record (Belgium 1982 and 1992, Italy 1992 and 2004, Netherlands 1982, Sweden 1994, Canada 1995, Spain 1982, 1992 and 2010, Finland 1991, Austria 1996, Portugal 2005, Ireland 2008, UK 2010); Giavazzi & Pagano (1990), the classic "expansionary austerity" cases (Denmark 1982, Ireland 1982 and 1987); and IMF program documents and the literature for crisis-era programs (UK 1976, Hungary 1995 and 2006, Argentina 2001, Latvia, Estonia and Lithuania 2008-09, Iceland 2008, Greece 2010, Romania 2010, Portugal 2011, Italy 2011, Cyprus 2013, Jamaica 2013). All but UK 1976 (a balance improvement of 1.3% of GDP) also meet the rule in section 3.1.

For the 46 Latin American programs, Palazzo et al. (2025) also classify the outcome as a failure, a temporary success or a lasting success (`outcome_palazzo`). The database applies their rules to every inflation program with monthly CPI (`outcome_rule_monthly`); see section 6.

## 4. Variables

All growth rates are computed **within a single source**: the database never compares a level from one source with a level from another. When the preferred source has no data for a year, the next source in the priority list is used, and the column ending in `_src` records which one. All cumulative changes are compounded from annual or quarterly growth rates.

### 4.1 Output (real GDP)

- **Annual:** real GDP growth from the World Bank WDI, then the IMF World Economic Outlook, then the Global Macro Database (mainly before 1960). For Argentina 2026 the WEO projection is used, and the figures mark it as an estimate.
- **Quarterly:** a real GDP index from four sources, in order of preference:
  1. the BIS long-run quarterly GDP panel (BIS Working Paper 1402), which is seasonally adjusted and has long histories for emerging markets;
  2. OECD Quarterly National Accounts;
  3. IMF Quarterly National Economic Accounts;
  4. Monnet & Puy (2019).

  The index is rebased to 100 in the base quarter and must come from one continuous source segment over the window.

### 4.2 Private consumption

Private consumption is household final consumption expenditure, at constant prices.

- **Annual:** WDI household final consumption at constant prices (NE.CON.PRVT.KD). When WDI has no data, the Global Macro Database's household consumption is deflated by the GDP deflator, and annual changes larger than 50% are dropped as implausible.
- **Quarterly:** OECD Quarterly National Accounts, households plus non-profit institutions serving households, in chain-linked volumes, seasonally adjusted. The next source is IMF QNEA private consumption, used **only when the IMF reports it seasonally adjusted**. Unadjusted series produce a saw-tooth pattern that would swamp the effect of the program.

### 4.3 Real wages

Real wage data are only annual. No source covers all countries, so four are combined, in this order:

1. **OECD Economic Outlook, compensation per employee** for the whole economy, deflated by the CPI. Covers OECD countries from the 1960s or 1990s. It includes employers' social contributions, so it measures labour cost per worker rather than take-home pay.
2. **ECLAC CEPALSTAT, real average wage** in the formal sector. Covers Latin America from 2014.
3. **Astorga (2017)**: the average real wage, weighted by the economically active population, for Argentina, Brazil, Chile, Colombia, Mexico and Venezuela, 1900-2011. This source covers most Latin American programs before 2014.
4. **IDB Latin Macro Watch**: a real wage index, CPI-deflated, from the 1990s.

Growth is computed only between consecutive years of the same source. Within a three-year window the source may change from one year to the next, and `real_wage_src` lists every source used. Real wages are available for **73 programs** at year 3. Still missing: Bolivia, Nicaragua, Peru, Ecuador, Uruguay before 1990, Costa Rica, the Dominican Republic, Guatemala and Venezuela 2018. Argentina's 2026 wage is not published yet, so Argentina is shown at year 2.

### 4.4 Real exchange rate

The real exchange rate is the **bilateral real exchange rate against the US dollar**:

> RER = (local currency per US dollar) x (US CPI) / (domestic CPI)

An **increase is a real depreciation**: the country becomes cheaper relative to the United States. A fall is a real appreciation. Exchange-rate-based stabilizations typically produce an appreciation, because inflation falls more slowly than the rate of devaluation.

- **Monthly** data are the IMF nominal exchange rate (period average) and the monthly CPI described in 4.5. The quarterly RER is the average of the three months of the quarter, and all three months must come from the same CPI segment.
- **Annual** changes use the average of at least 10 monthly observations. When monthly data are missing, they are computed from the annual average exchange rate and annual CPI inflation.
- **Guards** remove currency redenominations that the sources do not flag. An annual change by a factor of more than 5, or less than one fifth, is dropped. A quarterly path is cut where the RER jumps by a factor of more than 4 from one quarter to the next.

The measure is bilateral against the dollar, not trade-weighted. For euro-area members it therefore moves mostly with the euro-dollar rate, and the reader should keep that in mind for the fiscal-consolidation group.

### 4.5 Inflation

- **Monthly CPI** comes from four sources, in this order:
  1. the World Bank Global Inflation Database (Ha, Kose & Ohnsorge, 2023);
  2. IMF CPI;
  3. the BIS long CPI series;
  4. the IMF historical spliced CPI.

  The sources are chained by month-on-month changes, so a series can switch source without a level break. A single missing month is bridged by splitting the two-month change evenly between the two months. The October 2025 US CPI, not published during the government shutdown, is the main case.
- **Quarterly inflation** is year-on-year: the average CPI of the quarter over the average CPI of the same quarter a year earlier, with both from the same chained segment.
- **Annual inflation** is the change in the annual-average CPI: WDI, then WEO, then the Global Macro Database. The tables report inflation in the year before the program (`t0 - 1`) and in year 3 (`t0 + 2`).

### 4.6 Other variables used in the tables

- **Unemployment rate**, annual: WEO (national definitions), then WDI national, then WDI ILO-modelled, then the Global Macro Database. The tables show the change in percentage points from `t0 - 1` to `t0 + 2`.
- **Real public spending**, annual: general-government total expenditure (WEO, then the Global Macro Database), deflated by the CPI. The table reports the largest fall relative to `t0 - 1` within years 1-3. It is a proxy: it covers all levels of government and includes interest.

## 5. How the tables and figures are calculated

The tables and figures are made by `scripts/make_groups.py` and saved in `output/groups/`.

**Quarterly data first, annual data otherwise.** For GDP, private consumption, the real exchange rate and inflation, the main table is quarterly (`table_quarterly`), at 4, 8 and 12 quarters after the base quarter. A program enters a quarterly statistic only if it has quarterly data for at least four quarters after the base. Many older or poorer-country programs have no quarterly national accounts, so the annual table (`table_annual`) is kept alongside it. It covers almost every program for the same variables and is the only source for real wages and unemployment. The two tables are never mixed in one statistic: each number is either fully quarterly or fully annual. Coverage is:

| Variable | Quarterly (programs) | Annual (programs, year 3) |
|---|---|---|
| Real GDP | 100 | 166 |
| Private consumption | 53 | 148 |
| Real exchange rate | 104 | 131 |
| Inflation | 139 | 167 |
| Real wages | n/a | 73 |
| Unemployment | n/a | 138 |

**Statistics.** Each cell shows the **median** across the programs in the group, with the number of programs in parentheses. The median is used because inflation and exchange-rate changes in hyperinflations are so extreme that they dominate any mean. The CSV versions also give the mean. **Argentina is excluded from every group statistic** so that it is compared with the historical record, not with itself.

**Figures.** Each variable has two figures: `*_all` shows all programs in one panel, and `*_groups` splits them into four panels (fiscal consolidations, inflation stabilizations, fixed and flexible exchange rate) on the same vertical scale.

- Each panel shows:
  - each program in light grey;
  - the group median as a dashed dark line, drawn where at least five programs have data;
  - Argentina in black, in every panel.
- **Annual figures** (`fig_a_*`) plot the cumulative change from `t0 - 1` (= 0) to years 1, 2 and 3. Argentina's values that depend on 2026 estimates are drawn with hollow markers.
- **Quarterly figures** (`fig_q_*`) plot an index (base quarter = 100) from 4 quarters before to 12 quarters after the base.
- **Inflation** is shown mainly **relative to each program's own starting level** (`fig_*_infl_relative_*`): inflation divided by the same program's inflation in the base period (base quarter, or `t0 - 1` for annual data), × 100. This puts programs with very different inflation on one linear axis and shows whether inflation rose or fell after launch. Programs with base inflation below 5% are left out. The axis is cut at 300, and each panel title counts the programs that run off the top.
- Two further views of inflation are also produced:
  - `fig_*_infl_all` / `fig_*_infl_groups`: inflation levels on a scale that is linear below 10% and logarithmic above, so that a 5% advanced-economy disinflation and a hyperinflation fit in the same panel.
  - `fig_*_infl_nohyper`: inflation levels on a linear axis cut at 500%. The 38 programs that ended a Hanke-Krus (2013) hyperinflation (section 3.2) are moved to a panel of their own with a log scale.
- **The real exchange rate** is plotted as an index (base = 100) on a logarithmic scale, so a real depreciation that doubles the index and an appreciation that halves it are the same distance from 100, and a few hyperinflation cases do not squash the rest.

The same series are also drawn as single clouds without the group split, in the format of the GDP figures (`output/fig_rer_*`, `output/fig_infl_*`, next to `fig_gdp_*`, `fig_cons_*`, `fig_unemp_annual` and `fig_realwage_annual`).

**Argentina's data.**

- Quarterly GDP and consumption run to 2026Q2, which is quarter 11 after the base. Argentina's Q12 cell therefore shows quarter 11, marked with an asterisk.
- Monthly CPI and the exchange rate run to October 2026, so Argentina's quarterly RER and inflation are complete to Q12.
- **Argentina 2026.** The annual figures draw Argentina's 2026 values (year 3) with hollow markers and a dashed line when they are forecasts:

  | Variable | 2026 value | Source |
  |---|---|---|
  | Real GDP growth | +2.1% | IMF World Economic Outlook, October 2026, projection |
  | CPI inflation (annual average) | 32.5% | IMF World Economic Outlook, October 2026, projection |
  | Unemployment rate | 7.6% | IMF World Economic Outlook, October 2026, projection |
  | General-government spending (% of GDP) | 30.5% | IMF World Economic Outlook, October 2026, projection |
  | Real private consumption growth | +5.5% | Global Macro Database, September 2026 release (its own compilation of forecasts) |
  | Real exchange rate | | **Actual data**: average of January-October 2026 monthly exchange rates and CPIs (IMF), drawn as a solid point |
  | Real wages | none | Not yet published; the latest value is 2025 (ECLAC CEPALSTAT) |

  The WEO was downloaded on 9 December 2026 from the IMF data service, which returns the latest edition. The IMF publishes the WEO in April and October, so this is the October 2026 edition. The download carries no edition label, only an internal dataflow version (9.0.0).
- **The quarterly figures contain no forecasts.** Real GDP (BIS quarterly GDP panel) and private consumption (OECD national accounts) run to 2026Q2. Monthly CPI and the exchange rate (IMF) run to October 2026.

**Files.**

- `scripts/export_overleaf.py` copies the group figures and tables into a LaTeX project (`overleaf/`: `main.tex`, `figures.tex`, `figures/`) for Overleaf.

- `paths_quarterly.csv` and `paths_annual.csv` contain every value plotted.
- `group_membership.csv` lists every program and the groups it belongs to.

## 6. Validation

- **Palazzo et al. (2025) classification.** The database's monthly CPI and dating reproduce their failure, temporary and lasting classification for 38 of their 39 classifiable programs. The exception is Argentina 2016, where the CPI series differ during the 2016 statistical blackout at INDEC.

## 7. Limitations

- **Selection.** The list is a census of documented programs, not a random sample. Failed or abandoned programs are included when the literature records them, as Palazzo et al. do systematically for Latin America, but they are less well documented elsewhere.
- **The fiscal rule uses actual balances outside the OECD.** These move with the cycle, commodity prices and inflation, so some programs enter the fiscal group because revenue rose rather than because policy tightened (section 3.1).
- **Groups are descriptive, not causal.** The outcomes reflect everything else that happened at the same time: the global cycle, terms of trade, wars, the transition from planning. A difference between fixed and flexible regimes, or between fiscal consolidations and inflation stabilizations, is a difference in typical experience, not the effect of the choice.
- **Composition differs across variables.** Real wages and quarterly private consumption cover far fewer programs than GDP and inflation, and they over-represent OECD and Latin American countries. A group median for real wages and one for GDP are not based on the same programs.
- **The real exchange rate is bilateral against the dollar.** A trade-weighted measure would be better for countries whose trade is mainly with Europe.
- **Pre-1940 programs** have annual data only, mostly from the Global Macro Database, and no IRR regime code.
- **Dates** marked `medium` (51) or `low` (5) in `date_confidence` are less certain. A one-month error moves the base quarter when it crosses a quarter boundary, and moves year 1 when it crosses the September/October cutoff. Every source is now a specific document, except Gaspari (1990) for Yugoslavia 1990, whose exact title is still to be confirmed (`verified = N`).
