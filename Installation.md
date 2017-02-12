#Installation Guide

## Dependencies
 - build-essential 
 - python-dev 
 - libnetfilter-queue-dev
 - libffi-dev 
 - libssl-dev 
 - tcpdump

## Installation
```
$sudo apt-get update
$sudo apt-get install build-essential python-dev tcpdump
$sudo apt-get install libnetfilter-queue-dev libffi-dev libssl-dev
$sudo git clone https://github.com/m4n3dw0lf/PytheM
$cd PytheM
$sudo pip install -r requirements.txt 

Run with:
$sudo ./pythem.py
```