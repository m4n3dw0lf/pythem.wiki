#Installation Guide

## Dependencies
 - build-essential 
 - python-dev 
 - libnetfilter-queue-dev
 - libffi-dev 
 - libssl-dev 
 - libpcap-dev
 - libjpeg62-turbo-dev
 - libxml2-dev 
 - libxslt1-dev
 - tcpdump

## Installation
- $sudo apt-get update

- $sudo apt-get install build-essential python-dev libnetfilter-queue-dev libffi-dev libssl-dev libpcap-dev libjpeg62-turbo-dev libxml2-dev libxslt1-dev tcpdump
 > Install dependencies, in this case with apt-get, but you can use any GNU/Linux packet manager that can get the dependencies. 

- $sudo git clone https://github.com/m4n3dw0lf/PytheM

- $cd PytheM

- $sudo pip install -r requirements.txt 

Run with:<br /> 
- $sudo ./pythem.py
