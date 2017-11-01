TigerOS currently has CI through a Jenkins CI server that triggers a run of the ci-build-mock or ci-build script on pushes to the master branch of this repo. 

The jenkins instance is currently configured to run scripts from the root directory of the cloned repo.

## Jenkins Config
```
if [ ! -d tigeros/ ]; then
    git clone -b devel https://github.com/ritlug/tigeros
    chmod +x tigeros/build-scripts/ci-build-mock.sh
fi
cd tigeros/
git pull
sudo build-scripts/ci-build-mock.sh
```