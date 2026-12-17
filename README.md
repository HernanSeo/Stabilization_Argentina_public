# Stabilization programs database

In 2023Q4 Argentina started a stabilization period after several years of fiscal expansive policies financed with seignorage collection, when the share of government spending (consolidated) reached about 47% of GDP from 2020 to 2023, while the average 1980-2004 was about 30%.

Three years after starting, I want to answer the following question: How does Argentina's December 2023 program compare with other stabilization programs? In order to produce an aggregate evaluation of the program I compare it with other historical episodes. 

This repository collects data from **173 stabilization programs launched between 1797 and 2024**. These interventions include inflation and hyperinflation stabilizations, post-communist transitions, post-war currency reforms, advanced-economy disinflations and large fiscal consolidations. For every program, I collect data on real output growth, private consumption, real wages, the real exchange rate and inflation over the three years after launch. It also compares two kinds of program (fiscal consolidations and inflation stabilizations) and two exchange-rate regimes at launch (fixed and flexible).

- [METHODOLOGY.md](METHODOLOGY.md) describes how the exercise is done, explains the selection, dating and classification of programs. I include also the source for each series and a description of the calculations of the outcomes.
- **Bibliography:** [REFERENCES.md](REFERENCES.md) lists all the papers and dataset used, including links.

This repository was built with the assistance of Claude (Anthropic).

![Argentina 2024 vs the historical record](output/comparison_table.png)

## Contents

1. [How to read the figures](#how-to-read-the-figures)
2. [Output](#1-output-real-gdp)
3. [Private consumption](#2-private-consumption)
4. [Real wages](#3-real-wages)
5. [Real exchange rate](#4-real-exchange-rate)
6. [Inflation](#5-inflation)
7. [Programs with a similar spending cut](#6-programs-with-a-similar-spending-cut)
8. [Sectors: tradables and nontradables](#7-sectors-tradable-and-nontradable-output-and-jobs)
9. [Formal and informal jobs](#8-formal-and-informal-jobs)
10. [Programs with low and high foreign reserves](#9-programs-that-started-with-low-and-high-foreign-reserves)
11. [Summary tables](#summary-tables)
12. [The database](#the-database)
13. [Data sources](#data-sources)
14. [About this repository](#about-this-repository)
15. [Known gaps](#known-gaps-and-next-steps)
16. [Robustness](#robustness-programs-with-a-high-confidence-start-date)
17. [License](#license)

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
- −3.6% after fiscal consolidations (50 programs);
- −1.8% after inflation stabilizations (27 programs), and −6% after hyperinflations (only 5 programs);
- −3.2% under flexible exchange rates;
- roughly flat (+0.8%) under fixed exchange rates.

These figures cover 73 programs, most of them belong to OECD and Latin American countries.

<sub>Argentina's real wage is ECLAC's average wage of **formal private-sector** employees; informal wages are not covered. In Section 8 we provide some evidence related to the behavior of formal and informal jobs. The coverage of each wage source is described in [METHODOLOGY.md §4.3](METHODOLOGY.md#43-real-wages).</sub>

![Real wages, all programs](output/groups/fig_a_wage_all.png)

![Real wages by type of program and exchange-rate regime](output/groups/fig_a_wage_groups.png)

## 4. Real exchange rate

An ongoing discussion is by how much the stabilization program used an appreciated exchange rate as nominal anchor. The real exchange rate is measured against the US dollar: the nominal rate × US CPI / domestic CPI. **A rise is a real depreciation.** This section plots this variable on a log scale.

Argentina's real exchange rate jumped with the December 2023 devaluation and then **appreciated**. It ended about 12% below the base after three years. In the median program the real exchange rate *depreciates* by about 5% after three years, and by about 9% after fiscal consolidations. After inflation stabilizations it typically *appreciates*: the median is −14% by quarter 12, close to Argentina's path.

The economy is more appreciated than the median case when considering fiscal consolidations, but it represents the typical case when we focus on inflation stabilization programs.

![Real exchange rate, all programs](output/groups/fig_q_rer_all.png)

![Real exchange rate by type of program and exchange-rate regime](output/groups/fig_q_rer_groups.png)

<sub>Annual version: [all programs](output/groups/fig_a_rer_all.png), [by group](output/groups/fig_a_rer_groups.png).</sub>

## 5. Inflation

Inflation is shown **relative to each program's own starting level**: year-on-year CPI inflation divided by the same program's inflation in the base quarter, × 100. Below 100 means inflation is lower than when the program started. Measured this way, a program that brings inflation from 20% to 10% and one that brings it from 2,000% to 1,000% both show 50, so programs of very different inflation can share one linear axis. Programs that started with inflation below 5% are left out, because a ratio of tiny numbers says little; this removes about a third of the fiscal consolidations. The axis is cut at 300, and each panel title counts the programs that run off the top.

In most programs inflation rises briefly right after launch (the median peaks at about 114) and is below its starting level within a year. Argentina's inflation **more than doubled** relative to its start: from 126% in the base quarter to 279% in 2024Q2, a ratio of about 221. It then fell faster and further than in the typical program, to about a quarter of its starting level (about 34% a year) from the second year on, against about 40% of the starting level for the median program. Argentina's spike is larger than in any group median. Its later fall, to about a quarter of the starting level, is larger than the median fiscal consolidation's (about 40%) and about the same as the median inflation stabilization's (about 25%).

For those that remember the Argentinean episode, the period 2003-2023 was a period of price controls in many areas of the economy, so the inflationary process evolved in the context of strong distortions of relative prices. In this context, the stabilization program started with a relaxation of controls, correction of relative price distortions, that implied a jump in inflation related to relative price accommodation. After 6 quarters, inflation correction improved compared to the median episode. The disinflation was very successful in this sense.

![Inflation relative to the starting level, all programs](output/groups/fig_q_infl_relative_all.png)

![Inflation relative to the starting level, by type of program and exchange-rate regime](output/groups/fig_q_infl_relative_groups.png)

<sub>Annual version: [all programs](output/groups/fig_a_infl_relative_all.png), [by group](output/groups/fig_a_infl_relative_groups.png).</sub>

**Other views of inflation.**

- **Inflation levels** on a scale that is linear below 10% and logarithmic above, so that a 3% fiscal consolidation and a hyperinflation fit in the same figure. Because the sample includes hyperinflations of up to 10¹¹%, this scale makes Argentina's spike look small. Quarterly: [all programs](output/groups/fig_q_infl_all.png), [by group](output/groups/fig_q_infl_groups.png). Annual: [all programs](output/groups/fig_a_infl_all.png), [by group](output/groups/fig_a_infl_groups.png).
- **Hyperinflations in a separate panel.** On a linear axis, without the 38 programs that ended a Hanke-Krus hyperinflation, Argentina's peak stands far above every group median. [Quarterly](output/groups/fig_q_infl_nohyper.png), [annual](output/groups/fig_a_infl_nohyper.png).

## 6. Programs with a similar spending cut

This section adds an important point. What do we find if we look at cases of similar fiscal consolidations defined as countries that implemented similar government spending adjustment? First, there are not many cases and that is information on its own.

Argentina cut real general-government spending by **21.8%**. This figure compares it with the 15 programs whose largest real spending cut was between 15% and 25%. Only one, Mexico 1983 (21.3%), falls in the narrower 20–22% band, so it is drawn darker. The spending cut is measured as the largest fall in total general-government spending deflated by consumer prices, from the year before the program to any of years 1–3.

| | Median of the 15 programs | Argentina 2024 |
|---|---|---|
| Real GDP, year 3 | +1.0% | +5.1% (2026 is an IMF estimate; +3.0% in year 2) |
| Real wages, year 3 | −7.7% (9 programs) | −1.6% in year 2 (2026 not yet published) |
| Unemployment, year 3 | +0.6 pp (10 programs) | +1.5 pp |

Among programs that cut spending by a similar amount, Argentina's output has done clearly better than the median and real wages have fallen much less. Unemployment has risen about one point more than the median, but most of these programs lack unemployment data.

- **Argentina 2002**, the exit from convertibility, cut real spending by a similar 23.6%. Real wages fell 14.9% in 2002, and in 2004 they were still 9.1% below their 2001 level (Astorga 2017), even though GDP was by then 5.7% above it. In 2024 real wages fell 6.1% in the first year and were 1.6% below the starting level by the second.

- Something interesting when you compare Argentina 2023 and Argentina 2002: when the crisis forces you to make the adjustment, the outcome can be a lot more painful.

Two caveats:
- In high-inflation cases, part of a CPI-deflated "cut" is inflation eroding budgets that were fixed in money terms. Argentina 1959 is an example: its spending fell 18% at the lowest point but was 41% above the starting level by year 3.
- Argentina 2001 (Zero Deficit law) is left out of this comparison. Its window (base 2000) and Argentina 2002's (base 2001) both pick up the same 2002 fall in real spending (−23.6%, mostly the post-devaluation inflation shock), so the cut is counted once, under Argentina 2002, the program in force in 2002. Argentina 2001 stays in every other figure and table.


In this context, Argentina seems to be very successful. Large fiscal consolidations tend to have a stronger impact on unemployment, output growth and real wages. the correction after the start of the program, in this context, was relatively mild.

![Programs with a real public-spending cut similar to Argentina's](output/fig_spending_peers.png)

### Spending-based and tax-based consolidations

Does the composition of the adjustment matter? **Alesina, Favero & Giavazzi (2019)** classify the fiscal-consolidation plans of 16 OECD countries (1978–2014) by their larger component:
- **spending-based**, if spending cuts are the larger part;
- **tax-based**, if tax increases are.

Their main finding is that spending-based plans cost much less output.

The same split can be applied where narrative records of the measures exist: Alesina-Favero-Giavazzi and Devries et al. (2011) for the OECD, and **Adler, Allen, Ganelli & Leigh (2024)** for 14 Latin American and Caribbean economies from 1989. Among the fiscal consolidations in this database, 25 have such records, with measures of at least 1.5% of GDP over the first three years:
- **18 spending-based**, among them **Argentina 2016 and 2018** (spending cuts of 3.9% and 2.4% of GDP);
- **7 tax-based**, among them Jamaica 2013.

Argentina 2024 is not covered by these datasets, but its adjustment was spending-based by any measure: general-government spending fell 6.3% of GDP in 2024, and revenue also fell, by 0.6% of GDP.

**Spending-based vs tax-based (medians):**

| | Spending-based (18) | Tax-based (7) |
|---|---|---|
| Real GDP, Q4 / Q8 | +0.9% / +2.3% | −1.9% / +0.7% |
| Real GDP, year 3 | +3.7% | +2.1% |
| Private consumption, Q8 | +1.6% | +0.2% (6) |
| Private consumption, year 3 | +3.0% | −3.0% |
| Unemployment, year 3 | +0.8 pp | +4.2 pp |

The finding of Alesina, Favero and Giavazzi holds in this sample: spending-based consolidations come with more output and consumption growth and a much smaller rise in unemployment.

**Argentina against the spending-based programs:**
- **First year: a deeper fall.** Real GDP was 1.2% below the base at Q4, against a median of +0.9%. Consumption was 2.1% below, against +1.4%.
- **Then a faster recovery in consumption.** Consumption was +5.5% at Q8, against +1.6%. GDP was +2.0% at Q8 (median +2.3%) and +5.1% by year 3 (median +3.7%; Argentina's 2026 is an IMF estimate).
- **Unemployment** rose 1.5 points, against 0.8.
- **Real exchange rate.** Most spending-based consolidations came with a real depreciation (median +13.1% by year 3). Argentina's came with a real appreciation (−8.0%).
- **Size of the cut.** This is the largest difference. The narrative datasets measure cuts against the planned path of spending, so real spending usually kept growing more slowly rather than falling: the median largest fall in real spending is only 1.2%. Argentina's real spending fell 21.8%.
  - So this group matches Argentina's composition but not its size. The programs in the previous subsection match its size, but most of them have no data on composition.

![Spending-based and tax-based fiscal consolidations, quarterly](output/groups/fig_q_fiscal_composition.png)

![Spending-based and tax-based consolidations: medians](output/groups/table_fiscal_composition.png)

**Caveats.**
- **Small and specific sample.** The groups are small (18 and 7), mostly in the OECD, and mostly from the 1980s and 1990s.
- **A borderline case.** Belgium 1992 is an exact tie between spending and taxes and is counted as tax-based.
- **No labels for the other programs.** Budget ratios cannot classify the other programs: a label based on spending and revenue as a share of GDP agrees with the narrative label in only 12 of 21 OECD cases, because spending as a share of GDP rises in recessions even when governments cut.
- **Many Latin American "balance" consolidations have no recorded measures.** Adler et al. record no deficit-driven measures in the first three years for several programs that qualify as fiscal consolidations through the balance test: Brazil 1989, 1990, 1991 and 1999, Mexico 1995, Argentina 2001 and 2002, and the Dominican Republic 1990. Their balance improvements likely came from other sources, such as lower inflation raising real revenue, or windfalls.

Details are in [METHODOLOGY.md §3.1](METHODOLOGY.md#31-fiscal-consolidations-96-programs).

## 7. Sectors: tradable and nontradable output and jobs

Which parts of the economy gain or lose after a program? This section splits real value added and jobs into six sectors with the same definitions in every country:
- agriculture;
- mining and utilities;
- manufacturing;
- construction;
- trade, transport, hotels and communication;
- other services.

It groups them into **tradables** (agriculture, mining and utilities, manufacturing) and **nontradables** (construction and services), following Kehoe & Ruhl (2009).

As in the rest of this page, quarterly data come first. They cover 26 programs:
- 20 European and other OECD programs, mostly fiscal consolidations between 1983 and 2013;
- 3 in Turkey;
- 3 in Argentina (2016, 2018 and 2024).

Annual data fill the gaps. They cover 148 programs for value added and 85 for jobs, including most inflation stabilizations; only 4 inflation stabilizations have quarterly data.

### Quarterly data

![Real value added in tradable and nontradable sectors, quarterly](output/sectors/fig_q_va_tn_all.png)

**Output.**
- In the median program, tradable value added is 1.7% below the base after one and after two years, and 2.0% above it after three. Nontradable value added hardly moves: −0.7% at Q4 and +0.2% at Q8.
- Argentina's output fell more at first. Tradables were down 6.7% and nontradables 6.3% in 2024Q2 (Q3).
  - Tradables were back at the base within a year and were 4.1% above it in 2026Q2.
  - Nontradables returned to the base in 2025Q3 (Q8) and were 0.6% above it in 2026Q2.
- By sector, at Q8:
  - Argentina's gains are in **agriculture** (+14.8%), which recovered from the 2023 drought, and in **mining and utilities** (+12.2%).
  - **Manufacturing** fell 8.2%, against a median of −1.5%.
  - **Construction** fell 14.1%. The median fall is even larger (−19.5%), because the quarterly sample is dominated by European programs of 2008–2013, when construction collapsed in Southern Europe, Ireland and the Baltic states.

![Jobs in tradable and nontradable sectors, quarterly](output/sectors/fig_q_emp_tn_all.png)

**Jobs.**
- In the median program, jobs fall in both kinds of sector and keep falling: tradables −4.5% and nontradables −4.7% at Q8.
- Argentina's jobs held up.
  - Tradable jobs were back at the base at Q8 and 1.2% below it in 2026Q2.
  - Nontradable jobs were up 1.9% at Q8 and 2.5% in 2026Q2.
  - The new jobs are mostly informal and self-employed (section 8).

![Sectors 8 quarters after the base quarter](output/sectors/table_sectors_quarterly.png)

### Annual data: the larger sample

The annual data add the programs that have no quarterly sector data: most of Latin America, the transition economies, and inflation stabilizations in general.

![Real value added in tradable and nontradable sectors, annual](output/sectors/fig_a_va_tn_all.png)

**Output.**
- In the median program, tradable value added is 0.9% below the base by year 2 and nontradable value added 0.9% above it. Over three years, the ratio of tradables to nontradables falls 1.9%. In the three years before the program it fell 1.4%, so the change is close to the earlier trend.
- The shift away from tradables is larger in **inflation stabilizations** (ratio −2.7% by year 3, against −0.8% before) and under **flexible exchange rates** (−4.5%, against −1.2% before), about 2 and 3 points beyond the earlier trend.
  - Under floats, by year 2, tradable value added falls 3.2%, mining and utilities 3.8% and construction 8.1%.
- **Construction** falls most in every group: the median for all programs is −6.4% by year 2. Manufacturing falls 2.6%.
- **Argentina** (2023 → 2025): tradables +5.9% and nontradables +0.5%.
  - Agriculture +39% and mining and utilities +11%.
  - Manufacturing −8.1% and construction −14.2%.
  - The agricultural gain depends on the base: +39% against the 2023 calendar year, +14.8% against 2023Q3.

![Jobs in tradable and nontradable sectors, annual](output/sectors/fig_a_emp_tn_all.png)

**Jobs.**
- Nontradable jobs grow (median +4.0% by year 2) and tradable jobs fall (−1.2%).
- The same shift happens before the programs. The ratio of tradable to nontradable jobs fell 8.5% in the three years before the base year, against 7.2% in the three years after. This is structural change, the long-run move of employment into services, not an effect of the programs.
- Argentina: tradable jobs −1.3% and nontradable jobs +1.9% by 2025.

![Sectors two years after the start of the program](output/sectors/table_sectors_annual.png)

### Method and sources (sectors)

**Sector definitions.**
- The six sectors follow ISIC Rev. 4 letters: A; B, D and E; C; F; G to J; K to U. Sources that use ISIC Rev. 3 are mapped to the same groups. One difference remains: the ETD reports information and communication (J) together with business services, so there it falls in other services. Both are nontradables, so the tradable/nontradable split is unaffected.
- The tradable/nontradable split is the one in Kehoe & Ruhl (2009), which follows Stockman & Tesar (1995) and Betts & Kehoe (2001). Agriculture, mining and manufacturing are traded; construction and services are not.
- Utilities are counted with tradables, because the UN and OECD data report them together with mining. They are small: the median share of value added is about 2%.

**Output.**
- Output is **real value added** at constant prices. This measures what each sector produces, not what it earns: after a devaluation, the change in relative prices is left out.
- Tradables and nontradables are fixed-weight (Laspeyres) indices of their sectors. The weights are each sector's share of current-price value added in the base period. This avoids adding chain-linked volumes, which do not add up.

**Jobs** are counts of jobs or persons employed. They include informal work in every source.

**Sources.** One source is used per program for the whole window, so no series is spliced. Where several sources exist, the program uses the one with the most periods after the base.

| Data | Sources, in order of preference |
|---|---|
| Quarterly value added and jobs | OECD Quarterly National Accounts by activity → Eurostat (`namq_10_a10`, `namq_10_a10_e`) |
| Annual value added | UN National Accounts Main Aggregates (constant 2020 and current prices) → GGDC/UNU-WIDER Economic Transformation Database |
| Annual jobs | GGDC/UNU-WIDER Economic Transformation Database → GGDC 10-Sector Database → OECD / Eurostat (annual averages) |
| Argentina | INDEC: value added at 2004 and current prices, and jobs (*puestos de trabajo*) from the income-generation account. INDEC's quarterly series are not seasonally adjusted, so the database adjusts them with STL. |

**Timing.** The timing is the same as in the rest of the page: the base quarter is the quarter before the start, and the base year is t0−1.

**Limitations.**
- The quarterly sample is mostly European fiscal consolidations.
- The ETD's employment series end in 2018.
- Argentina's 2023 base year includes a severe drought.
- The database has **no wages by sector**: the real wage in section 3 is economy-wide.

Details are in [METHODOLOGY.md §4.7](METHODOLOGY.md#47-value-added-and-jobs-by-sector), and the full citations in [REFERENCES.md](REFERENCES.md).

## 8. Formal and informal jobs

The job counts in section 7 include informal work. This section asks what kind of jobs were created or lost: formal or informal, wage employment or self-employment. Argentina comes first, because it has the most detailed data. The other programs follow from two angles: national-accounts data on wage employees and self-employed, and household-survey data on informality.

### Argentina: registered, unregistered and self-employed jobs

INDEC splits Argentina's jobs into three types: registered (formal) wage employees, unregistered wage employees and self-employed (non-wage jobs).

| Argentina, 2023 → 2025 (annual averages) | Share of jobs in 2023 | Change | Tradables | Nontradables |
|---|---|---|---|---|
| All jobs | 100% | +1.3% (+285k) | −1.3% | +1.9% |
| Registered wage employees (formal) | 50% | **−1.6% (−182k)** | −1.9% | −1.6% |
| Unregistered wage employees | 24% | +1.9% (+103k) | −3.5% | +3.4% |
| Self-employed | 25% | **+6.4% (+364k)** | +1.4% | +7.8% |

**What the table shows:**
- **Job growth.** All of the job growth since 2023 is informal, and mostly self-employment in nontradables.
- **Formal jobs.** Formal wage jobs fell in both tradables and nontradables.
- **Quarterly view (2025Q3, Q8).** Registered employees were 2.3% below the base, unregistered employees 3.2% above it and the self-employed 8.5% above it.
  - Unregistered jobs fell in tradables (−3.2%) and grew in nontradables (+5.0%).
  - Self-employment grew in both: +7.5% in tradables and +8.8% in nontradables.

![Argentina: formal and informal jobs](output/sectors/fig_arg_jobs_formality.png)

### Wage employees and self-employed: comparison with other programs

No other program has a formal/informal split of national-accounts jobs. The OECD and Eurostat do publish wage employees and self-employed, so Argentina can be compared on that split. The comparison set is 23 programs, mostly European fiscal consolidations, plus Argentina 2016 and 2018.

**Results at Q8:**
- **Wage employees.** Argentina's wage employees were 0.6% below the base; its registered employees were 2.3% below. The median is −6.1%: −4.4% in tradables and −5.4% in nontradables. It is −7.7% under fixed exchange rates and +0.5% under floats.
- **Self-employed.** Argentina's self-employed were 8.5% above the base, against a median of −2.9%.

In the typical program, both kinds of job fall. In Argentina, wage jobs held up better, and self-employment rose instead of falling.

![Wage employees and self-employed](output/sectors/fig_q_emp_status_all.png)

![Jobs by type of employment 8 quarters after the base quarter](output/sectors/table_jobs_status_quarterly.png)

### Informality rates from household surveys

Two survey sources measure informality directly, and they allow an international comparison, although the samples are small. Each program is compared using the same survey in the base year (t0−1) and in t0+1 or t0+2. The change is then set against the change over the same number of years before the base.

- **ILOSTAT, informal employment as a share of all employment** (18 programs).
  - Argentina's share rose 2.4 points, from 50.4% in 2023 to 52.8% in 2025. That is faster than the 1.3 points over 2021–23.
  - Among the other 17 programs the median change is −0.2 points, and only 6 rose. Only Egypt 2016 (+5.1), Latvia 2008 and Argentina 2016 (+2.5 each) rose more.
  - Most comparison programs are European. Their informality levels are far lower, so only the changes are comparable.
- **SEDLAC, wage employees without pension rights** (16 Latin American programs, mostly Argentina and Brazil before 2000).
  - Argentina's share rose 0.3 points, from 36.3% to 36.7%.
  - The median rise is 1.3 points, and 11 of the other 15 programs saw a rise.
- **SEDLAC, productive definition** (employees of firms with fewer than 5 workers, non-professional self-employed and zero-income workers; 11 programs). Argentina rose 1.7 points, against a median of 0.0.

Informality among wage employees rose less in Argentina than in most Latin American programs. The rise in Argentina's overall informality comes from self-employment, as in the INDEC table above.

![Informal employment before and after programs](output/sectors/fig_informality_programs.png)

### Method and sources (formal and informal jobs)

**Argentina.**
- **Source.** INDEC's income-generation account (*cuenta de generación del ingreso*) gives jobs (*puestos de trabajo*) by industry for:
  - registered wage employees;
  - unregistered wage employees, meaning employees without social-security contributions;
  - non-wage jobs: own-account workers, employers and family workers.
- **Jobs, not persons.** INDEC counts jobs, so a person with two jobs counts twice.
- **Seasonal adjustment.** The quarterly series are adjusted with STL.

**Wage employees and self-employed.**
- **Source.** OECD Quarterly National Accounts (`SAL`, `SELF`) and Eurostat `namq_10_a10_e` (`SAL_DC`, `SELF_DC`).
- **Not a formal/informal split.** These are national-accounts totals that do not separate formal from informal work. The comparison is therefore between wage employment and self-employment.

**ILOSTAT.**
- **Indicator.** `EMP_NIFL_SEX_RT_A`: informal employment as a percentage of total employment, harmonized to the ICLS definitions.
- **Survey data only.** Only observations from surveys are used. The ILO's modelled estimates are excluded, because they are imputed.
- **Breaks.** Programs with a series break between the two years are dropped; Egypt 2024 is one.

**SEDLAC (CEDLAS and The World Bank).**
- **Legal definition.** A wage employee is informal if they have no right to a pension.
- **Productive definition.** A worker is informal if they work for a small firm, are non-professional self-employed, or earn no income.
- **Surveys.** SEDLAC starts a new series whenever a country's survey changes, and comparisons stay within one series. Argentina's semester values are averaged to calendar years.

**Rules for the survey comparisons.**
- **Base year.** t0−1; if it is missing, t0−2 or t0−3.
- **End year.** The latest of t0+1 and t0+2.
- **Earlier change.** The change over the same number of years ending in the base year.

**Limitations.**
- **Small samples.** No group medians are reported.
- **Overlapping programs.** Several Argentine and Brazilian programs before 2000 overlap and share survey years.
- **Argentina's earlier change.** It starts in 2021, when informal jobs had not yet recovered from the pandemic, so it overstates the underlying trend.

Details are in [METHODOLOGY.md §4.7](METHODOLOGY.md#47-value-added-and-jobs-by-sector).

## 9. Programs that started with low and high foreign reserves

Here I split the programs by the foreign reserves the country had at the end of the year before the program. The cutoff is three months of imports, the traditional benchmark for reserve adequacy (IMF 2011). 46 programs started with low reserves (below three months) and 53 with high reserves. Argentina had 2.4 months at the end of 2023, so it started with low reserves.

![Stabilization programs that started with low and high foreign reserves](output/reserves/fig_reserves_split.png)

| Median, or share of programs | Low reserves | High reserves | Argentina 2024 |
|---|---|---|---|
| Fiscal consolidations | 72% | 62% | yes |
| Inflation stabilizations | 54% | 55% | yes |
| Fixed exchange rate at launch | 52% | 62% | yes (crawling peg) |
| IMF program | 56% | 43% | yes |
| Largest one-year improvement in the fiscal balance | 3.0% of GDP | 2.0% of GDP | 4.9% of GDP |
| Real GDP, year 1 | −2.3% | +0.8% | −1.3% |
| Real GDP, year 3 | +3.2% | +4.6% | +5.1% (estimate) |
| Real wages, year 1 | −3.4% (21 programs) | −0.2% (32 programs) | −6.1% |
| Inflation, year 3 (year before = 100) | 26 | 60 | 24 (estimate) |
| Reserves, change by year 2 | +2.4 pp of GDP | −0.1 pp of GDP | +2.4 pp of GDP |

- **The two groups launched similar programs.** The differences in the type of program, the exchange-rate regime and IMF support are not statistically significant.
- **Programs with low reserves had a worse first year.** The difference in GDP narrows by year 3. The result is suggestive, not conclusive: without the transition economies, the first-year medians are −0.4% and +0.8%, and the difference is no longer significant.
- **Countries with low reserves rebuilt them.** This holds with every cutoff and sample tried, although it is partly expected, because they started from a low level.
- **Inflation fell more in the low-reserve group**, but this depends on the cutoff: the difference disappears when reserves are measured against broad money (20%) or GDP (the median).
- **There is no clear difference** in consumption, wages, unemployment, or whether the disinflation lasted.
- **Argentina** looks like the low-reserve programs in its first-year recession and in how much it rebuilt reserves. Its fiscal adjustment was larger, and GDP had recovered more by year 2 (+3.0%, against a median of +0.1%).

**Notes.** Reserves are gross and include gold (World Bank WDI), so they also count borrowed reserves such as swap lines and IMF loans; net reserves can be much lower. Eight programs in euro-area countries, such as Greece 2010, are left out because members of a monetary union do not need their own reserves. Another 65 programs have no data on reserves in months of imports: 25 started before 1961, and many of the others are transition economies in the early 1990s. Significance is from Mann-Whitney tests for medians and Fisher exact tests for shares, at the 5% level.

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
| Annual | Fiscal plans: measures by component and timing, spending-based / tax-based, 16 OECD countries 1978-2014 | Alesina, Favero & Giavazzi (2019), IGIER (`fc_afg_*`, `fc_composition`) |
| Annual | Narrative fiscal-consolidation actions, 14 Latin American and Caribbean economies 1989-2020 | Adler, Allen, Ganelli & Leigh (2024), Table A2 (`fc_adler_*`) |
| Annual | Real value added by sector | UN National Accounts Main Aggregates → GGDC/UNU-WIDER ETD; Argentina: INDEC |
| Annual | Jobs by sector | GGDC/UNU-WIDER ETD → GGDC 10-Sector → OECD / Eurostat; Argentina: INDEC |
| Quarterly | Real value added and jobs by sector | OECD QNA by activity → Eurostat; Argentina: INDEC (seasonally adjusted with STL) |
| Annual | Informal employment (household surveys) | ILOSTAT harmonized series (survey-based observations only); SEDLAC (CEDLAS and World Bank), Latin America |

Links and full citations are in [REFERENCES.md](REFERENCES.md).

## About this repository

This repository contains the text (this README, [METHODOLOGY.md](METHODOLOGY.md) and [REFERENCES.md](REFERENCES.md)) and the figures and summary tables (`output/`). The database and the code that builds it are not included.

- `output/` has the comparison table and the single-cloud figures.
- `output/groups/` has the group figures (`fig_q_*` quarterly and `fig_a_*` annual, each as `_all` and `_groups`, plus the alternative inflation views) and the summary tables.
- `output/sectors/` has the sector, job and informality figures and tables.
- `output/reserves/` has the figure for programs with low and high initial reserves.

## Known gaps and next steps

- 56 start dates are `date_confidence = medium` (51) or `low` (5): the month is approximate or the package was phased in. Every program's source is a specific document (an IMF country report or press release, a paper or a law), except Yugoslavia 1990's second source, Gaspari (1990), whose exact title is still to be confirmed (`verified = N`).
- Real wages cover 73 programs. Still missing: Bolivia, Nicaragua, Peru, Ecuador, Uruguay before 1990, Costa Rica, the Dominican Republic, Guatemala and Venezuela 2018. Old ECLAC statistical yearbooks are the likely source.
- Quarterly private consumption covers only 53 programs.
- Sector data: quarterly coverage is 26 programs; the ETD's employment series end in 2018; utilities are counted with tradables because the UN and OECD data do not separate them. There are no wages by sector yet.
- Informality from household surveys covers only 18 programs (ILOSTAT) and 16 Latin American programs (SEDLAC). Several of the SEDLAC programs overlap and share survey years.
- The real exchange rate is bilateral against the US dollar, not trade-weighted.
- Programs before 1940 have only annual data and no IRR regime code.
- The Adler et al. (2024) narrative measures for Latin America (transcribed from the paper's Table A2) are used for the spending/tax composition, but not yet in the fiscal-consolidation rule. Adding them would bring one program into the fiscal group (Ecuador 1992: 2.2% of GDP).
- Candidates to add: more African episodes (Mozambique, Sierra Leone, Angola 1999), Iran, Turkmenistan 1996, Ukraine 1996, Russia 1998-99, Paraguay, Colombia, Chile 1985.

## Robustness: programs with a high-confidence start date

Do the results depend on the programs whose sources or start dates are less certain? To check, the medians in the summary tables are recomputed on two smaller samples:

1. **Confirmed sources only.** This drops the one program that cites a source still to be confirmed: Yugoslavia 1990, whose second source is Gaspari (1990); its first source is confirmed. Nothing changes, except that the fixed-exchange-rate group's GDP at year 3 moves from +4.8% to +5.0%.
2. **High-confidence start dates only.** This keeps 116 of the 173 programs. It drops the 51 programs whose start month is approximate (medium), the 5 marked low and Finland 1991, which is dated from quarterly data.

Argentina's start date has high confidence, so Argentina is in every sample.

| Median, all programs (number of programs) | Published | High-confidence dates only | Argentina 2024 |
|---|---|---|---|
| Real GDP, year 3 | +4.6% (166) | +4.5% (111) | +5.1% |
| Private consumption, year 3 | +3.6% (148) | +4.2% (100) | +10.5% |
| **Real wages, year 3** | **−1.1% (73)** | **−4.4% (46)** | −1.6% (year 2) |
| **Real exchange rate, year 3** | **+3.1% (131)** | **0.0% (83)** | −8.0% |
| Inflation, year 3 | 15.8% (167) | 20.5% (112) | 32.5% |
| Real GDP, Q8 | +3.6% (100) | +3.7% (62) | +2.0% |
| Private consumption, Q8 | +1.0% (53) | +1.1% (29) | +5.5% |
| **Real exchange rate, Q4 / Q8 / Q12** | **+3.9 / +7.9 / +5.4% (104)** | **+0.1 / −0.2 / +0.8% (66)** | −7.1 / +1.2 / −11.7% (Q11) |

**What holds.**
- GDP and private consumption hardly change.
- Argentina still has stronger consumption, higher inflation and a much larger spending cut than the median program.

**What changes.**
- **Real exchange rate.** The real depreciation of the typical program disappears: the median is about zero at every horizon. In the fixed-exchange-rate group it becomes a real appreciation (−6.1% at Q8, against +4.5% in the full sample). Argentina's real appreciation still stands out at Q4 and Q12, but at Q8 it is now slightly above the median.
- **Real wages.** The median fall deepens from −1.1% to −4.4%. Argentina's −1.6% then looks better than the typical program, rather than about average.
- **Consumption in fiscal consolidations.** In the quarterly data it turns slightly negative: −0.3% at Q8, against +0.9%.

**Why.** The change comes mainly from *which* programs remain, not from errors in the dates. The 57 programs without a high-confidence date include:
- 38 of the 96 fiscal consolidations, from many regions (Bolivia, Ireland, Portugal, Spain, Belgium, Zimbabwe and others), many of them dated to a budget whose exact month is uncertain;
- 23 of the 98 inflation stabilizations, 11 of them in Latin America.

Dropping them changes the mix of countries and regimes, and these programs tend to have real depreciations. A medium-confidence date is approximate to the month, not wrong. In the annual data, an error of a month matters only if it moves the start across the September cutoff that defines t0.

**Not yet done.** A direct test of dating error would keep every program, move the medium- and low-confidence start dates one quarter earlier and one quarter later, and check whether the medians move.

## License

The text and figures are licensed under the Creative Commons Attribution 4.0 International License (CC BY 4.0): https://creativecommons.org/licenses/by/4.0/. The underlying third-party data keep their providers' terms; please cite the original sources listed in [REFERENCES.md](REFERENCES.md).
