# Stabilization programs database

In 2023Q4 Argentina started a stabilization period after several years of fiscal expansive policies financed with seignorage collection, when the share of government spending (consolidated) reached about 47% of GDP from 2020 to 2023, while the average 1980-2004 was about 30%.

Three years after starting, I want to answer the following question: How does Argentina's December 2023 program compare with other stabilization programs? In order to produce an aggregate evaluation of the program I compare it with other historical episodes. 

This repository collects data from **173 stabilization programs launched between 1797 and 2024**. These interventions include inflation and hyperinflation stabilizations, post-communist transitions, post-war currency reforms, advanced-economy disinflations and large fiscal consolidations. For every program, I collect data on real output growth, private consumption, real wages, the real exchange rate and inflation over the three years after launch. It also compares two kinds of program (fiscal consolidations and inflation stabilizations) and two exchange-rate regimes at launch (fixed and flexible).

- **How it is built:** [METHODOLOGY.md](METHODOLOGY.md) explains the selection, dating and classification of programs. I include also the source for each series and a description of the calculations of the outcomes.
- **Bibliography:** [REFERENCES.md](REFERENCES.md) lists all the papers and dataset used, including links.

This repository was build with the assistance of Claude (Anthropic).

![Argentina 2024 vs the historical record](output/comparison_table.png)

## Contents

1. [How to read the figures](#how-to-read-the-figures)
2. [Output](#1-output-real-gdp)
3. [Private consumption](#2-private-consumption)
4. [Real wages](#3-real-wages)
5. [Real exchange rate](#4-real-exchange-rate)
6. [Inflation](#5-inflation)
7. [Programs with a similar spending cut](#6-programs-with-a-similar-spending-cut)
8. [Summary tables](#summary-tables)
9. [The database](#the-database)
10. [Data sources](#data-sources)
11. [Validation](#validation)
12. [About this repository](#about-this-repository)
13. [Known gaps](#known-gaps-and-next-steps)
14. [License](#license)

## Description of the repository

I study the evolution of a few macroeconomic aggregates around the beginning of the programs. For each variable, I present two figures. The first figure shows **all programs** together. The second splits them into four groups: two types of program and two exchange-rate regimes. The types are defined by standard rules from the literature, applied to the same data for every program, and a program can belong to both:

- **Fiscal consolidations** (96 programs): the program includes a large fiscal adjustment. Either the legislated measures recorded by Devries, Guajardo, Leigh & Pescatori (2011) add up to at least 1.5% of GDP over years 1-3, or the fiscal balance improves by at least 1.5% of GDP in at least one of years 1-3. The 1.5% threshold for a large fiscal adjustment is from Alesina & Ardagna (2010). The balance used is the OECD's cyclically-adjusted primary balance where available, otherwise the general-government primary balance, otherwise the overall balance. 34 programs have no fiscal data and are left out of this group: 13 before 1950 and most of the transition economies of 1990-95.
- **Inflation stabilizations** (98 programs): inflation was at least 40% in the year before the program, the threshold Bruno & Easterly (1998) use for a high-inflation crisis, or the program started during a hyperinflation listed by Hanke & Krus (2013) or within 12 months of its end.
- **Fixed exchange rate** (106 programs): the program announced a peg, a currency board, a monetary union, or a crawling peg or band. Argentina's 2% monthly crawl falls in this group.
- **Flexible exchange rate** (63 programs): the program announced a float or a managed float.

42 programs are in both type groups, among them **Argentina 2024**: inflation was 133% in 2023, and the primary balance improved by 4.9% of GDP in 2024. 21 programs are in neither: they started with inflation below 40% (or have no inflation data) and either made no large fiscal adjustment (the advanced-economy disinflations, for example) or have no fiscal data (see [METHODOLOGY.md](METHODOLOGY.md#32-inflation-stabilizations-98-programs)). The exchange-rate split is a separate classification: every program except the 4 with dual or multiple exchange rates is in one regime group. The rules are explained in [METHODOLOGY.md §3](METHODOLOGY.md#3-classification-of-programs).

In every panel:
- each grey line is one program;
- the dashed line is the median, drawn where at least five programs have data;
- the black line is Argentina 2024, which is never included in any median.

The number in parentheses indicates the number of programs for which we have data.

**Timing:**
- **Quarterly figures** are indexed to 100 in the **base quarter**, the quarter before the program starts. For Argentina this is 2023Q3. The dotted line marks the start.
- **Annual figures** measure change from the year before the program. Year 1 is the start year if the program began in January–September, and the next year otherwise.

**Argentina's 2026 values (year 3) in the annual figures are partly forecasts.** They are drawn with hollow markers and a dashed line:
- GDP, inflation, unemployment and government spending come from the **IMF World Economic Outlook, October 2026**;
- private consumption comes from the **Global Macro Database, September 2026 release**.

The annual real exchange rate for 2026 is **actual data**, the January–October 2026 average, so it is drawn as a solid point. Real wages for 2026 are not yet published. The quarterly figures contain no forecasts: GDP and consumption run to 2026Q2, and inflation and the exchange rate to October 2026. Details are in [METHODOLOGY.md](METHODOLOGY.md#5-how-the-tables-and-figures-are-calculated).

Quarterly data are used whenever they exist. Real wages are annual only. Annual versions of every figure are in `output/groups/fig_a_*`.

## 1. Output (real GDP)

First, notice in the previous table that Argentina's consolidation was about 3 times larger than the mean and median consolidation in the sample. Second, notice that before the intervention, Argentina's GDP was falling.

In this context, Argentina's recession was deeper at the start than the median program's, and its recovery accelerated after three quarters, converging to the median. Real GDP fell almost 5% by the third quarter, then recovered to about 3% above the base by 2026Q2. The median program stands 5% higher after three years.

By quarter 8 Argentina's GDP was 2.0% above the base. That is close to the median **fiscal consolidation** (+2.8%) and well below the median **inflation stabilization** (+5.2% by quarter 8, +9.2% by quarter 12). GDP paths under fixed and flexible regimes look alike.

Overall, each of these cases resembles very closely the aggregate. There is no evidence that suggests that Argentina's stabilization program was more painful (in the aggregate) than the typical one.

![Real GDP, all programs](output/groups/fig_q_gdp_all.png)

![Real GDP by type of program and exchange-rate regime](output/groups/fig_q_gdp_groups.png)

<sub>Annual version: [all programs](output/groups/fig_a_gdp_all.png), [by group](output/groups/fig_a_gdp_groups.png).</sub>

## 2. Private consumption

Consumption shows a similar story. It was stable before the program and then fell harder than GDP: 7% by the third quarter. It then rebounded strongly to 5–7% above the base in the second year, above the median of every group. The median program shows almost no change in consumption over three years.

Quarterly consumption data exist for only 53 programs, mostly OECD countries and recent emerging markets. The annual version covers 148.

![Real private consumption, all programs](output/groups/fig_q_cons_all.png)

![Real private consumption by type of program and exchange-rate regime](output/groups/fig_q_cons_groups.png)

<sub>Annual version: [all programs](output/groups/fig_a_cons_all.png), [by group](output/groups/fig_a_cons_groups.png).</sub>

## 3. Real wages

Real wages are available only at annual frequency, I could not find a quarterly source that covers enough programs. In Argentina, real wage fell 6% in 2024, larger than the median but not among the largest ones, and recovered most of the loss in 2025. Specially in the context of stabilization programs or fiscal consolidations, in 2025 was a notch above the mean (recall that the fiscal adjustment in the case of Argentina was much larger than typical consolidation).

Falls in real wages are common after stabilizations. The medians by year 3 are:
- −3.7% after fiscal consolidations (50 programs);
- −1.8% after inflation stabilizations (27 programs), and −6% after hyperinflations (only 5 programs);
- −3.2% under flexible exchange rates;
- roughly flat (+0.8%) under fixed exchange rates.

Coverage is 73 programs, mostly OECD and Latin American.

![Real wages, all programs](output/groups/fig_a_wage_all.png)

![Real wages by type of program and exchange-rate regime](output/groups/fig_a_wage_groups.png)

## 4. Real exchange rate

An ongoing discussion is by how much the stabilization program used an appreciated exchagne rate as nominal anchor. The real exchange rate is measured against the US dollar: the nominal rate × US CPI / domestic CPI. **A rise is a real depreciation.** It is plotted on a log scale, so a doubling and a halving are the same distance from 100.

Argentina's real exchange rate jumped with the December 2023 devaluation and then **appreciated**. It ended about 12% below the base after three years. In the median program the real exchange rate *depreciates* by about 5% after three years, and by about 9% after fiscal consolidations. After inflation stabilizations it typically *appreciates*: the median is −14% by quarter 12, close to Argentina's path.

The economy is more appreciated than the median case when considering fiscal consolidations, but it represents the typical case when we focus on inflation stabilization programs.

![Real exchange rate, all programs](output/groups/fig_q_rer_all.png)

![Real exchange rate by type of program and exchange-rate regime](output/groups/fig_q_rer_groups.png)

<sub>Annual version: [all programs](output/groups/fig_a_rer_all.png), [by group](output/groups/fig_a_rer_groups.png).</sub>

## 5. Inflation

Inflation is shown **relative to each program's own starting level**: year-on-year CPI inflation divided by the same program's inflation in the base quarter, × 100. Below 100 means inflation is lower than when the program started. Measured this way, a program that brings inflation from 20% to 10% and one that brings it from 2,000% to 1,000% both show 50, so programs of very different inflation can share one linear axis. Programs that started with inflation below 5% are left out, because a ratio of tiny numbers says little; this removes about a third of the fiscal consolidations. The axis is cut at 300, and each panel title counts the programs that run off the top.

In most programs inflation rises briefly right after launch (the median peaks at about 114) and is below its starting level within a year. Argentina's inflation **more than doubled** relative to its start: from 126% in the base quarter to 279% in 2024Q2, a ratio of about 221. It then fell faster and further than in the typical program, to about a quarter of its starting level (about 34% a year) from the second year on, against about 40% of the starting level for the median program. Argentina's spike is larger than in any group median. Its later fall, to about a quarter of the starting level, is larger than the median fiscal consolidation's (about 40%) and about the same as the median inflation stabilization's (about 25%).

For those that remember the Argentinean episode, the period 2003-2023 was a period of price controls in many areas of the economy, so the inflationary process evolved in the context of strong distortions of relative prices. In this context, the stabilization program started with a relaxation of controls, correction of relative price distortions, that implied a jump in inflation related to relative price accommodation. After 6 quarters, inflation correction improved compared to the median episode. The dissinflation was very succesful in this sense.

![Inflation relative to the starting level, all programs](output/groups/fig_q_infl_relative_all.png)

![Inflation relative to the starting level, by type of program and exchange-rate regime](output/groups/fig_q_infl_relative_groups.png)

<sub>Annual version: [all programs](output/groups/fig_a_infl_relative_all.png), [by group](output/groups/fig_a_infl_relative_groups.png).</sub>

**Other views of inflation.**

- **Inflation levels** on a scale that is linear below 10% and logarithmic above, so that a 3% fiscal consolidation and a hyperinflation fit in the same figure. Because the sample includes hyperinflations of up to 10¹¹%, this scale makes Argentina's spike look small. Quarterly: [all programs](output/groups/fig_q_infl_all.png), [by group](output/groups/fig_q_infl_groups.png). Annual: [all programs](output/groups/fig_a_infl_all.png), [by group](output/groups/fig_a_infl_groups.png).
- **Hyperinflations in a separate panel.** On a linear axis, without the 38 programs that ended a Hanke-Krus hyperinflation, Argentina's peak stands far above every group median. [Quarterly](output/groups/fig_q_infl_nohyper.png), [annual](output/groups/fig_a_infl_nohyper.png).

## 6. Programs with a similar spending cut

This section adds an important point. What do we find if we look at cases of similar fiscal consolidations defined as countries that implemented similar government spending adjustment? First, there are not many cases and that is information on its own.

Argentina cut real general-government spending by **21.8%**. This figure compares it with the 16 programs whose largest real spending cut was between 15% and 25%. Only one, Mexico 1983 (21.3%), falls in the narrower 20–22% band, so it is drawn darker. The spending cut is measured as the largest fall in total general-government spending deflated by consumer prices, from the year before the program to any of years 1–3.

| | Median of the 16 programs | Argentina 2024 |
|---|---|---|
| Real GDP, year 3 | +0.8% | +5.1% (2026 is an IMF estimate; +3.0% in year 2) |
| Real wages, year 3 | −8.4% (10 programs) | −1.6% in year 2 (2026 not yet published) |
| Unemployment, year 3 | +0.4 pp (11 programs) | +1.5 pp |

Among programs that cut spending by a similar amount, Argentina's output has done clearly better than the median and real wages have fallen much less. Unemployment has risen about one point more than the median, but most of these programs lack unemployment data.

- **Argentina 2002**, the exit from convertibility, cut real spending by a similar 23.6%. Real wages fell 14.9% in 2002, and in 2004 they were still 9.1% below their 2001 level (Astorga 2017), even though GDP was by then 5.7% above it. In 2024 real wages fell 6.1% in the first year and were 1.6% below the starting level by the second.

- Something interesting when you compare Argentina 2023 and Argetina 2002: when the crisis forces you to make the adjustment, the outcome can be a lot more painful.

Two caveats:
- In high-inflation cases, part of a CPI-deflated "cut" is inflation eroding budgets that were fixed in money terms. Argentina 1959 is an example: its spending fell 18% at the lowest point but was 41% above the starting level by year 3.
- Argentina 2001 and 2002 are separate programs whose windows overlap.


In this context, Argentina seems to be very succesful. Large fiscal consolidations tend to have a stronger impact on unemployment, output growth and real wages. the correction after the start of the program, in this context, was relatively mild.

![Programs with a real public-spending cut similar to Argentina's](output/fig_spending_peers.png)

## Summary tables

The cells give the median across programs, with the number of programs in parentheses. Argentina is excluded from every group. The inflation-stabilization group is also split into hyperinflations (Hanke-Krus) and other high-inflation programs, and one row shows the programs that are in both type groups. The CSV versions in `output/groups/` also give means.

![Quarterly outcomes by group](output/groups/table_quarterly.png)

![Annual outcomes by group](output/groups/table_annual.png)

## The database

The database has one row per program (hand-coded fields plus computed outcomes) and annual, quarterly and monthly country panels. The database and the code that builds it are not included in this repository (see [About this repository](#about-this-repository)).

| Block | N | Source of the list |
|---|---|---|
| Latin America 1970-2020 | 46 | Palazzo, Rapetti & Waldman (2025), Tables 1, 2 and 7 plus footnote 10. Their outcome and anchor coding is kept in `outcome_palazzo` and `anchor_palazzo`. |
| Transition economies 1990-95 | 25 | Fischer, Sahay & Végh (1996), Table 1 (dates and fixed/flexible regime). |
| Hyperinflation stabilizations (1797-2018) | 24 | Hanke & Krus (2013); Sargent (1982); Makinen; Bomberger & Makinen. |
| Other inflation stabilizations | about 35 | Israel 1985, Turkey 1980/1994/1999/2001/2023, Latin America before 1970, Africa, Asia, recent cases. |
| Post-war currency reforms | 3 | West Germany 1948, Italy 1947, Japan 1949. |
| Advanced-economy disinflations | 9 | Volcker 1979, UK, France 1983, Spain 1977, Italy, Iceland, New Zealand, Canada. |
| Fiscal-consolidation episodes | 32 | Devries et al. (2011), Giavazzi-Pagano (1990), and IMF program documents and the literature for crisis-era programs (Greece 2010, Portugal 2011, the Baltic states 2008-09 and others). |

These blocks describe where the list of programs comes from. They are not the groups used in the figures and tables, which follow the rules above.

The key hand-coded fields are:
- `category`, a descriptive label of the historical context (for example post-war currency reform); it is not used to form the groups;
- `fx_arrangement` (exchange-rate arrangement announced at launch);
- `anchor_type`, `currency_reform`, `incomes_policy` (heterodox elements) and `imf_program`;
- `date_confidence`.

Every row cites its sources. Section 3 of [METHODOLOGY.md](METHODOLOGY.md) explains the group rules and the descriptive labels.

## Data sources

| Frequency | Variable | Priority order (first available wins; the source is stored in `*_src`) |
|---|---|---|
| Quarterly | Real GDP | BIS long-run quarterly GDP (Auer 2026, WP 1402) → OECD QNA → IMF QNEA → Monnet-Puy |
| Quarterly | Real private consumption | OECD QNA (households + NPISH) → IMF QNEA (seasonally adjusted only) |
| Monthly | CPI | WB Global Inflation Database → IMF CPI → BIS long CPI → IMF historical CPI; chained by month-on-month growth |
| Monthly | Nominal exchange rate | IMF ER (LCU per USD, period average) |
| Monthly | De facto regime | Ilzetzki-Reinhart-Rogoff, fine and coarse codes, 1940-2025 |
| Annual | GDP growth, CPI inflation | WDI → IMF WEO (includes projections, e.g. Argentina 2026) → Global Macro Database (GMD; pre-1960) |
| Annual | Real private consumption | WDI constant prices → GMD (household consumption / GDP deflator) |
| Annual | Real wages | OECD Economic Outlook compensation per employee / CPI → ECLAC CEPALSTAT (2014 onward) → Astorga (2017) (six Latin American countries, 1900-2011) → IDB Latin Macro Watch |
| Annual | Unemployment | WEO → WDI national → WDI ILO-modelled → GMD |
| Annual | Fiscal (spending, balance, debt) | WEO (1980 onward) → GMD |
| Annual | OECD fiscal stance (cyclically-adjusted primary balance, etc.) | OECD Economic Outlook No 120 (`oecd_*` columns) |
| Quarterly | General-government balance, spending, revenue | OECD Quarterly Sector Accounts, mostly from 1999 (`q_gg_*`) |
| Annual | Narrative fiscal-consolidation actions, 17 OECD countries 1978-2009 | Devries et al. (2011), Table A1 (`fc_devries_*`) |

Links and full citations are in [REFERENCES.md](REFERENCES.md).

## Validation

1. **Palazzo et al. (2025) classification.** Their rules, applied with this database's monthly CPI, reproduce their failure, temporary and lasting classification for **38 of 39** classifiable Latin American programs.
   - The exception is Argentina 2016, where the CPI series differ during INDEC's 2016 statistical blackout.
   - An annual approximation (`outcome_rule_annual`) matches 40 of 46.

## About this repository

This repository contains the text (this README, [METHODOLOGY.md](METHODOLOGY.md) and [REFERENCES.md](REFERENCES.md)) and the figures and summary tables (`output/`). The database and the code that builds it are not included.

- `output/` has the comparison table and the single-cloud figures.
- `output/groups/` has the group figures (`fig_q_*` quarterly and `fig_a_*` annual, each as `_all` and `_groups`, plus the alternative inflation views) and the summary tables.

## Known gaps and next steps

- 56 start dates are `date_confidence = medium` (51) or `low` (5): the month is approximate or the package was phased in. Every program's source is a specific document (an IMF country report or press release, a paper or a law), except Yugoslavia 1990's second source, Gaspari (1990), whose exact title is still to be confirmed (`verified = N`).
- Real wages cover 73 programs. Still missing: Bolivia, Nicaragua, Peru, Ecuador, Uruguay before 1990, Costa Rica, the Dominican Republic, Guatemala and Venezuela 2018. Old ECLAC statistical yearbooks are the likely source.
- Quarterly private consumption covers only 53 programs.
- The real exchange rate is bilateral against the US dollar, not trade-weighted.
- Programs before 1940 have only annual data and no IRR regime code.
- Not yet merged: the Adler et al. (2024) update to the Devries dataset (no data file published) and the Alesina-Favero-Giavazzi fiscal-plans file.
- Candidates to add: more African episodes (Mozambique, Sierra Leone, Angola 1999), Iran, Turkmenistan 1996, Ukraine 1996, Russia 1998-99, Paraguay, Colombia, Chile 1985.

## License

The text and figures are licensed under the Creative Commons Attribution 4.0 International License (CC BY 4.0): https://creativecommons.org/licenses/by/4.0/. The underlying third-party data keep their providers' terms; please cite the original sources listed in [REFERENCES.md](REFERENCES.md).
