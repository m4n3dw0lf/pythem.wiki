# Commands Reference

## SECTION - CORE 

- **help**:	        Print the help message.


- **exit/quit**:	Leave the program.


- **set**:		Set a variable's value.

 arguments:

  - interface
  - gateway
  - target
  - file
  - arpmode

  examples:
```
   pythem> set interface
   [+] Enter the interface:
             or
   pythem> set interface wlan0
```

- **print**:	       Print a variable's value.

  examples:
```
   pythem> print gateway
```

## SECTION - NETWORK AND MAN-IN-THE-MIDDLE


- **scan**:		Make a tcp/manualport/arp scan.

 > Should be called after setting interface and target

  examples:
```
   pythem> scan
   [*] Select one scan mode, options = tcp/arp/manual
   [+] Scan mode:
	   or
   pythem> scan tcp
```

- **arpspoof**:		Start or stop an arpspoofing attack.

 > Optional setting arpmode to select arpspoofing mode, should be filled with rep or req 
 
 > rep to spoof responses, req to spoof requests

 arguments:

  - start
  - stop

  examples:
```
   arpspoof start
   arpspoof stop
```

- **dnsspoof**:		Start a dnsspoofing attack.

 > Should be called after an arpspoofing attack has been started

  examples:
```
   pythem> dnsspoof start
   pythem> dnsspoof stop
```

- **sniff**:		Start sniffing packets.

 > Should be called after setting an interface

 sniff custom filters:
  - http
  - dns
  
  examples:
```
   pythem> sniff http
	  or
   pythem> sniff
   [+] Enter the filter: port 1337 and host 10.0.1.5  (tcpdump-like format)
```

- **pforensic**:	Start a packet-analyzer

 > Should be called after setting interface and  a file with a .pcap file

  examples:
```
   pythem> pforensic
   pforensic> help
```

## SECTION - EXPLOIT DEVELOPMENT AND REVERSE ENGINEERING


- **xploit**:		Interactive stdin or tcp exploit development shell

 > The stdin argument should be called after setting file
 
 > The tcp argument should be called after setting target

 arguments:
  - stdin
  - tcp
 
  examples:
```
   pythem> set file ./exec

   pythem> xploit stdin
           or
   pythem> xploit
   [*] Select one xploit mode, options = stdin/tcp
   [+] Exploit mode:

   xploit> help
```

- **fuzz**:	        Start a local file stdin fuzzer or a tcp fuzzer

 > The stdin should be called after setting file
 
 > The tcp should be called after setting target

 arguments:

  - stdin	
  - tcp		

  examples:
```
   pythem> fuzz stdin
   pythem> fuzz tcp
```

## SECTION - BRUTE-FORCE


- **brute-force**:	Start a brute-force attack.

 > Should be called after setting a target and a word-list file path

 arguments:

  - ssh		| ip address as target
  - url		| url (with http:// or https://) as target
  - webform	| url (with http:// or https://) as target

  examples:
```
   pythem> brute-force webform
   pythem> brute-force ssh
```

## SECTION - UTILS


- **geoip**:		Approximately geolocate the location of an IP address.

 > Should be called after setting target (ip address)

  examples:
```
   pythem> geoip
	  or
   pythem> geoip 8.8.8.8 (without setting target)
```


- **decode/encode**:	Decode or encode a string with a chosen pattern

  examples:
```
   pythem> decode base64
   [*] String to be decoded:
            or
   pythem> encode hex
   [*] String to be encoded:
```

- **cookiedecode**:	Decode a base64 url encoded cookie value.

  example:
```
   pythem> cookiedecode
```

> Anything else will be executed in the terminal like ls, nano, cat, etc.

## Jarvis - voice-controlled assistant
link: https://github.com/m4n3dw0lf/Jarvis

- **jarvis**

 > type jarvis-help to see the jarvis help page.

  examples:
```
   pythem> jarvis	  (Call Jarvis in speech recognition mode)

   pythem> jarvis-help    (Print the Jarvis help message)

   pythem> jarvis-log     (Check the Jarvis log)
   [+] Jarvis log system.
   [.] Error log  - type: err 
   [.] Output log - type: out
   [+] Select:
           or
   pythem> jarvis-log err

   pythem> jarvis-say     (Ask Jarvis to say something)
   [+] Jarvis speaker:
	  or
   pythem> jarvis-say hello my name is jarvis.

   pythem> jarvis-read 	  (Should be called after setting file.)
   	  or
   pythem> jarvis-read file.txt
```