* UEFI issue
    * Currently being investigated. May be due to the build box not booting with UEFI. Will try rebuilding on a build box booted with UEFI.
    * Other respins do not use mock. This might be the issue.

* Lockscreen
    * Currently uses the defaults.
    * Should be changed to use our backgrounds.
    * Should be changed to use 12 hour time.

* Using COPR vs self-hosting
    * Using COPR means we don't have to deal with the maintenance of hosting.
    * We seem to be pretty set on COPR, unless we can't use it because of certain licensing issues.

* Package/Distro agnostic focus
    * Bundle out scripts in several different package formats. (deb, rpm, bash...).
    * Probably wouldn't require as much maintenance as it seems.
	* Specialized software for departments doesn't change very often.
    * Would either need to be self-hosted, or spread across different hosts (COPR, Launchpad, etc.).