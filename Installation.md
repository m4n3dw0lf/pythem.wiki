#Installation Guide

## Dependencies
 - libasound-dev libjack-jackd2-dev portaudio19-dev python-pyaudio build-essential python-dev libnetfilter-queue-dev
libespeak1 libffi-dev libssl-dev libpcap-dev

## Installation
- $sudo apt-get update

- $sudo apt-get install libasound-dev libjack-jackd2-dev portaudio19-dev python-pyaudio build-essential python-dev libnetfilter-queue-dev libespeak1 libffi-dev libssl-dev libpcap-dev
 > Install dependencies, in this case with apt-get, but you can use any GNU/Linux packet manager that can get the dependencies. 

- $sudo git clone https://github.com/m4n3dw0lf/PytheM/

- $cd PytheM

- $sudo pip install -r requirements.txt 

Now you are ready to rock:<br /> 
- $sudo ./pythem
