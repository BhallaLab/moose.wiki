# Packaging 

Repository
[https://github.com/BhallaLab/moose-packages](https://github.com/BhallaLab/moose-packages)
is used for all packaging purposes. Other projects are added as `git-subtree`.
Scripts
[scripts/pull_moose_branch.sh](https://github.com/BhallaLab/moose-full/blob/master/scripts/pull_moose_branch.sh)
and
[script/push_moose_branch.sh](https://github.com/BhallaLab/moose-full/blob/master/scripts/push_moose_branch.sh)
can be used to update the subtree and remote repositories respectively.

This repository (i.e. `moose-packages`) is imported on [launchapd](https://launchpad.net/moose/trunk) and packages are build whenever there is a update to this repository. This repository is also used on [Open Build Service](https://software.opensuse.org/download.html?project=home%3Amoose&package=moose) 

## [[Create DMG image]]
