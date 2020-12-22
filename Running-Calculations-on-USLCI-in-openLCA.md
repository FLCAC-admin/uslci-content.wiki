# Running Calculations on USLCI in openLCA

## Use **_'As Defined in Process'_** as Default Allocation Method

Using &#39;NONE&#39; or &#39;CAUSAL&#39; as the default allocation method, as designated by data providers in many USLCI multi-output processes, can produce unexpected LCI &amp; LCIA results in oLCA. The &#39;PHYSICAL&#39; and &#39;ECONOMIC&#39; default methods produce expected results. Further, selecting &#39;AS DEFINED IN PROCESS&#39; during calculations also produces expected results. See [this double counting thread on allocation](https://ask.openlca.org/2281/allocation-in-multifunctional-processes) and this [unit properties in allocation thread](https://github.com/GreenDelta/olca-app/issues/83) in the oLCA issues/Q&amp;A and GitHub Issues lists, respectively.

Until default allocation methods for multi-output processes in USLCI are adjusted and additional guidance is provided, NREL recommends using the &#39;AS DEFINED IN PROCESS&#39; default allocation when running calculations on USLCI data in oLCA.
<br>
<br>

## [FEDEFL-Adapted LCI & LCIA Methods](https://github.com/uslci-admin/uslci-content/wiki/FEDEFL-Adapted-LCI-&-LCIA-Methods)