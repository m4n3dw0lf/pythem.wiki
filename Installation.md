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
$sudo apt-get update
$sudo apt-get install build-essential python-dev tcpdump python-capstone
$sudo apt-get install libnetfilter-queue-dev libffi-dev libssl-dev
$sudo git clone https://github.com/m4n3dw0lf/pythem
$cd pythem
$sudo pip install -r requirements.txt 

Run with:
$sudo ./pythem.py
```