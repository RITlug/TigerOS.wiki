We can be found in IRC on #rit-tigeros on Freenode.

_Reminder: testing/feature branches should be deleted when they are merged, unless further work will continue within them._

_This page is a WIP_

## Development Topics:

[TigerOS Design](https://github.com/RITlug/TigerOS/wiki/TigerOS-Design)

[TigerOS Packages & Software](https://github.com/RITlug/TigerOS/wiki/TigerOS-Packages-&-Software)

[TigerOS CI](https://github.com/RITlug/TigerOS/wiki/TigerOS-CI)

## Repo Branches
`master`: The current stable release of TigerOS

`devel`: The development branch for making and testing changes

`devel-f27`: Development branch for upgrading the base to Fedora 27

`nginx-download`: Testing branch containing the Ansible Playbook for the download mirror & other provisioning resources, will be merged into devel (and then master) once it's ready

`nightly`: Branch for Dockerization of TigerOS building

`nightly-f27`: To be deleted once `devel-f27` is verified as working

`tito-script`: Testing for using Tito to automate package building