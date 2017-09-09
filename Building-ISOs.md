# Building TigerOS ISOs
1. Verify that all RPMs and SRPMs are up to date on the download host 
2. Verify that all kickstarts are up to date in git
3. Pull latest build scripts from git
4. Edit ci-build-mock.sh and ci-pungi.sh to point to the appropriate kickstart
   * For testing ISOs: https://raw.githubusercontent.com/RITlug/TigerOS/devel/tigeros.ks
   * For release ISOs: https://raw.githubusercontent.com/RITlug/TigerOS/master/tigeros.ks
5. Run `ci-build-mock.sh` to generate live cd
6. Run `ci-pungi.sh` to generate the source ISO
7. Verify all permissions and locations for generated files

Info about another effort to build Fedora ISOs that may be helpful for debugging the build process [Fedora Respins SIG](https://pagure.io/RespinsSIG/Updated-Lives)