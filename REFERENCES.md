# References

This file lists every dataset and publication the database uses. Part A covers the data providers whose series the scripts download. Part B covers the literature used to identify, date and classify the programs. The short keys in brackets, for example [PRW2025], are the keys in the `sources` column of `data/episodes/episodes.csv`. The same list, in machine-readable form, is in `data/episodes/sources.csv`.

Links were checked when the database was built (December 2026). Download URLs for the files the scripts fetch are in `scripts/fetch_data.py`.

---

## A. Data sources

### Cross-country macroeconomic databases

- **World Bank, World Development Indicators (WDI).** Annual real GDP and its growth, CPI, GDP deflator, unemployment (national definitions and ILO-modelled), real government and household consumption, exchange rate and current account. https://datatopics.worldbank.org/world-development-indicators/ (API: https://api.worldbank.org/v2/).
- **International Monetary Fund, World Economic Outlook database (WEO), latest vintage.** Annual GDP growth, inflation, unemployment and general-government fiscal aggregates from 1980, including IMF projections. The database uses the projections only for Argentina 2026. https://www.imf.org/en/Publications/WEO (API: https://api.imf.org/external/sdmx/2.1, dataflow `IMF.RES,WEO`).
- **Müller, K., Xu, C., Lehbib, M. & Chen, Z. (2025). The Global Macro Database: A new international macroeconomic dataset.** NBER Working Paper 33714. Long-run annual series, mostly used before 1960 and where WDI and WEO have gaps. https://www.nber.org/papers/w33714; data: https://www.globalmacrodata.com.

### Prices and exchange rates

- **Ha, J., Kose, M. A. & Ohnsorge, F. (2023). One-stop source: A global database of inflation.** *Journal of International Money and Finance* 137, 102896. World Bank Global Inflation Database, monthly CPI. https://www.worldbank.org/en/research/brief/inflation-database
- **IMF, Consumer Price Index dataset (`IMF.STA,CPI`)**, all-items index, monthly, including the historical spliced series. https://data.imf.org
- **Bank for International Settlements, long consumer price series**, monthly. https://data.bis.org/topics/CPI
- **IMF, Exchange Rates dataset (`IMF.STA,ER`)**, national currency per US dollar, period average, monthly. https://data.imf.org

### Exchange-rate regimes

- **Ilzetzki, E., Reinhart, C. M. & Rogoff, K. S. (2019). Exchange arrangements entering the twenty-first century: Which anchor will hold?** *Quarterly Journal of Economics* 134(2), 599-646. The de facto regime classification, monthly 1940-2025, fine (1-15) and coarse (1-6) codes. Data: https://www.ilzetzki.com/irr-data
- **Reinhart, C. M. & Rogoff, K. S. (2004). The modern history of exchange rate arrangements: A reinterpretation.** *Quarterly Journal of Economics* 119(1), 1-48. The original classification and the definition of "freely falling".

### Quarterly national accounts

- **BIS long-run quarterly GDP panel**, BIS Working Paper No. 1402 (Auer, 2026), companion file `wp1402-globalqgdppanel-auer2026.xlsx`. https://www.bis.org/publications/bis-working-paper/wp1402-globalqgdppanel-auer2026.xlsx
- **OECD Quarterly National Accounts** (`OECD.SDD.NAD, DSD_NAMAIN1@DF_QNA`): real GDP and real government and household (plus NPISH) consumption, chain-linked volumes, seasonally adjusted. https://data-explorer.oecd.org (API: https://sdmx.oecd.org/public/rest/).
- **IMF, Quarterly National Economic Accounts (`IMF.STA,QNEA`)**: real GDP, government and private consumption. https://data.imf.org
- **Monnet, E. & Puy, D. (2019). One ring to rule them all? New evidence on world cycles.** IMF Working Paper 19/202. Quarterly macro-financial dataset (2026 release). https://acamous.github.io/macro_financial_dataset/

### Value added, jobs and informality by sector

- **United Nations Statistics Division, National Accounts Main Aggregates Database.** Gross value added by ISIC activity (7 groups plus manufacturing), constant 2020 and current prices in national currency, all countries, 1970-2024. https://unstats.un.org/unsd/snaama/ (files: https://unstats.un.org/unsd/amaapi/api/file/5 and /1).
- **Kruse, H., Mensah, E., Sen, K. & de Vries, G. J. (2022). A manufacturing renaissance? Industrialization trends in the developing world.** *IMF Economic Review*. https://doi.org/10.1057/s41308-022-00183-7 (the attribution the database's page requires). GGDC/UNU-WIDER Economic Transformation Database (ETD): value added and employment, 12 sectors, 51 countries, 1990-2018; the "ETD linked series" extends it back with the earlier GGDC sector databases. CC BY 4.0. https://www.rug.nl/ggdc/structuralchange/etd/
- **Timmer, M. P., de Vries, G. J. & de Vries, K. (2015). Patterns of structural change in developing countries.** In J. Weiss & M. Tribe (eds.), *Routledge Handbook of Industry and Development*, 65-83. Routledge. GGDC 10-Sector Database (January 2015 release), value added and employment, 1950-2012; distributed in the ETD linked-series package.
- **OECD Quarterly National Accounts by activity** (`OECD.SDD.NAD, DSD_NAMAIN1@DF_QNA`): gross value added in chain-linked volumes and current prices, and employment, employees and self-employed (persons, domestic concept), ten activity groups, seasonally adjusted. https://data-explorer.oecd.org
- **Eurostat, `namq_10_a10` and `namq_10_a10_e`**: quarterly gross value added (chain-linked volumes and current prices) and employment, employees and self-employed by A10 activity, for EU, EFTA and candidate countries. https://ec.europa.eu/eurostat/web/national-accounts
- **INDEC (Argentina), Cuentas nacionales.** Value added by industry at 2004 and current prices, quarterly (`sh_VBP_VAB_09_26.xls`, September 2026 release), and jobs (puestos de trabajo) by industry from the income-generation account (`serie_cgi_10_26.xls`, October 2026 release): total, registered wage employees, unregistered wage employees and non-wage jobs. https://www.indec.gob.ar/Nivel4/Tema/3/9/47 and https://www.indec.gob.ar/Nivel4/Tema/3/9/49
- **ILOSTAT, International Labour Organization.** Indicator `EMP_NIFL_SEX_RT_A`, informal employment rate by sex (harmonized series, % of total employment), annual; survey-based observations only. Consulted December 2026. https://ilostat.ilo.org/data/ (bulk file: https://rplumber.ilo.org/data/indicator/?id=EMP_NIFL_SEX_RT_A&format=.csv). The download also includes `EMP_NIFL_SEX_ECO_RT_A` (by economic activity), not used yet.
- **SEDLAC, Socio-Economic Database for Latin America and the Caribbean (CEDLAS and The World Bank).** Employment tables, November 2026 release (`2026_Act1_employment_LAC.xlsx`), sheets `informal_1` (productive definition) and `informal_2` (legal definition). Consulted December 2026. https://www.cedlas.econo.unlp.edu.ar/wp/en/estadisticas/sedlac/estadisticas/
- **Cleveland, R. B., Cleveland, W. S., McRae, J. E. & Terpenning, I. (1990). STL: A seasonal-trend decomposition procedure based on loess.** *Journal of Official Statistics* 6(1), 3-73. Used to seasonally adjust INDEC's quarterly sector series.

### Fiscal policy

- **OECD Economic Outlook No. 120 database** (`OECD.ECO.MAD, DSD_EO@DF_EO`, v1.6): general-government primary balance, cyclically-adjusted primary balance, underlying primary balance, spending, revenue, debt, and compensation per employee. https://data-explorer.oecd.org
- **OECD Quarterly Sector Accounts** (`OECD.SDD.NAD, DSD_NASEC1@DF_QSA`): general-government total expenditure, revenue and net lending, quarterly, mostly from 1999. https://data-explorer.oecd.org
- **Devries, P., Guajardo, J., Leigh, D. & Pescatori, A. (2011). A new action-based dataset of fiscal consolidation.** IMF Working Paper 11/128. Narrative record of fiscal-consolidation measures in 17 OECD countries, 1978-2009 (Table A1). https://www.imf.org/external/pubs/ft/wp/2011/wp11128.pdf. The data file (`_wp11128.zip`) has to be placed in `data/raw/devries2011/` by hand.
- **Adler, G., Allen, C., Ganelli, G. & Leigh, D. (2024). An updated action-based dataset of fiscal consolidation.** IMF Working Paper 24/210. Extends Devries et al. to 2020 and adds 14 Latin American and Caribbean economies. https://www.imf.org/en/Publications/WP/Issues/2024/09/27/An-Updated-Action-based-Dataset-of-Fiscal-Consolidation-554986. The IMF offers no data file. Annex Table A2 (14 Latin American and Caribbean economies, 1989-2020) is transcribed in `data/episodes/ref_adler2024_tableA2.csv` and used for the `fc_adler_*` columns and the spending/tax composition (METHODOLOGY.md, section 3.1).
- **Carriere-Swallow, Y., David, A. & Leigh, D. (2021). Macroeconomic effects of fiscal consolidation in emerging economies: New narrative evidence from Latin America and the Caribbean.** *Journal of Money, Credit and Banking*. The 1989-2016 Latin American dataset that Adler et al. (2024) extend. Cited as given in Adler et al. (2024); not consulted directly.
- **Alesina, A., Azzalini, G., Favero, C., Giavazzi, F. & Miano, A. (2018). Is it the "how" or the "when" that matters in fiscal adjustment?** *IMF Economic Review* 66, 144-188. The 2010-2014 OECD measures used by Adler et al. (2024) and by the AFG fiscal plans. Cited as given in Adler et al. (2024); not consulted directly.
- **Alesina, A., Favero, C. & Giavazzi, F. (2019). *Austerity: When It Works and When It Doesn't*.** Princeton University Press. Fiscal-plans dataset (IGIER, Bocconi; file `NewComponents1978-2014_final.xlsx`), 16 OECD countries, 1978-2014: consolidation measures by component and timing, and each plan's type (expenditure-based or tax-based). Used for the `fc_afg_*` columns and the spending-based / tax-based comparison (METHODOLOGY.md, section 3.1).

### Wages

- **OECD Economic Outlook No. 120**, compensation per employee, total economy (series `WSST`). Deflated by CPI in this database.
- **ECLAC, CEPALSTAT indicator 341, "Annual real average wages"**: formal sector, index 2018 = 100, 2014-2025. https://statistics.cepal.org/portal/cepalstat/ (API: https://api-cepalstat.cepal.org/cepalstat/api/v1/indicator/341/data).
- **Astorga, P. (2017). Real wages and skill premiums in Latin America, 1900-2011.** *Revista de Historia Económica / Journal of Iberian and Latin American Economic History* 35(3), 319-353. Average real wage, weighted by economically active population, for Argentina, Brazil, Chile, Colombia, Mexico and Venezuela (supplementary file S021261091700009Xsup002.xlsx). https://doi.org/10.1017/S021261091700009X
- **Inter-American Development Bank, Latin Macro Watch: real wage index** (period average, 2002 = 100, CPI-deflated). https://data.iadb.org

---

## B. Literature used to identify, date and classify the programs

### Lists of episodes and classification rules

- [PRW2025] Palazzo, G., Rapetti, M. & Waldman, J. (2025). Stabilization programs in chronic-inflation countries: Evidence from Latin America. MPRA Paper No. 123716. https://mpra.ub.uni-muenchen.de/123716/
- [FSV1996] Fischer, S., Sahay, R. & Végh, C. A. (1996). Stabilization and growth in transition economies: The early experience. *Journal of Economic Perspectives* 10(2), 45-66. Also IMF Working Paper 96/31 (Table 1). https://doi.org/10.1257/jep.10.2.45
- [HankeKrus2013] Hanke, S. H. & Krus, N. (2013). World hyperinflations. In R. Parker & R. Whaples (eds.), *Routledge Handbook of Major Events in Economic History*. Routledge. Also Cato Working Paper No. 8 (2012).
- [Devries2011] Devries et al. (2011); see Part A.
- [GiavazziPagano1990] Giavazzi, F. & Pagano, M. (1990). Can severe fiscal contractions be expansionary? Tales of two small European countries. *NBER Macroeconomics Annual* 5, 75-111.

**Rules that define the groups** (METHODOLOGY.md, section 3):

- [BrunoEasterly1998] Bruno, M. & Easterly, W. (1998). Inflation crises and long-run growth. *Journal of Monetary Economics* 41(1), 3-26. https://doi.org/10.1016/S0304-3932(97)00063-9. Source of the 40% annual-inflation threshold for a high-inflation crisis, used to define inflation stabilizations.
- [AlesinaArdagna2010] Alesina, A. & Ardagna, S. (2010). Large changes in fiscal policy: Taxes versus spending. *Tax Policy and the Economy* 24, 35-68. https://doi.org/10.1086/649828. Source of the 1.5%-of-GDP one-year improvement in the (cyclically-adjusted primary) balance that defines a large fiscal adjustment, used to define fiscal consolidations.
- [IMF2011ARA] IMF (2011). *Assessing Reserve Adequacy*. IMF Policy Paper, 14 February 2011. https://www.imf.org/external/np/pp/eng/2011/021411b.pdf. Source of the three-months-of-imports benchmark ("a traditional benchmark") and of reserves as 20% of broad money ("often cited as an upper end"), used to split programs by their initial reserves.
- Devries et al. (2011), action-based record of legislated consolidation measures (Part A), the alternative criterion for fiscal consolidations.
- Hanke & Krus (2013), above, list of hyperinflations; a program started during an episode or within 12 months after it ended counts as a hyperinflation stabilization.

**Tradable and nontradable sectors** (METHODOLOGY.md, section 4.7):

- Kehoe, T. J. & Ruhl, K. J. (2009). Sudden stops, sectoral reallocations, and the real exchange rate. *Journal of Development Economics* 89(2), 235-249. https://doi.org/10.1016/j.jdeveco.2009.01.003. Also Federal Reserve Bank of Minneapolis Staff Report 414 (2008), where the definition was checked: "agriculture, mining, and manufacturing as the traded goods sector and construction and services as the nontraded goods sector".
- Stockman, A. C. & Tesar, L. L. (1995). Tastes and technology in a two-country model of the business cycle: Explaining international comovements. *American Economic Review* 85(1), 168-185. Earlier use of the same split, cited by Kehoe & Ruhl.
- Betts, C. M. & Kehoe, T. J. (2001), cited by Kehoe & Ruhl (2009) for the same split; not consulted directly.

### Inflation stabilization: general

- [Sargent1982] Sargent, T. J. (1982). The ends of four big inflations. In R. E. Hall (ed.), *Inflation: Causes and Effects*. University of Chicago Press for NBER.
- [Sargent1983] Sargent, T. J. (1983). Stopping moderate inflations: The methods of Poincaré and Thatcher. In R. Dornbusch & M. H. Simonsen (eds.), *Inflation, Debt, and Indexation*. MIT Press.
- [KL1990] Kiguel, M. A. & Liviatan, N. (1990). The inflation-stabilization cycles in Argentina and Brazil. World Bank Policy Research Working Paper 443.
- [KL1992a] Kiguel, M. A. & Liviatan, N. (1992). The business cycle associated with exchange rate-based stabilizations. *World Bank Economic Review* 6(2), 279-305.
- [KL1992b] Kiguel, M. A. & Liviatan, N. (1992). When do heterodox stabilization programs work? Lessons from experience. *World Bank Research Observer* 7(1), 35-57.
- [CV1999] Calvo, G. A. & Végh, C. A. (1999). Inflation stabilization and BOP crises in developing countries. In J. B. Taylor & M. Woodford (eds.), *Handbook of Macroeconomics* 1C, 1531-1614. Elsevier.
- [Bruno1993] Bruno, M. (1993). *Crisis, Stabilization, and Economic Reform: Therapy by Consensus*. Clarendon Press.
- [Brunoetal1988] Bruno, M., Di Tella, G., Dornbusch, R. & Fischer, S. (eds.) (1988). *Inflation Stabilization: The Experience of Israel, Argentina, Brazil, Bolivia, and Mexico*. MIT Press.
- [Heymann1986] Heymann, D. (1986). *Tres ensayos sobre inflación y políticas de estabilización*. CEPAL, Documento de Trabajo 18.

### Hyperinflations and post-war currency reforms

- Cagan, P. (1956). The monetary dynamics of hyperinflation. In M. Friedman (ed.), *Studies in the Quantity Theory of Money*. University of Chicago Press. This is the source of the 50%-a-month definition of hyperinflation.
- [Dornbusch1992] Dornbusch, R. (1992). Monetary problems of post-communism: Lessons from the end of the Austro-Hungarian empire. *Weltwirtschaftliches Archiv* 128(3).
- [DornbuschWolf1990] Dornbusch, R. & Wolf, H. (1990). Monetary overhang and reforms in the 1940s. NBER Working Paper 3456. https://www.nber.org/papers/w3456
- [CasellaEichengreen1993] Casella, A. & Eichengreen, B. (1993). Halting inflation in Italy and France after the Second World War. In M. D. Bordo & F. Capie (eds.), *Monetary Regimes in Transition*. Cambridge University Press.
- [Eichengreen1992] Eichengreen, B. (1992). *Golden Fetters: The Gold Standard and the Great Depression, 1919-1939*. Oxford University Press.
- [Makinen1984] Makinen, G. E. (1984). The Greek stabilization of 1944-46. *American Economic Review* 74(5).
- [BombergerMakinen1983] Bomberger, W. A. & Makinen, G. E. (1983). The Hungarian hyperinflation and stabilization of 1945-1946. *Journal of Political Economy* 91(5).
- [MakinenWoodward1989] Makinen, G. E. & Woodward, G. T. (1989). The Taiwanese hyperinflation and stabilization of 1945-1952. *Journal of Money, Credit and Banking* 21(1).
- [ChouShun-hsin1963] Chou, S. (1963). *The Chinese Inflation, 1937-1949*. Columbia University Press.
- [Rueff1958] Comité Rueff (1958). *Rapport sur la situation financière*.
- [Eder1968] Eder, G. J. (1968). *Inflation and Development in Latin America: A Case History of Inflation and Stabilization in Bolivia*. University of Michigan.
- [Hill2000] Hill, H. (2000). *The Indonesian Economy* (2nd ed.). Cambridge University Press.

### Country studies: Latin America

- Argentina:
  - [Machinea1989] Machinea, J. L. (1989). Stabilization under Alfonsín's government: A frustrated attempt. Documento CEDES 42.
  - [GerchunoffLlach1998] Gerchunoff, P. & Llach, L. (1998). *El ciclo de la ilusión y el desencanto*. Ariel.
  - [LibmanPalazzo2020] Libman, E. & Palazzo, G. (2020). Inflation targeting, disinflation, and debt traps in Argentina. *European Journal of Economics and Economic Policies* 17(1), 78-105.
  - [Law23928] Ley 23.928 (1991), Convertibilidad del Austral.
  - [Law25453] Ley 25.453 (2001), Déficit Cero.
  - [BCRA] Banco Central de la República Argentina, communications and press releases.
  - [BCRA2016] BCRA (2016). Régimen de Metas de Inflación en Argentina (press release).
  - [BCRA2018] BCRA (26 September 2018). Conferencia de prensa de Guido Sandleris.
  - [IMF2025EFF] IMF (2025). Argentina: Request for an Extended Arrangement under the Extended Fund Facility. Country Report.
  - [Seoane2025] Seoane, H. (2025, 28 May). Programa de estabilización en Argentina: ¿qué tan diferente es esta vez? *Nada es Gratis* (blog). The starting conditions of the December 2023 program and a comparison with earlier stabilizations, including consolidated public spending as a share of GDP. https://nadaesgratis.es/admin/programa-de-estabilizacion-en-argentina-que-tan-diferente-es-esta-vez
- Bolivia:
  - [Sachs1986] Sachs, J. D. (1986). The Bolivian hyperinflation and stabilization. NBER Working Paper 2073. https://www.nber.org/papers/w2073
  - [MoralesSachs1987] Morales, J. A. & Sachs, J. D. (1989). Bolivia's economic crisis. In J. D. Sachs (ed.), *Developing Country Debt and the World Economy*. University of Chicago Press.
  - [Morales1989] Morales, J. A. (1989). The inflation stabilization in Bolivia revisited. IISEC, Documento de Trabajo 03/89.
- Brazil:
  - [Modiano1987] Modiano, E. M. (1987). El Plan Cruzado: bases teóricas y limitaciones prácticas. *El Trimestre Económico* 54.
  - [Franco1996] Franco, G. (1996). The Real Plan. PUC-Rio, Texto para Discussão 354.
  - [Bacha2003] Bacha, E. L. (2003). Brazil's Plano Real: A view from the inside. In A. K. Dutt & J. Ros (eds.), *Development Economics and Structuralist Macroeconomics*. Edward Elgar.
  - [DL2283] Decreto-Lei 2.283 (1986), Plano Cruzado.
  - [MP168] Medida Provisória 168 (1990), Plano Collor.
  - [BCB] Banco Central do Brasil, inflation-targeting documents (1999).
- Chile:
  - [CorboSolimano1991] Corbo, V. & Solimano, A. (1991). Chile's experience with stabilization, revisited. World Bank WPS 579.
  - [Hirschman1963] Hirschman, A. O. (1963). *Journeys Toward Progress*. Twentieth Century Fund. See the chapter on Chilean inflation and the Klein-Saks mission.
- Costa Rica: [Lizano1999] Lizano, E. (1999). *Ajuste y crecimiento en la economía de Costa Rica*. Academia de Centroamérica.
- Ecuador:
  - [Jacome1994] Jácome Hidalgo, L. I. (1994). Ecuador: The country's progress from chronic to moderate inflation. *CEPAL Review* 52.
  - [Jacome1994b] Jácome Hidalgo, L. I. (1994). Estabilización de la economía ecuatoriana: el rol del ancla cambiaria. *Coyuntura Económica*.
  - [Law4-2000] Ley para la Transformación Económica del Ecuador N° 4 (2000).
- Guatemala: [ECLAC1987] ECLAC (1987). Guatemala. In *Economic Survey of Latin America and the Caribbean*.
- Mexico:
  - [Cornelius1985] Cornelius, W. A. (1985). Economía política de México en el régimen de De la Madrid. *Investigación Económica* 44(172).
  - [IMF1995MEX] IMF (1995). IMF Approves US$17.8 Billion Stand-by Credit for Mexico. Press Release 95/10, 1 February 1995; and IMF Welcomes New Mexican Economic Measures, News Brief 95/8, March 1995. https://www.imf.org/external/np/sec/pr/1995/pr9510.htm
- Nicaragua:
  - [ECLAC1994] ECLAC (1994). *Nicaragua: una economía en transición*.
  - [Law306-1988] Ley 306 (1988), Conversión monetaria.
- Peru:
  - [Lago1991] Lago, R. (1991). The illusion of pursuing redistribution through macropolicy: Peru's heterodox experience, 1985-1990. In R. Dornbusch & S. Edwards (eds.), *The Macroeconomics of Populism in Latin America*. University of Chicago Press.
  - [ParedesSachs1991] Paredes, C. & Sachs, J. (eds.) (1991). *Peru's Path to Recovery*. Brookings Institution.
- Uruguay:
  - [HansonDeMelo1983] Hanson, J. & de Melo, J. (1983). The Uruguayan experience with liberalization and stabilization, 1974-1981. *Journal of Interamerican Studies and World Affairs* 25(4).
  - [FernandezCastro1997] Fernández Castro, R. (1997). El plan de estabilización de 1990. *Revista de Economía* 4(2).
- Venezuela:
  - [FajardoOrtiz2015] Fajardo, E. J. & Ortiz, H. R. (2015). Programas de estabilización macroeconómica: lecciones y alternativas para Venezuela. *Revista Venezolana de Análisis de Coyuntura* 21(2).
  - [VEN2018GO] República Bolivariana de Venezuela (2018). *Gaceta Oficial* No. 41.452, 2 August 2018: monetary redenomination (bolívar soberano, five zeros removed) effective 20 August 2018. https://www.bcv.org.ve/system/files/documentos_juridicos/g.o._n_41.452.pdf

### Country studies: other regions

- Turkey:
  - [CelasunRodrik1989] Celasun, M. & Rodrik, D. (1989). Debt, adjustment and growth: Turkey. In J. D. Sachs & S. M. Collins (eds.), *Developing Country Debt and Economic Performance*, vol. 3. University of Chicago Press for NBER.
  - [CBRT] Central Bank of the Republic of Türkiye, program documents and monetary-policy announcements.
  - [IMF1995TUR] IMF (1995). IMF Approves Extension and Augmentation of Stand-by Credit to Turkey. Press Release 95/26 (records the stand-by approved on 8 July 1994 in support of the April 1994 program). https://www.imf.org/en/News/Articles/2015/09/14/01/49/pr9526
  - [IMF1999TUR] IMF (1999). IMF Approves US$4 Billion Stand-By Credit for Turkey. Press Release 99/66, 22 December 1999. https://www.imf.org/external/np/sec/pr/1999/pr9966.htm
  - [IMF2001TUR] IMF (2001). IMF Approves Augmentation of Turkey's Stand-By Credit to US$19 Billion. Press Release 01/23, 15 May 2001. https://www.imf.org/external/np/sec/pr/2001/pr0123.htm
- Vietnam: [Dollar1994] Dollar, D. (1994). Macroeconomic management and the transition to the market in Vietnam. *Journal of Comparative Economics* 18(3).
- Bosnia and Herzegovina:
  - [Dayton1995] General Framework Agreement for Peace in Bosnia and Herzegovina (1995), Annex 4 (the Constitution, including the central bank's currency-board rules).
  - [IMF1998BIH] IMF (1998). IMF Approves Stand-by for Bosnia and Herzegovina. Press Release 98/19, 29 May 1998 (currency board; the Central Bank was established on 11 August 1997). https://www.imf.org/external/np/sec/pr/1998/pr9819.htm
- Yugoslavia: [Gaspari1990] Gaspari, M. (1990). Paper on the Yugoslav stabilization program of December 1989, in *Central Banking Issues in Emerging Market-Oriented Economies*, Federal Reserve Bank of Kansas City symposium, Jackson Hole, 23-25 August 1990. The exact title is still to be confirmed (the Kansas City Fed server could not be reached).
- Lebanon: [EkenEtAl1995] Eken, S., Cashin, P., Erbas, S. N., Martelino, J. & Mazarei, A. (1995). *Economic Dislocation and Recovery in Lebanon*. IMF Occasional Paper 120. https://doi.org/10.5089/9781557754592.084
- Zimbabwe: [RBZ] Reserve Bank of Zimbabwe, monetary policy statements.
- Sri Lanka: [CBSL] Central Bank of Sri Lanka, monetary policy reviews, 2022-23.
- Algeria: [IMF1998DZA] IMF (1998). *Algeria: Stabilization and Transition to the Market*. Occasional Paper 165.
- Democratic Republic of the Congo: [IMF2001COD] IMF (2001). Democratic Republic of the Congo: 2001 Article IV Consultation and Discussions on a Staff-Monitored Program. Country Report 01/114 (the exchange rate was floated on 26 May 2001).
- Egypt:
  - [IMF2024EGY] IMF (2024). Arab Republic of Egypt: First and Second Reviews Under the Extended Arrangement Under the Extended Fund Facility, and Request for Augmentation and Rephasing of Access. Country Report 24/98.
  - [IMF2017EGY] IMF (2017). Arab Republic of Egypt: Request for Extended Arrangement under the Extended Fund Facility. Country Report 17/14.
- Ghana:
  - [KapurEtAl1991] Kapur, I., Hadjimichael, M. T., Hilbers, P., Schiff, J. & Szymczak, P. (1991). *Ghana: Adjustment and Growth, 1983-91*. IMF Occasional Paper 86. https://doi.org/10.5089/9781557751829.084
  - [IMF2023GHA] IMF (2023). Ghana: Request for an Arrangement under the Extended Credit Facility.
- Uganda: [SharerEtAl1995] Sharer, R. L., De Zoysa, H. R. & McDonald, C. A. (1995). *Uganda: Adjustment with Growth, 1987-94*. IMF Occasional Paper 121. https://doi.org/10.5089/9781557754615.084
- Zambia: [StasavageMoyo2000] Stasavage, D. & Moyo, D. (2000). Are cash budgets a cure for excess fiscal deficits (and at what cost)? *World Development* 28(12), 2105-2122.
- Romania:
  - [IMF1997ROU] IMF (1997). IMF Approves Stand-by Credit for Romania. Press Release 97/20, 23 April 1997. https://www.imf.org/external/np/sec/pr/1997/pr9720.htm
  - [IMF2010ROU] IMF (2010). Romania: Staff Report for the 2010 Article IV Consultation and Fourth Review Under the Stand-By Arrangement. Country Report 10/227.
- Hungary:
  - [IMF1995HUN] IMF (1995). IMF, Hungary Continue Dialogue; Camdessus Welcomes Measures. News Brief 95/14 (on the March 1995 package). https://www.imf.org/external/np/sec/nb/1995/nb9514.htm
  - [IMF2007HUN] IMF (2007). Hungary: 2007 Article IV Consultation. Country Report 07/250. https://www.imf.org/external/pubs/ft/scr/2007/cr07250.pdf
- Estonia and Lithuania: [PurfieldRosenberg2010] Purfield, C. & Rosenberg, C. (2010). Adjustment under a currency peg: Estonia, Latvia and Lithuania during the global financial crisis 2008-09. IMF Working Paper 10/213.
- Jamaica: [IMF2013JAM] IMF (2013). Jamaica: Request for an Arrangement Under the Extended Fund Facility. Country Report 13/126.
- Sri Lanka: [IMF2023LKA] IMF (2023). Sri Lanka: Request for an Extended Arrangement under the Extended Fund Facility. Country Report 23/116.

### Advanced-economy disinflations and fiscal consolidations

- [GoodfriendKing2005] Goodfriend, M. & King, R. G. (2005). The incredible Volcker disinflation. *Journal of Monetary Economics* 52(5).
- [Britton1991] Britton, A. (1991). *Macroeconomic Policy in Britain, 1974-87*. Cambridge University Press.
- [Burk&Cairncross1992] Burk, K. & Cairncross, A. (1992). *Goodbye, Great Britain: The 1976 IMF Crisis*. Yale University Press.
- [Sachs-Wyplosz1986] Sachs, J. & Wyplosz, C. (1986). The economic consequences of President Mitterrand. *Economic Policy* 1(2).
- [BancaItalia] Banca d'Italia, historical documentation on the Treasury-Bank "divorzio" (July 1981).
- [Spain1977] Pactos de la Moncloa (October 1977), official text.
- [AndersenGudmundsson1998] Andersen, P. S. & Gudmundsson, M. (1998). Inflation and disinflation in Iceland. BIS Working Paper 52 (also Central Bank of Iceland Working Paper 1). https://www.bis.org/publ/work52.htm
- [RBNZ] Reserve Bank of New Zealand Act 1989 and the first Policy Targets Agreement (March 1990).
- [BoC] Bank of Canada and Department of Finance, joint announcement of inflation-reduction targets (February 1991).
- [BlanchardGriffithsGruss2013] Blanchard, O., Griffiths, M. & Gruss, B. (2013). Boom, bust, recovery: Forensics of the Latvia crisis. *Brookings Papers on Economic Activity*, Fall 2013.
- [IMF2010GRC] IMF (2010). Greece: Request for Stand-By Arrangement. Country Report 10/111.
- [IMF1983PRT] IMF (1983). Portugal - Stand-By Arrangement and Compensatory Financing Facility Purchase. Press Release 83/69, 7 October 1983 (IMF Archives; staff paper EBS/83/196).
- [IMF2008ISL] IMF (2008). Iceland: Request for Stand-By Arrangement. Country Report 08/362.
- [ITA_DL201_2011] Italy, Decreto-legge 6 dicembre 2011, n. 201 ("Salva Italia"), converted by Legge 22 dicembre 2011, n. 214.
- [IMF2013CYP] IMF (2013). Cyprus: Request for an Arrangement Under the Extended Fund Facility. Country Report 13/125.
- [IMF2011PRT] IMF (2011). Portugal: Request for a Three-Year Arrangement Under the Extended Fund Facility. Country Report 11/127. https://www.imf.org/en/Publications/CR/Issues/2016/12/31/Portugal-Request-for-a-Three-Year-Arrangement-Under-the-Extended-Fund-Facility-24908

---

## Documents still to be pinned down

In `sources.csv` the column `verified = N` marks a source whose exact document has not been checked yet. One key remains: Gaspari1990 (Yugoslavia 1990), whose exact title is still to be confirmed. Yugoslavia 1990 is also sourced to Hanke & Krus (2013).
