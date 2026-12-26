# Building Better Wii Menu DE

this is a very half-assed build guide i apologize

1. clone repo  
```
git clone https://github.com/DamiansStupidCodeLMAO/Better-Wii-Menu-DE-Flatpak
```  
and enter the folder  
```
cd Better-Wii-Menu-DE-Flatpak
```
2. build for local install  
```
flatpak-builder --user --install --force-clean build-dir ./Flatpak/org.DolphinEmu.dolphin-emu.yml
```
   or as a flatpak bundle using a repo:  
```
flatpak-builder --force-clean --repo=repo build-dir ./Flatpak/org.DolphinEmu.dolphin-emu.yml
flatpak build-bundle repo dolphin-emu.flatpak org.DolphinEmu.dolphin-emu
```
