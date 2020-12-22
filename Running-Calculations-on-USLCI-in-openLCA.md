# Running Calculations on USLCI in openLCA

## Use **_'As Defined in Process'_** as Default Allocation Method

Using &#39;NONE&#39; or &#39;CAUSAL&#39; as the default allocation method, as designated by data providers in many USLCI multi-output processes, can produce unexpected LCI &amp; LCIA results in oLCA. The &#39;PHYSICAL&#39; and &#39;ECONOMIC&#39; default methods produce expected results. As such, you must select **_&#39;AS DEFINED IN PROCESS&#39_**; when running calculations in openLCA in order to produce the correct results. 

See [this double-counting thread on allocation](https://ask.openlca.org/2281/allocation-in-multifunctional-processes) and this [unit properties in allocation thread](https://github.com/GreenDelta/olca-app/issues/83) in the openLCA issues/Q&amp;A and GitHub Issues lists, respectively.

<br>
<br>

## [FEDEFL-Adapted LCI & LCIA Methods](https://github.com/uslci-admin/uslci-content/wiki/FEDEFL-Adapted-LCI-&-LCIA-Methods)