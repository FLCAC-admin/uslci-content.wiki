:earth_americas: As a repository on the [Federal LCA Commons (FLCAC)](https://www.lcacommons.gov), the [US Life Cycle Inventory (USLCI) Database](https://www.lcacommons.gov/lca-collaboration/search/page=1&group=National_Renewable_Energy_Laboratory) is adapting the FLCAC emerging conventions and standards for interoperability and harmonization (please see the [USLCI Data Submission Handbook](https://github.com/uslci-admin/uslci-content/blob/dev/docs/submission_handbook/00-sub-handbook-landing.md) as it evolves to reflect those of the FLCAC draft). 

Since the Winter 2019 update, the USLCI Database has converted to using the [Federal Elementary Flow List (FEDEFL)](https://cfpub.epa.gov/si/si_public_record_report.cfm?dirEntryId=347251&Lab=NRMRL&subject=Land%20and%20Waste%20Management%20Research&showCriteria=0&searchAll=Waste%20Management%20or%20Nitrogen%20Management%20or%20Contaminated%20Sites%20or%20Ground%20Water%20or%20Materials%20Management%20or%20Sediment%20Toxicity&sortBy=revisionDate&startIndex=51&displayIt=Yes). Life cycle inventory (LCI) and life cycle impact assessment (LCIA) methods are also being converted to be compatible with the FEDEFL being adapted by FLCAC. While the full FEDEFL-adapted ReCiPe 2016 E, H, and I plus TRACIv2.1 are available on the FLCAC server, some users have experienced delays in downloading, importing, and running calculations with these methods.

**For the convenience of USLCI Database end-users, these faster workaround resources (see below) are provided for running LCI and LCIA calculations on USLCI (and other FEDEFL-adapted FLCAC data) in openLCA.**

## FEDEFL-Adapted LCIA Methods

This [Methods Folder](https://github.com/uslci-admin/uslci-content/tree/dev/docs/methods) contains the **_ReCiPe 2016 - Midpoint_H_json_NOFLOWS.zip_** and **_TRACI_2.1_json_NOFLOWS.zip_** files that can be quickly downloaded and imported into an openLCA database. These files are LCIA methods that will read your existing LCI database and apply factors for the FEDEFL-adapted elementary flows it contains. In other words, these files do not include the entire ReCiPe and TRACI flow lists, but they do reflect the full method.

These "NO FLOWS" method files allow for faster download, import, and application of the LCIA methods to FEDEFL-adapted databases (e.g., USLCI, EPA Heavy Equipment). The zipped JSON file must be imported to an existing LCI database using the FEDEFL to function as an LCIA method. 

Please note that if you **_add any new datasets_** that contain additional FEDEFL-adapted elementary flows to your database, these "NO FLOWS" LCIA methods need to be re-imported each time; that is, the "NO FLOWS" method should be deleted from the database and then, re-imported to ensure any new flows are captured.

## FEDEFL-Adapted CED Method

This [Methods Folder](https://github.com/uslci-admin/uslci-content/tree/dev/docs/methods) also contains files for a cumulative energy demand (CED) LCI method for FEDEFL-adapted datasets. The CED method is available in three file formats: JSON-LD, ILCD, and the openLCA software .zolca file format. This method was created to support the application of the CED method to FEDEFL-adapted LCI data FLCAC. Simply download the JSON-LD zipped file and import it into your LCI database to apply when running calculations.
***


**NOTE:** _**This is v2 of the CED method; the category _"non-renewable, biomass"_, which accounts for 'Primary forest' elementary flow inputs has been added.**_

***


The CED method is based on the categorization scheme used in Frischknecht et al. (2003) found in the ecoinvent report **_"Implementation of Life Cycle Impact Assessment Methods"_**. All heating values are per the FEDEFL method, and the list of external references is found on the EPA [FEDEFL GitHub](https://github.com/USEPA/Federal-LCA-Commons-Elementary-Flow-List/tree/master/fedelemflowlist/input). For example, the uranium heating value of 500 GJ/kg is based on a 45,000 MWd/t burn-up of 3.5% enriched U in a light water reactor (LWR). This factor is for 'Natural Uranium, in LWR' per the [World-Nuclear Association](https://www.world-nuclear.org/information-library/facts-and-figures/heat-values-of-various-fuels.aspx).

Note that:

 * The method is based on higher heating values (HHV). The HHVs include the evaporation energy of water present in the flue gas. Note that the _Frischknecht et al. (2015) Cumulative energy demand in LCA_ article footprint notes (1): _“The maximum systematic deviation in fossil CED values between approaches using the higher and the lower heating value, respectively, is about 10%.”_ Also, in the article text, authors note: _“The systematic bias in fossil…[between LLV or HHV]…is less than 10%.”_ Also, the older _Frischknecht et al. (1998) article footprint _Einstein’s Lessons for Energy Accounting in LCA_, article footnote (1) offers: _“In the 60ies and 70ies the vapour in the exhaust gas was never condensated to prevent corrosion problems. Therefore, the technology when the statistics were made is the basis for the accounting principle, i.e., the lower heating value (net energy content) is normally used. ANONYMOUS (1975) mentions explicitly that they are aware that the upper heating value is used in statistics in Japan and North America. Nowadays, the best of today’s technology would probably be used, i.e., the upper heating value would be applied.”
 * Wood (_"Wood"_, _"Hardwood"_, _"Softwood"_) and biomass (_"Biomass"_) flows from nature are included in this methodology but must be examined in the context of each specific LCI to flag and account for the energy of material resources due to the frequent use of wood and biomass as material feedstocks.
 * Similarly, the onus of separating the energy of material use of fossil resources is left to the practitioner in the context of each specific application. NOTE: There are exchange comments in USLCI plastic resins datasets where natural gas inputs are intended for material use.
 * Normalization is based on tonne oil equivalents based on the global average factor from the [World-nuclear Association](https://www.world-nuclear.org/information-library/facts-and-figures/heat-values-of-various-fuels.aspx). One tonne of oil equivalent (toe) is equal to 41.868 GJ. Each impact category is given the weighting factor 1 (i.e., are weighted equally). 
 * Other adaptations: The technosphere flow 'Energy, unspecified' is included in the 'Non-renewable, fossil' category as this flow is present in many datasets of USLCI with the exchange comment ("Represents other fossil energy inputs").
 * Not included: Energy from hydrogen from water resources; Energy, recovered; Steam from waste incineration.

### NOTE
Please note that [previous releases](https://github.com/uslci-admin/uslci-content/blob/dev/docs/release_info/release-downloads.md) of the USLCI Database may contain the previously used nomenclature but do not reflect important updates and corrections made alongside the FEDEFL transition (see the [USLCI Press Release](https://github.com/uslci-admin/uslci-content/blob/dev/docs/release_info/press-release.md) and [ChangeLog](https://github.com/uslci-admin/uslci-content/blob/dev/docs/release_info/change-log.md) for details). 

To ensure these important database updates are reflected in your data, it is not recommended to revert to prior versions of the USLCI Database. For guidance on USLCI Versioning & Updating (and more), please see the [USLCI Quick Help Video Series](https://www.youtube.com/playlist?list=PLmIn8Hncs7bFUOyXZNGXwG4LtdoTfLz6Q) on NREL's Learning YouTube channel.
