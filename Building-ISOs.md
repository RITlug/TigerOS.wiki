# Building TigerOS ISOs
1. Edit ci-build-mock.sh and ci-pungi.sh to point to the appropriate kickstart
  * For testing ISOs: https://raw.githubusercontent.com/RITlug/TigerOS/devel/tigeros.ks
  * For release ISOs: https://raw.githubusercontent.com/RITlug/TigerOS/master/tigeros.ks
2. Run `ci-build-mock.sh` to generate live cd
3. Run `ci-pungi.sh` to generate the source ISO
4. Verify all permissions and locations for generated files
