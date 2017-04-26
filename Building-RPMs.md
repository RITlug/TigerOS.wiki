See [building RPMs for Fedora](https://fedoraproject.org/wiki/How_to_create_an_RPM_package)
## Special notes for TigerOS
* package signing occurs on the server, let the admin know when new SRPMs are in git
* packages that do not replace upstream Fedora version should install into /usr/local/bin or an appropriate directory in accordance with FHS
## Basic process
1. Get sources
2. Write spec file
3. Create source tarball (naming of directories should match the spec file, usually packagename-version)
4. Run `fedpkg --releasever f25 local` in the directory with the tarball and spec
5. Add the SRPM to git, notify admin that package is ready