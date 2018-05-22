In general, TigerOS packages should follow the guidelines at [https://fedoraproject.org/wiki/Packaging:Guidelines](https://fedoraproject.org/wiki/Packaging:Guidelines) with the following additions: 

* TigerOS **MUST NOT** redistribute software that was originally under a license that does not permit redistribution.
* TigerOS **MUST NOT** relicense said software to permit redistribution. 
* All code contributed to TigerOS **MUST** be under a FOSS license and compatible with the licenses of the other parts of the system.
* TigerOS RPM packages should follow the same design flow

## Special notes for creating a TigerOS package
* Packages that do not replace upstream Fedora version should install into `/usr/local/bin` or an appropriate directory in accordance with the [FHS](http://refspecs.linuxfoundation.org/FHS_3.0/fhs/index.html).
* Packages that do replace the upstream Fedora version should include a `conflicts` and an `obsoletes` statement for the Fedora package it replaces. All packages that replace upstream versions should be tested to ensure compatibility.