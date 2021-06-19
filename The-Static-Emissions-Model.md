
[The Static Emissions Model](https://github.com/JesperWe/grff-portal/blob/main/reference-models/Static_emissions_model_210511_2017.xlsx) - uses a range of constant values taken mainly from the IPCC process to convert volumes of gas and oil into energy, and then a second range to convert energy into emissions. 

## <a name=combustion_emissions>Scope 3 Emissions</a> ##

The current (0.1) version of the model uses ratios and constants established in the scientific process of the Intergovernmental Panel on Climate Change (IPCC). The latest Assessment Report ([AR5](https://www.ipcc.ch/assessment-report/ar5/), published in 2013), refers to values first published in 2006 to assess emissions from crude oil and gas.

The [IPCC approach](https://www.ipcc-nggip.iges.or.jp/public/2006gl/pdf/2_Volume2/V2_1_Ch1_Introduction.pdf) works in two stages. First, a ratio is expressed for the conversion of oil and gas into amounts of energy. Then a second set of ratios are used to convert the energy into emissions. Each of these conversion stages is expressed as a range of low, medium and high for both oil and gas. 

For oil, volume is converted into energy from 40.2 terajoules (TJ) per thousand tonnes (low) to 44.8 TJ. For natural gas the Registry uses the volume-to-energy conversion ratio provided by the BP Statistical Analysis of 36 Petajoules per billion cubic metres.

Conversion into emissions levels is provided by a second range of constants. For oil, these vary from 71.1 (low) through 73.3 (mid) to 75.5 (high) tonnes of CO2E per terajoule. The ratios for gas are lower, reflecting the lower carbon intensity of gas per unit of energy produced by combustion: from 54.3 (low) through 56.1 (mid) to 58.3 tonnes of CO2E per terajoule.

The two separate ranges must be compounded to show the potential range of emissions per volume. For oil, one tonne of crude oil could therefore produce emissions between 2.85 and 3.38 tonnes of CO2E. For gas the range is from 1.95 thousands tonnes of CO2E per million cubic metres to 2.10 thousand tonnes.

## <a name=upstream_emissions>Upstream Emissions</a> ##

Emissions from the upstream are lower than those from the combustion process of fossil fuels, but with an acknowledged much wider range of variance. The Registry's global base for estimating upstream emissions is a data set published by [the International Energy Agency](https://github.com/JesperWe/grff-portal/blob/main/reference-models/IEA_Emissions_intensities_210410.xlsx) in January 2021.

The data set takes 2,204 oil projects around the world, and 1,155 gas projects, representing total global production of each fossil fuel. Each project has estimates and projections for a range of causes of carbon emissions in the upstream, including energy used in the extraction process, flaring, vented and fugitive methane emissions, and transportation into the refining unit. Each of the projects then has an estimate of emissions per barrel (or barrel of oil equivalent, in the case of gas) attached to it.

The project data are anonymised in the IEA data set, so individual producers cannot be directly associated with the upstream emissions intensities. The approach the Registry has therefore adopted is in third steps: first, the estimates are ordered by carbon intensity and multiplied by the volume of production in the project. Second, the cumulative totals of the projects are added. Third the corresponding level of emissions per barrel is selected at the 10th and 90th percentiles (by volume), as well as the weighted average.

The resulting ranges for oil are 21 kg of CO2E per barrel (10th percentile), rising to 57 kgs/barrel (weighted average) and 106 kgs CO2e per barrel (90th percentile). For gas the range starts at 54 kg per boe (10th percentile), through 76 kg / boe (weighted average), rising to 140 kgco2e/boe (90th percentile).

## <a name=methane_factoring>Factorisation of methane as CO2E equivalence </a> ##

The numbers derived for the base upstream emissions projections above use the most common factorisation for methane as carbon dioxide equivalence, that of "GWP100", or the Global Warming Potential of methane over 100 years compared to carbon dioxide. The IPCC process includes two factorisations of methane, GWP100 and GWP20, which tracks the impact of methane in the atmosphere over 20 years.

GWP20 gives a much higher factorisation of methane to carbon dioxide: in the IPCC's Fifth Assessment Report, GWP100 was given as a range between 28 and 34 compared to CO2, whereas GWP20 lies in a range between 84 and 87. The reason is that methane is a much more potent greenhouse gas than carbondioxide but also breaks down in the atmosphere, leading to it becoming less potent over time. 

The Registry's Static Emissions Model offers the option to calculate using GWP20 instead of GWP100. This is achieved by taking the IEA dataset, extracting the methane component which was calculated according to the GWP100 constants, refactoring it to GWP20, and adding back into the projection for overall upstream emissions. 

The GWP20 ranges for upstread emissions for a barrel of crude oil are from 41 kgs per barrel (10th percentile) through 110 kgs (weighted average) to 199 kgs (90th percentile). For gas the numbers are 130 kgs of CO2e per barrel of oil equivalent (10th percentile), through 197 kgs (weighted average) to 431 kgs per boe (90th percentile).

Although GWP100 has been deployed more often to build the estimates included in Greenhouse Gas inventories, the IPCC process states, when offering both ratios, that it does not recommend one rather than another. GWP20 could be of greater analytical value in contexts relating to study of potential feedback loops, for example. The state of New York adopted GWP20 as its main factorisation in regulations in 2019.

It should also be noted that debates about how to factorise methane to create carbon dioxide equivalence figures are ongoing. As well as debate aover the choice of GWP100 versus GWP20, some experts also suggest the GWP approach should be replaced by Global Temperature Potential (GTP), [which was introduced into the IPCC process in 2005.](https://www.gti.energy/wp-content/uploads/2019/02/CMR-Implications-Using-Different-GWP-Time-Horizons-White-Paper-2019.pdf). Some researchers are also suggesting adaptation of the existing GWP methodology to [so-called "GWP*" (GWP Star) calculations.](https://www.youtube.com/watch?v=w9cz5PDo2UQ).

## <a name=opgee_countryspecific>Country- and Project- specific emissions estimates</a> ##

The projections methodology described above serves as the base layer for emissions estimates. Over time the Registry anticipates being able to access projections which are more specific, at country or individual project level. When available, these will help to narrow the range of estimates. A case-by-case approach will be adopted as to whether such narrower ranges of estimate will replace the global ranges altogether, or be used to supplement them.

One example of a dataset that will be integrated are country-level estimates of upstream emissions in crude oil production produced by the [Opgee project at Stanford University](https://eao.stanford.edu/research-areas/opgee). Opgee, whose research has been used to implement the state of California's clean fuel standard, has published carbon intensity estimates for some 950 grades of crude oil, and [aggregated country-level emissions for 91 states.](https://github.com/JesperWe/grff-portal/blob/main/reference-models/OPGEE%20aar6859_Results_Data_MinusMonteCarlo.xlsx).

## Beyond static: life-of-project emissions modelling and measurement ##

Eventually, the Registry's emissions modelling must move beyond a static mode, in which constant correlations are assumed between volumes of fossil fuels and emissions, to time-series mode, in which the question of when emissions may happen becomes a critical factor. This is necessary for at least two reasons. First, a key function of the Registry over time will be to assist in calculations of financial liability because of emissions through carbon pricing. There are indications that many jurisdictions envisage creating a ramp of carbon pricing over the 2020s (i.e. Canada, where carbon taxes will rise from about $30 USD per tonne of CO2 equivalent to about $130 per tonne by 2030). This means the potential future date of emissions is key. Second, as project-level data start to replace generic estimates of emissions, aspects such as project life stage will have a critical impact on emissions estimates. Carbon intensity can rise sharply in mature oil and gas fields, such that overall emissions levels could stay the same, or even rise, even as production volumes of fossil fuels themselves decline.

For this reason the Registry will make a time-series equivalent of emissions projections available by full public launch in October 2021.





