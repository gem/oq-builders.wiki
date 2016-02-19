## Create a clean WINE prefix
```bash
# WINEARCH is needed on 64bit installations
$ export WINEARCH=win32
$ export WINEPREFIX=~/oqtest
wineboot
```