# About this fork

This is openpilot with one fix for radarless Bosch Hondas (2022+ Civic and similar).

**The problem:** if the car's own LKAS is on, the Honda camera warns "steering required" and then shuts off cruise about 27 seconds after engaging.

**The fix:** while openpilot is engaged, it turns the car's own LKAS off and stops the LKAS button from turning it back on. The change lives in the `opendbc_repo` submodule, on the `lkas-fix` branch of our opendbc fork. It is a port of [commaai/opendbc pull request 3498](https://github.com/commaai/opendbc/pull/3498) by davkg, plus two improvements from [mvl-boston's fork](https://github.com/mvl-boston/opendbc).

Both forks (`openpilot` and `opendbc`) must be under the same GitHub account, because `.gitmodules` looks for opendbc next to this repo.

## Install on the comma

Choose custom software during setup and enter `installer.comma.ai/<github-user>/lkas-fix`. The first boot takes longer than usual because openpilot is built on the device. After that, the comma updates itself from this branch.

To go back to the official version, uninstall openpilot in the settings and install `openpilot.comma.ai`.

## First-time setup on a computer

```bash
export GIT_LFS_SKIP_SMUDGE=1 GIT_LFS_SKIP_PUSH=1
git clone -b lkas-fix https://github.com/<github-user>/openpilot.git
cd openpilot
git submodule update --init opendbc_repo
git remote add upstream https://github.com/commaai/openpilot.git
git -C opendbc_repo remote add upstream https://github.com/commaai/opendbc.git
git -C opendbc_repo checkout lkas-fix
```

## Move to a new openpilot release

Replace `v1.1` with the new release. Push opendbc first, or the comma can't download it.

```bash
NEW=v1.1
git fetch upstream tag $NEW

# 1. Bring the fix onto the opendbc version the release uses
git -C opendbc_repo fetch upstream
git -C opendbc_repo merge $(git rev-parse $NEW:opendbc_repo)
git -C opendbc_repo push origin lkas-fix

# 2. Bring in the openpilot release. A conflict in opendbc_repo is expected here.
git merge --no-commit $NEW
git add opendbc_repo
git commit -m "Merge $NEW"
git push origin lkas-fix
```

If step 1 reports a conflict, or any file besides `opendbc_repo` conflicts in step 2, stop and look at it before pushing. The comma installs whatever is on this branch.

If comma merges the fix, this fork isn't needed any more. Go back to the official version.
