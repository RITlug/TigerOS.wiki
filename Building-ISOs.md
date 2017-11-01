# Building TigerOS ISOs

**These instructions are for manually building the ISO, if you want to automate the process, please see the [TigerOS CI](https://github.com/RITlug/TigerOS/wiki/TigerOS-CI) page instead.**

1. Make sure the following packages are installed:
  - mock
  - git
2. Clone the repo `https://github.com/ritlug/tigeros` - if you want the devel branch, use `-b devel` (if you already have it cloned you can use `git pull` instead)
3. cd into the git folder (`cd tigeros/`)
4. make sure the `make-iso.sh` file is executable (`chmod +x make-iso.sh`)
5. Run `make-iso.sh` as root (`sudo ./make-iso.sh`)
6. Wait for mock to finish running. This can take a long time (40+ minutes on a good computer).

Info about another effort to build Fedora ISOs that may be helpful for debugging the build process [Fedora Respins SIG](https://pagure.io/RespinsSIG/SOPs)