# Installation Guide

## Dependencies
 - build-essential 
 - python-dev
 - python-capstone
 - libnetfilter-queue-dev
 - libffi-dev 
 - libssl-dev 
 - tcpdump

## Installation
```
#!/bin/bash
sudo apt-get update
sudo apt-get install build-essential python-dev tcpdump python-capstone
sudo apt-get install libnetfilter-queue-dev libffi-dev libssl-dev
git clone https://github.com/m4n3dw0lf/pythem
cd pythem
sudo pip install -r requirements.txt 
```
> Run with:
```
./pythem.py
```

## Create a global executable on PATH
![](https://github.com/m4n3dw0lf/pythem/blob/master/config/run_sample-wiki.png)
> Inside pythem directory execute the following commands:
```
#!/bin/bash
cd pythem
sudo touch /usr/bin/pythem
echo "cd $PWD && sudo ./pythem.py" | sudo tee /usr/bin/pythem
sudo chmod +x /usr/bin/pythem
```
> pop a terminal and run with:
```
pythem
```

## Create a Desktop Shortcut
![](https://github.com/m4n3dw0lf/pythem/blob/master/config/desktopicon-wiki.png)
> Inside pythem directory execute the following commands:
```
#!/bin/bash
cat <<EOT > ~/.local/share/applications/pythem.desktop
[Desktop Entry]
Name=pythem
Exec=pythem
StartupNotify=true
Terminal=true
Type=Application
Icon=$PWD/config/pythemico.png
EOT
```
