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

Two caveats. Outside the OECD the balance is not cyclically adjusted, so a revenue windfall or a recovery can produce a 1.5-point improvement without deliberate tightening; in high-inflation countries, a fall in inflation also raises the real value of tax revenue (the Olivera-Tanzi effect). And 34 programs have no fiscal data at all, mostly before 1950 or in the transition economies of 1990-95; they are left out of the group rather than guessed.

**Argentina 2024** qualifies through the balance: the general-government primary balance improved by 4.9% of GDP in 2024.

**Adler, Allen, Ganelli & Leigh (2024).** This IMF update of the Devries dataset extends it to 2020 and adds 14 Latin American and Caribbean economies for 1989-2020, building on Carriere-Swallow, David & Leigh (2021).
- **Source.** The IMF publishes no data file. The measures are listed in the paper's Annex Table A2 (82 cases, total, tax and spending, % of GDP), which is an image in the PDF. The table is transcribed in `data/episodes/ref_adler2024_tableA2.csv`. The build checks that it has 82 cases in 14 economies and that total = tax + spending in every row. Years without a case are zero.
- **Columns.** `fc_adler_tax`, `fc_adler_spend` and `fc_adler_total` in the annual panel; summed over `t0` to `t0 + 2` in `fc_adler_cum_t0_t2`.
- **Not used:** Table A1, the OECD part. For 1978-2009 it is the Devries data. For 2010-2014 it follows Alesina et al. (2018), the same source as the AFG plans below. Its new cases (2015-2020, and the Netherlands 2010-2014) fall in no program window.
- **Used for the composition, not yet for the group rule.** In the narrative test of the fiscal-consolidation rule, Adler would add one program, Ecuador 1992 (2.2% of GDP, mostly taxes). The other programs it reaches 1.5% for (Argentina 2016 and 2018, Jamaica 2013) already qualify through the balance.
- **Many balance-based programs have no recorded measures.** Several Latin American programs that qualify only through the balance have no deficit-driven measures in Adler over `t0` to `t0 + 2`: Brazil 1989, 1990, 1991 and 1999, Mexico 1995, Argentina 2001 and 2002, and the Dominican Republic 1990. This is consistent with the caveat above: their balance improvements likely came from other sources, such as lower inflation raising real revenue, or windfalls.

**Alesina-Favero-Giavazzi fiscal plans.** The fiscal-plans dataset of **Alesina, Favero & Giavazzi (2019)** rebuilds the Devries measures as multi-year plans for 16 OECD countries and extends them to **2014**.
- **What the dataset records.** For each country and year it gives:
  - unanticipated measures;
  - measures taking effect that were announced earlier;
  - measures announced for later years;
  - each plan's type: **expenditure-based (EB)** if spending cuts are its larger component, **tax-based (TB)** if tax increases are.
- **What the database uses.** It uses the measures taking effect in each year (`fc_afg_tax`, `fc_afg_spend`, `fc_afg_total` in the annual panel; summed over `t0` to `t0 + 2` in `fc_afg_cum_t0_t2`), and the plan types in the window (`fc_afg_plan_types`).
- **Consistency with Devries.** In the years both datasets cover, AFG's yearly totals and Devries' have a correlation of 0.98.
- **The group rule is unchanged.** Every program whose AFG measures reach 1.5% of GDP is already a fiscal consolidation. This includes the four crisis-era programs after 2009 that qualify only through the balance: Spain 2010, the United Kingdom 2010, Portugal 2011 and Italy 2011. AFG confirms them with narrative measures of 2.3% to 14% of GDP.

**Composition: spending-based or tax-based** (`fc_composition`, `scripts/make_fiscal_composition.py`).
- **Which programs get a label.** A program is labeled only if its narrative measures add up to at least 1.5% of GDP over `t0` to `t0 + 2`. The measures come from AFG, else Devries, else Adler et al. (2024) for Latin America.
- **How the label is set** (`fc_composition_basis`):
  - **AFG plan type**, when every AFG plan in the window has the same type (12 programs).
  - **AFG measures**, when the window contains plans of both types: the larger component of the measures taking effect over `t0` to `t0 + 2` (9 programs). Belgium 1992 is an exact tie (50% spending) and is counted as tax-based.
  - **Devries measures** or **Adler measures**, when AFG does not cover the program: the same rule on their tax and spending components (Devries: the Netherlands 1982; Adler: Argentina 2016 and 2018, Ecuador 1992, Jamaica 2013).
- **Result.** 26 programs are labeled. The comparison uses the 25 that are in the fiscal-consolidation group: 18 spending-based (including Argentina 2016 and 2018) and 7 tax-based (including Jamaica 2013). Ecuador 1992 (tax-based) is left out of the comparison until the group rule uses Adler.
- **Budget data cannot replace the narrative label.** A label based on the change in spending and revenue as a share of GDP agrees with the narrative one in only 12 of 21 OECD programs. Spending as a share of GDP rises in recessions even when governments cut, as in Finland 1991, where the ratio rose 17 points while legislated cuts were 4.5% of GDP. So no label is given to programs without narrative data.
- **Argentina 2024** has no narrative data. Its adjustment is unambiguous in the budget: general-government spending fell 6.3% of GDP in 2024 and revenue also fell (0.6% of GDP), while real GDP fell only 1.3%. It is compared with the spending-based group.
- **Measure of size.** The narrative datasets measure cuts against the planned path of spending, so real spending often kept growing: the median largest fall in real spending among the spending-based programs is 1.2%, against Argentina's 21.8%.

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

**Formal or informal?** The sources differ:
- ECLAC's series covers **formal** wages only: its notes say "the indicator corresponds to the wages for the formal sector".
- Argentina's ECLAC footnotes add "private sector" and "average salary index", deflated by the official CPI. So **Argentina's real-wage change refers to formal private-sector employees** and says nothing about informal wages.
- The OECD series covers all employees in the national accounts, which in principle include undeclared work, but not the self-employed.
- Astorga (2017) is built from occupational wage rates and does not separate formal from informal work.

Of the 78 programs with any real-wage data, 43 use the OECD, 31 Astorga, 3 ECLAC and 1 the IDB.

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

### 4.7 Value added and jobs by sector

These series show which parts of the economy grow or shrink after a program. They are built by `scripts/make_sectors.py`, and the outputs are in `output/sectors/`.

**Sectors.** Each source is mapped to six sectors defined by ISIC letters. The sectors are the same in every source, except for one detail noted below.

| Sector | ISIC | Group |
|---|---|---|
| Agriculture, forestry and fishing | A-B (rev. 3) / A (rev. 4) | Tradable |
| Mining and utilities (electricity, gas, water) | C, E (rev. 3) / B, D-E (rev. 4) | Tradable |
| Manufacturing | D (rev. 3) / C (rev. 4) | Tradable |
| Construction | F | Nontradable |
| Trade, transport, hotels and restaurants, communication | G-I (rev. 3) / G-J (rev. 4) | Nontradable |
| Other services: finance, real estate, business services, public administration, education, health, personal services | J-P (rev. 3) / K-U (rev. 4) | Nontradable |

**Tradable and nontradable.** The split follows **Kehoe & Ruhl (2009)**. Following Stockman & Tesar (1995) and Betts & Kehoe (2001), they define agriculture, mining and manufacturing as the traded-goods sector and construction and services as the nontraded sector. Kehoe & Ruhl used it to study the sectoral reallocation after Mexico's 1994-95 crisis. Utilities (electricity, gas and water) are counted as tradable here. The UN and OECD data publish them only together with mining and manufacturing, so they cannot be separated. They are typically 1-3% of value added (median 2.2% in the ETD countries; 1.7% in Argentina).

**Real value added.** Each sector's real value added is indexed to the base period (= 100). Tradables and nontradables are fixed-weight (Laspeyres) volume indices: each sector's index is weighted by its share of value added at current prices in the base period. Annual weights come from `t0 - 1`, and quarterly weights from the four quarters ending in the base quarter. This avoids adding up constant-price levels, which do not sum when the national accounts are chain-linked. Tradables are built from agriculture plus the reported mining-manufacturing-utilities total. Mining and utilities on their own are that total minus manufacturing, and are left out when the subtraction gives a non-positive number.

**Jobs.** Persons employed (jobs, for Argentina) in each sector. Tradable and nontradable jobs are simple sums.

**Sources.** All years of a program's window come from one source. Among the sources that cover the program, the one with the most years (or quarters) after the base is used. Ties go to the first source in the order below.

| Series | Order of sources | Programs |
|---|---|---|
| Annual real value added | UN National Accounts Main Aggregates (constant 2020 and current prices, 1970-2024) → GGDC/UNU-WIDER Economic Transformation Database, linked series (constant 2015 and current prices; reaches back to the 1950s for its 51 countries) → INDEC | 149 (142 UN, 6 ETD, 1 INDEC) |
| Annual jobs | ETD linked series (to 2018) → GGDC 10-Sector Database (to 2010-12; used for Western Europe, the United States and Venezuela) → OECD quarterly national accounts, annual average → Eurostat, annual average → INDEC | 86 |
| Quarterly real value added | OECD quarterly national accounts by activity → Eurostat (`namq_10_a10`) → INDEC | 26 |
| Quarterly jobs | OECD quarterly employment by activity → Eurostat (`namq_10_a10_e`) → INDEC | 24 |

**Argentina.** The UN series ends in 2024, so Argentina's annual path comes entirely from INDEC: value added at 2004 prices (Cuadro 3) and at current prices (Cuadro 4) of `sh_VBP_VAB`, and jobs (puestos de trabajo) from the income-generation account (`serie_cgi`). Annual values are calendar-year totals (value added) or averages (jobs) of the quarterly data. Year 2 is 2025, and year 3 (2026) is not yet available. INDEC's quarterly series are not seasonally adjusted. The database adjusts them with **STL** (Cleveland et al. 1990), applied robustly to the logarithm of each series over its full sample (value added from 2004, jobs from 2016). The OECD and Eurostat series are used seasonally adjusted as published. Where a country has only unadjusted data, the same STL adjustment is applied.

**Formal and informal jobs.** The job counts above include informal work in every source:
- INDEC's jobs are the sum of registered wage employees, unregistered wage employees and non-wage jobs (own-account workers, employers and family workers).
- The ETD and the 10-Sector Database count persons engaged.
- The OECD and Eurostat use national-accounts employment.

Argentina is the only program with a formal/informal split. `fig_arg_jobs_formality` shows its three types of job, all sectors and tradable and nontradable, quarterly and seasonally adjusted with STL.

For comparison, the OECD and Eurostat publish employees and self-employed by activity (`SAL` and `SELF`; `SAL_DC` and `SELF_DC`). `fig_q_emp_status_all` and `table_jobs_status_quarterly` compare these with Argentina's wage employees and self-employed. These are national-accounts totals that do not separate formal from informal work, so the comparison is between wage employment and self-employment, not between formal and informal work. It covers 23 programs for employees and 21 for the self-employed, mostly European, including Argentina 2016 and 2018 from INDEC.

**Informality rates from household surveys** (`scripts/make_informality.py`). Two sources measure informality directly, from labour-force and household surveys:
- **ILOSTAT**, indicator `EMP_NIFL_SEX_RT_A`: informal employment as a percentage of total employment, following the ICLS definitions (17th and 21st conferences), total of both sexes. Only survey-based observations are used (source codes `BA`, `BB`, `BX`). The ILO's modelled estimates (`XA`) are excluded because they are imputed, partly from other countries.
- **SEDLAC** (CEDLAS and World Bank), Latin America only. **Legal definition**: wage employees without the right to a pension, as a percentage of wage employees (sheet `informal_2`). **Productive definition**: wage employees in firms with fewer than 5 workers, non-professional self-employed and zero-income workers, as a percentage of all workers (sheet `informal_1`). The tables use the `Total` column (all ages). Argentina's EPH semester values are averaged to calendar years.

The rules for both sources:
- **Base year:** `t0 - 1`; if that year is missing, the latest of `t0 - 2` and `t0 - 3`.
- **End year:** the latest of `t0 + 1` and `t0 + 2`. Annual surveys rarely reach year 3, and Argentina's last year is 2025 (`t0 + 1`).
- **Same series:** base and end come from the same survey (an ILOSTAT source code, or a SEDLAC survey segment; SEDLAC starts a new segment whenever the survey changes). ILOSTAT observations flagged as a series break (`obs_status = B`) between the two years exclude the program.
- **Pre-program change:** the change over the same number of years ending in the base year, under the same rules. If that starting year is missing, the year before is used and the change is rescaled to the same span.

Coverage is 18 programs in ILOSTAT (Egypt 2024 is excluded for a series break), 16 in the SEDLAC legal series and 11 in the productive series. ILOSTAT's comparison programs are mostly European, and their informality levels (EU Labour Force Survey) are far below those of emerging economies, so only changes are compared. SEDLAC's programs are mostly Argentine and Brazilian ones before 2000. Several of them overlap and share survey years: for example, Argentina 1990 and 1991 both compare 1988 with 1992. Argentina 2024's pre-program change starts in 2021, when informal jobs had not yet recovered from the pandemic, so it overstates the underlying trend. The results are in `fig_informality_programs` and `data/processed/informality_changes.csv`.

**Pre-program trend.** The annual figures also show the three years before the base year (`t0 - 4` to `t0 - 1`). Structural change moves employment from agriculture and industry into services in almost every country. A fall in tradable relative to nontradable jobs after a program is therefore informative only when compared with the same ratio before the program.

**Figures and tables** (`output/sectors/`):

- `fig_{a,q}_{va,emp}_tn_all`: tradables and nontradables, all programs, in two panels.
- `fig_{a,q}_{va,emp}_rel_all` and `_rel_groups`: the ratio of tradables to nontradables (base = 100), for all programs and by group. Above 100, tradables grew faster than nontradables, or fell less.
- `table_sectors_annual` (year 2 against `t0 - 1`, because Argentina's data end in 2025) and `table_sectors_quarterly` (Q8): group medians for the six sectors, tradables, nontradables and their ratio, for value added and jobs. A median is shown only when at least five programs have data.
- `fig_arg_jobs_formality`, `fig_q_emp_status_all` and `table_jobs_status_quarterly`: jobs by type of employment (see above).
- `fig_informality_programs`: change in the informality rate, in percentage points, after and before each program (ILOSTAT and SEDLAC; see above).
- `data/processed/sector_paths_annual.csv` and `sector_paths_quarterly.csv`: every program's values, with the source used. Measures: `va` (real value added), `emp` (jobs), `sal` (wage employees), `self` (self-employed), and for Argentina `reg` and `unreg` (registered and unregistered wage employees).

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
- **Sector data.**
  - Quarterly sector data cover only 26 programs, mostly in Europe and the OECD. The annual series cover far more.
  - The ETD's employment series end in 2018, so programs after 2016 get annual jobs only from the OECD, Eurostat or INDEC.
  - Informality rates from household surveys cover 18 programs (ILOSTAT) and 16 Latin American programs (SEDLAC). No group medians are computed, and the comparison is program by program.
  - In the ETD, communication is part of business services ("other services"); in the UN and OECD data it is in "trade, transport, hotels and communication".
  - Utilities are counted as tradables (section 4.7).
  - Argentina's base year, 2023, had a severe drought, so part of the rise in its agricultural value added in 2024-25 is a recovery.
- **The real exchange rate is bilateral against the dollar.** A trade-weighted measure would be better for countries whose trade is mainly with Europe.
- **Pre-1940 programs** have annual data only, mostly from the Global Macro Database, and no IRR regime code.
- **Dates** marked `medium` (51) or `low` (5) in `date_confidence` are less certain. A one-month error moves the base quarter when it crosses a quarter boundary, and moves year 1 when it crosses the September/October cutoff. Every source is now a specific document, except Gaspari (1990) for Yugoslavia 1990, whose exact title is still to be confirmed (`verified = N`).
