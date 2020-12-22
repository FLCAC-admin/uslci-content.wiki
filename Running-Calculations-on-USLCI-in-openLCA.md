# Running Calculations on USLCI in openLCA

## Use **_'As Defined in Process'_** as Default Allocation Method

Using &#39;NONE&#39; or &#39;CAUSAL&#39; as the default allocation method, as designated by data providers in many USLCI multi-output processes, can produce unexpected LCI &amp; LCIA results in oLCA. The &#39;PHYSICAL&#39; and &#39;ECONOMIC&#39; default methods produce expected results. As such, you must select **_AS DEFINED IN PROCESS_**; when running calculations in openLCA in order to produce the correct results. 

For more information, please see [this double-counting thread on allocation](https://ask.openlca.org/2281/allocation-in-multifunctional-processes) and this [unit properties in allocation thread](https://github.com/GreenDelta/olca-app/issues/83) in the openLCA Q&A and GitHub Issues lists, respectively.

<br>
<br>

## Use FEDEFL-Adapted LCI & LCIA Methods
As a repository on the [Federal LCA Commons (FLCAC)](https://www.lcacommons.gov), the [US Life Cycle Inventory (USLCI) Database](https://www.lcacommons.gov/lca-collaboration/search/page=1&group=National_Renewable_Energy_Laboratory) is adapting the [Federal Elementary Flow List (FEDEFL)](https://cfpub.epa.gov/si/si_public_record_report.cfm?dirEntryId=347251&Lab=NRMRL&subject=Land%20and%20Waste%20Management%20Research&showCriteria=0&searchAll=Waste%20Management%20or%20Nitrogen%20Management%20or%20Contaminated%20Sites%20or%20Ground%20Water%20or%20Materials%20Management%20or%20Sediment%20Toxicity&sortBy=revisionDate&startIndex=51&displayIt=Yes). Life cycle inventory (LCI) and life cycle impact assessment (LCIA) methods are also being converted to be compatible with the FEDEFL being adapted by FLCAC. Please see [FEDEFL-Adapted LCI & LCIA Methods](https://github.com/uslci-admin/uslci-content/wiki/FEDEFL-Adapted-LCI-&-LCIA-Methods) to download FEDEFL-compatible methods to run on the USLCI and other Federal LCA Commons LCI repositories.