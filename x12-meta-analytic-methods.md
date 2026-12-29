# 12. Meta-Analytic Methods
Part III — Management Science: Systematic Review & Meta-Analysis


## Sections to cover
- 12.1 Effect sizes — log response ratio (continuous, positive); raw mean difference (signed, e.g. water table); Hedges' g across incommensurate units; variance handling and imputation rules
- 12.2 Models — multilevel mixed-effects (metafor::rma.mv) with study/site random effects and nested observations; cluster-robust variance (RVE); shared-control covariance
- 12.3 Moderators & heterogeneity — a-priori moderator set; interaction tests; I^2, tau^2, prediction intervals; influence/leave-one-out diagnostics
- 12.4 Publication bias & robustness — funnel/Egger within homogeneous subgroups; grey-literature-in/out sensitivity; design-tier sensitivity
- 12.5 Trajectory & gradient models — recovery curves vs time-since-harvest; meta-regression (e.g. delta-WT vs initial water-table depth); orchard plots (orchaRd); evidence-map construction -> supplement/S8_code-session-info

## Water Table Change After Harvest

Water table change after harvest type in cm.

### Clearcut

| Study | Location | Treatment | Soil | Change (cm) | Range (cm) |
|---|---|---|---|---|---|
| Verry 1986 | Minnesota | Clearcut | Organic | 0 | - |
| Roy 1998 | Québec | Clearcut | Organic | +3.3 | +1 to +5 |
| Roy 1998 | Québec | Clearcut | Mineral | +10.7 | +9 to +13 |
| Roy et al. 1997* | Ontario | Clearcut | Organic | +5 | +4 to +6 |
| Pothier et al. 2003* | Québec | 100% basal area removed | Mineral | +22 | - |
| Slesak et al. 2014 | Minnesota | Clearcut (black ash) | Mineral | +30 | +28 to +33 |
| Van Grinsven et al. 2017 | Michigan | All black ash felled | Organic | −7.5 | - |
| Heikurainen & Päivänen 1970 | Finland | Clearcut | Organic | +9.3 | +5.3 to +13.7 |
| Heikurainen 1967 | Finland | Clearcut | Organic | +30 | +20 to +40 |
| Päivänen 1982* | Finland | Clearcut | Organic | +14 | +12 to +16 |
| Lundin 1999* | Sweden | Clearcut | Organic | +17 | - |
| Lundin 2000* | Sweden | Clearcut | Organic | +7.5 | +4 to +11 |
| Sarkkola et al. 2013* | Finland | Clearcut | Organic | +18 | +12 to +37 |
| Leppä et al. 2020a | Finland | Clearcut | Organic | +20 | - |
| Leppä et al. 2020b | Finland | Clearcut | Organic | +18 | - |

### Partial cut

| Study | Location | Treatment | Soil | Change (cm) | Range (cm) |
|---|---|---|---|---|---|
| Verry 1986 | Minnesota | Strip cut | Organic | 0 | - |
| Roy 1998 | Québec | 40% basal area thinning | Organic | +3.8 | +2 to +6 |
| Roy 1998 | Québec | 40% basal area thinning | Mineral | +5.2 | +3 to +7 |
| Jutras et al. 2006* | Québec | Precommercial thinning | Organic | +2 | - |
| Jutras et al. 2006* | Québec | Precommercial thinning | Mineral | +2.3 | +1.5 to +3 |
| Slesak et al. 2014 | Minnesota | Group selection, 20% (black ash) | Mineral | +12.8 | +10 to +15 |
| Roy Proulx et al. 2021 | Québec | 40% basal area removed | Organic | no change | - |
| Heikurainen & Päivänen 1970 | Finland | Thinning 20, 40, 60% | Organic | +3.6 | +0.2 to +6.9 |
| Hökkä & Penttilä 1995* | Finland | Thinning 20-50% | Organic | +2 | +1.7 to +2.3 |
| Päivänen 1980, 1982* | Finland | Thinning 17-30% | Organic | +7.5 | 0 to +15 |
| Lundin 2000* | Sweden | Shelterwood cut | Organic | +7.5 | +2 to +13 |
| Leppä et al. 2020a | Finland | Selection cut to 6-17 m²/ha | Organic | +9.9 | +1 to +18 |
| Leppä et al. 2020b | Finland | Partial cut (70% basal area) | Organic | +5 | - |

### Average change

| Treatment | Region | Experiments | Mean (cm) | 95% interval (cm) |
|---|---|---|---|---|
| Clearcut | North America | 6 | +9.3 | −5.5 to +24 |
| Clearcut | Nordic | 8 | +16.7 | +10.9 to +22.5 |
| Clearcut | All | 14 | +13.5 | +7.3 to +19.8 |
| Partial cut | North America | 4 | +4.9 | −4.1 to +13.8 |
| Partial cut | Nordic | 6 | +5.9 | +2.9 to +9 |
| Partial cut | All | 10 | +5.5 | +2.7 to +8.3 |

![](figures/water_table_change_boxplot.png)

## Water Table Sources

| Authors | Year | Title | Journal / Source | DOI |
| --- | --- | --- | --- | --- |
| Dubé, S., Plamondon, A.P. & Rothwell, R.L. | 1995 | Watering up after clear-cutting on forested wetlands of the St. Lawrence Lowland | Water Resources Research 31(7):1741-1750 | [10.1029/95WR00427](https://doi.org/10.1029/95WR00427) |
| Heikurainen, L. | 1967 | Hakkuun vaikutus ojitettujen soiden vesitalouteen (On the influence of cutting on the water economy of drained peatlands) | Acta Forestalia Fennica 82(2) | [10.14214/aff.7175](https://doi.org/10.14214/aff.7175) |
| Heikurainen, L. & Päivänen, J. | 1970 | The effect of thinning, clear cutting, and fertilization on the hydrology of peatland drained for forestry | Acta Forestalia Fennica 104 | [10.14214/aff.7538](https://doi.org/10.14214/aff.7538) |
| Hökkä, H. & Penttilä, T. | 1995 | Effect of thinning on groundwater table depth in drained peatlands in northern Finland | Suo 46(1):9-19 |  |
| Jutras, S., Plamondon, A.P., Hökkä, H. & Bégin, J. | 2006 | Water table changes following precommercial thinning on post-harvest drained wetlands | Forest Ecology and Management 235(1-3):252-259 | [10.1016/j.foreco.2006.08.335](https://doi.org/10.1016/j.foreco.2006.08.335) |
| Leppä, K., Hökkä, H., Laiho, R., et al. | 2020a | Selection cuttings as a tool to control water table level in boreal drained peatland forests | Frontiers in Earth Science 8:576510 | [10.3389/feart.2020.576510](https://doi.org/10.3389/feart.2020.576510) |
| Leppä, K., Korkiakoski, M., Nieminen, M., et al. | 2020b | Vegetation controls of water and energy balance of a drained peatland forest: Responses to alternative harvesting practices | Agricultural and Forest Meteorology 295:108198 | [10.1016/j.agrformet.2020.108198](https://doi.org/10.1016/j.agrformet.2020.108198) |
| Lundin, L. | 1999 | Effects on hydrology and surface water chemistry of regeneration cuttings in peatland forests | International Peat Journal 9:118-126 |  |
| Lundin, L. | 2000 | Water environment care at peatland forestry practices | Proc. 11th International Peat Congress, Vol. II, 952-961 |  |
| Marcotte, P., Roy, V., Plamondon, A.P. & Auger, I. | 2008 | Ten-year water table recovery after clearcutting and draining boreal forested wetlands of eastern Canada | Hydrological Processes 22(20):4163-4172 | [10.1002/hyp.7020](https://doi.org/10.1002/hyp.7020) |
| Päivänen, J. | 1980 | The effect of silvicultural treatments on the hydrology of old forest drainage areas on peat | IAHS-AISH Publication 130:137-140 |  |
| Päivänen, J. | 1982 | Hakkuun ja lannoituksen vaikutus vanhan metsäojitusalueen vesitalouteen (The effect of cutting and fertilization on the hydrology of an old forest drainage area) | Folia Forestalia 516:1-19 |  |
| Pothier, D., Prévost, M. & Auger, I. | 2003 | Using the shelterwood method to mitigate water table rise after forest harvesting | Forest Ecology and Management 179(1-3):573-583 | [10.1016/S0378-1127(02)00530-3](https://doi.org/10.1016/S0378-1127%2802%2900530-3) |
| Roy, V., Jeglum, J.K. & Plamondon, A.P. | 1997 | Water table fluctuations following clearcutting and thinning on Wally Creek wetlands | In Trettin et al. (eds) Northern Forested Wetlands, 239-251 | [10.1201/9780203745380-17](https://doi.org/10.1201/9780203745380-17) |
| Roy, V. | 1998 | Impacts of the modification of the hydrological regime by clearcutting and draining forested wetlands on growth of natural and planted seedlings | PhD thesis, Université Laval | [PDF](https://www.nlc-bnc.ca/obj/s4/f2/dsk2/ftp03/NQ36321.pdf) |
| Roy Proulx, S., Jutras, S., Leduc, A., et al. | 2021 | Partial harvest in paludified black spruce stand: Short-term effects on water table and variation in stem diameter | Forests 12(3):271 | [10.3390/f12030271](https://doi.org/10.3390/f12030271) |
| Sarkkola, S., Nieminen, M., Koivusalo, H., et al. | 2013 | Domination of growing-season evapotranspiration over runoff makes ditch network maintenance in mature peatland forests questionable | Mires and Peat 11(2):1-11 |  |
| Sikström, U. & Hökkä, H. | 2016 | Interactions between soil water conditions and forest stands in boreal forests with implications for ditch network maintenance | Silva Fennica 50(1):1416 | [10.14214/sf.1416](https://doi.org/10.14214/sf.1416) |
| Slesak, R.A., Lenhart, C.F., Brooks, K.N., D'Amato, A.W. & Palik, B.J. | 2014 | Water table response to harvesting and simulated emerald ash borer mortality in black ash wetlands in Minnesota, USA | Canadian Journal of Forest Research 44(8):961-968 | [10.1139/cjfr-2014-0111](https://doi.org/10.1139/cjfr-2014-0111) |
| Van Grinsven, M.J., Shannon, J.P., Davis, J.C., et al. | 2017 | Source water contributions and hydrologic responses to simulated emerald ash borer infestations in depressional black ash wetlands | Ecohydrology 10(7):e1862 | [10.1002/eco.1862](https://doi.org/10.1002/eco.1862) |
| Verry, E.S. | 1986 | Forest harvesting and water: The Lake States experience | Water Resources Bulletin 22(6):1039-1047 | [10.1111/j.1752-1688.1986.tb00775.x](https://doi.org/10.1111/j.1752-1688.1986.tb00775.x) |
