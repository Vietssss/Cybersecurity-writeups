#SickOs 1.1

##Reconnaissance 

I start with the reconnaissance to find the target's IP.

```bash 
sudo netdiscover -r 192.168.1.0/24
```
The result indicates the 4 ip address of 3 active end hosts in the LAN and 2 of ip (192.168.1.106 and 192.168.1.108) belong to Windows 7 and metasploit. Therefore, 192.168.107 is the ip address of the SickOs 1.1 

```bash
                     
 4 Captured ARP Req/Rep packets, from 4 hosts.   Total size: 240                                                                              
 _____________________________________________________________________________
   IP            At MAC Address     Count     Len  MAC Vendor / Hostname      
 -----------------------------------------------------------------------------
 192.168.1.1     00:50:56:b7:2f:de      1      60  VMware, Inc.                                                                              
 192.168.1.106   00:50:56:b7:9b:7d      1      60  VMware, Inc.                                                                              
 192.168.1.107   00:50:56:b7:01:6e      1      60  VMware, Inc.                                                                              
 192.168.1.108   00:50:56:b7:f3:65      1      60  VMware, Inc. 
```

#Enumeration

To double check the 192.168.1.107 ip address is the SickOs 1.1, I 
```bash
sudo nmap -sS -sV -O 192.168.1.107
``` 
in stead of 
```bash
sudo nmap -A -T4 -p- 192.168.1.07
```
As the -sS will conduct the nmap faster, less traffic and by -sV it will provided the service on that port.
Instead of common nmap command -A -T4 -p- will take a long time for 65535 ports fully scanned aggressively 

```bash
┌──(kali㉿kali)-[~]
└─$ sudo nmap -sS -sV -O 192.168.1.107
Starting Nmap 7.94SVN ( https://nmap.org ) at 2026-06-20 13:09 AEST
Nmap scan report for 192.168.1.107
Host is up (0.00014s latency).
Not shown: 997 filtered tcp ports (no-response)
PORT     STATE  SERVICE    VERSION
22/tcp   open   ssh        OpenSSH 5.9p1 Debian 5ubuntu1.1 (Ubuntu Linux; protocol 2.0)
3128/tcp open   http-proxy Squid http proxy 3.1.19
8080/tcp closed http-proxy
MAC Address: 00:50:56:B7:01:6E (VMware)
Aggressive OS guesses: Linux 3.2 - 4.9 (95%), Linux 4.2 (92%), Linux 3.10 - 4.11 (92%), Linux 3.13 (91%), Linux 3.13 - 3.16 (91%), OpenWrt Chaos Calmer 15.05 (Linux 3.18) or Designated Driver (Linux 4.1 or 4.4) (91%), Linux 4.10 (91%), Android 5.0 - 6.0.1 (Linux 3.4) (91%), Linux 3.10 (91%), Linux 3.2 - 3.10 (91%)
No exact OS matches for host (test conditions non-ideal).
Network Distance: 1 hop
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

OS and Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 19.56 seconds
```

From the result of Nmap, I found that the target running 3 services
  - SSH running on tcp port 22
  - HTTP Proxy (squid) running on tcp port 3128
  - CLosed HTTP Proxy on TCP port 8080

From the 3 services, I 

```bash
┌──(kali㉿kali)-[~]
└─$ sudo nikto -h 192.168.1.107 --useproxy 192.168.1.107:3128
- Nikto v2.5.0
---------------------------------------------------------------------------
+ Target IP:          192.168.1.107
+ Target Hostname:    192.168.1.107
+ Target Port:        80
+ Proxy:              192.168.1.107:3128
+ Start Time:         2026-06-20 14:00:44 (GMT10)
---------------------------------------------------------------------------
+ Server: Apache/2.2.22 (Ubuntu)
+ /: Retrieved via header: 1.0 localhost (squid/3.1.19).
+ /: Retrieved x-powered-by header: PHP/5.3.10-1ubuntu3.21.
+ /: The anti-clickjacking X-Frame-Options header is not present. See: https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/X-Frame-Options
+ /: Uncommon header 'x-cache-lookup' found, with contents: MISS from localhost:3128.
+ /: The X-Content-Type-Options header is not set. This could allow the user agent to render the content of the site in a different fashion to the MIME type. See: https://www.netsparker.com/web-vulnerability-scanner/vulnerabilities/missing-content-type-header/
+ /robots.txt: Server may leak inodes via ETags, header found with file /robots.txt, inode: 265381, size: 45, mtime: Sat Dec  5 11:35:02 2015. See: http://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2003-1418
+ : Server banner changed from 'Apache/2.2.22 (Ubuntu)' to 'squid/3.1.19'.
+ /: Uncommon header 'x-squid-error' found, with contents: ERR_INVALID_URL 0.
+ Apache/2.2.22 appears to be outdated (current is at least Apache/2.4.54). Apache 2.2.34 is the EOL for the 2.x branch.
+ /index: Uncommon header 'tcn' found, with contents: list.
+ /index: Apache mod_negotiation is enabled with MultiViews, which allows attackers to easily brute force file names. The following alternatives for 'index' were found: index.php. See: http://www.wisec.it/sectou.php?id=4698ebdc59d15,https://exchange.xforce.ibmcloud.com/vulnerabilities/8275
+ /cgi-bin/status: Uncommon header '93e4r0-cve-2014-6278' found, with contents: true.
+ /cgi-bin/status: Site appears vulnerable to the 'shellshock' vulnerability. See: http://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2014-6271
+ /: Web Server returns a valid response with junk HTTP methods which may cause false positives.
+ /?=PHPB8B5F2A0-3C92-11d3-A3A9-4C7B08C10000: PHP reveals potentially sensitive information via certain HTTP requests that contain specific QUERY strings. See: OSVDB-12184
+ /?=PHPE9568F36-D428-11d2-A769-00AA001ACF42: PHP reveals potentially sensitive information via certain HTTP requests that contain specific QUERY strings. See: OSVDB-12184
+ /?=PHPE9568F34-D428-11d2-A769-00AA001ACF42: PHP reveals potentially sensitive information via certain HTTP requests that contain specific QUERY strings. See: OSVDB-12184
+ /?=PHPE9568F35-D428-11d2-A769-00AA001ACF42: PHP reveals potentially sensitive information via certain HTTP requests that contain specific QUERY strings. See: OSVDB-12184
+ /icons/README: Apache default file found. See: https://www.vntweb.co.uk/apache-restricting-access-to-iconsreadme/
+ /#wp-config.php#: #wp-config.php# file found. This file contains the credentials.
+ 8919 requests: 9 error(s) and 20 item(s) reported on remote host
+ End Time:           2026-06-20 14:03:53 (GMT10) (189 seconds)
---------------------------------------------------------------------------
+ 1 host(s) tested
```


```bash
-----------------
DIRB v2.22    
By The Dark Raver
-----------------

START_TIME: Sun Jun 21 19:16:00 2026
URL_BASE: http://192.168.1.107/
WORDLIST_FILES: /usr/share/dirb/wordlists/common.txt
PROXY: 192.168.1.107:3128

-----------------

GENERATED WORDS: 4612                                                          

---- Scanning URL: http://192.168.1.107/ ----
+ http://192.168.1.107/cgi-bin/ (CODE:403|SIZE:289)                                                                                            
+ http://192.168.1.107/connect (CODE:200|SIZE:109)                                                                                             
+ http://192.168.1.107/index (CODE:200|SIZE:21)                                                                                                
+ http://192.168.1.107/index.php (CODE:200|SIZE:21)                                                                                            
+ http://192.168.1.107/robots (CODE:200|SIZE:45)                                                                                               
+ http://192.168.1.107/robots.txt (CODE:200|SIZE:45)                                                                                           
+ http://192.168.1.107/server-status (CODE:403|SIZE:294)                                                                                       
                                                                                                                                               
-----------------
END_TIME: Sun Jun 21 19:16:01 2026
DOWNLOADED: 4612 - FOUND: 7
```
