![](https://cdn.discordapp.com/attachments/880310365961998346/1026089849335332904/USER_GUIDE.png)
# Introduction
### About the Toolkit:
In its simplest definition, Deakin Detonator Toolkit is a penetration testing toolkit. 

Made by University students, DDT is our capstone project, completed over successive trimesters. The toolkit allows you to make use of a variety of tools, without needing the “know how” of each command.

We have simplified the penetration testing experience for both newcomers who are still learning and those who have been hacking for years.

### Executing the Toolkit:
Upon executing the toolkit, the user will be met witha Graphical User Interface (GUI) that has been built with use of Mantine, ReactJS and TypeScript, and shipped as a desktop client via Tauri. 

The **About** page will be displayed on default.

![](https://cdn.discordapp.com/attachments/880310365961998346/1025376993761579100/unknown.png)

The toolkit includes 5 sections **About/ Tools/ Attack Vectors/ Walkthroughs/ References** and features an option to switch between Light and Dark mode.



# Tools
## About the Tools
To begin, navigate to the Tools tab on the left-hand side of the application.
TheDDT features a number of useful tools that can assist with penetration testing or system monitoring. These include:
* Nmap
* SMB Enumeration•SNMP-Check
* Shodan API
* Dirb
* JohnTheRipper
* Hashcat
* Hydra
* Urlsnarf
* SearchSploit
* SMG-Ghost Scanner
* ARP Spoofing

To launch a tool, simply click the ![](https://cdn.discordapp.com/attachments/880310365961998346/1025377337224724541/unknown.png) icon to begin execution.


## Nmap:
Nmap is a network scanning tool that allows a user to discover everything connected to a network and receive a wide variety of information about what is connected. The tool utilises several scanning techniques that include but are not limited toUDP, TCP connect(), TCP SYN (half-open)and FTP. Nmap offers several advanced features including an Operating System (OS) detection and Firewall status check and provides a number of scan types.

![](https://cdn.discordapp.com/attachments/880310365961998346/1025984757827379260/unknown.png)
* Step 1: Enter an IP or Hostname.Eg: 127.0.0.1
* Step 2: Enter a Port number.Eg: 5173
* Step 3: Pick a scan speed-Note; Higher speeds require a fasterhost network.T0 -Paranoid / T1 -Sneaky / T2 -Polite / T3 -Normal / T4 -Aggressive / T5 -InsaneEg: T2S
* tep 4: Select the type of scan to perform.Eg: Operating System
* Step 5: Click Scanto commence the Nmap operation.
* Step 6: View the Output block below to view the results of the Scan. 

![](https://cdn.discordapp.com/attachments/880310365961998346/1025984914962788422/unknown.png)


## SMB Enumeration:
SMB (Server Message Block) represents a network protocol widely used for providing shared access across files, printers, and serial ports within a network. This tool acts to enumerate an SMB server in order for potential vulnerabilities or misconfigurations tobe identified. 

### How to use SMB Enumeration:

![](https://media.discordapp.net/attachments/880310365961998346/1026010235787296869/unknown.png)

* Step 1:Enter an IP or Hostname.Eg: 127.0.0.1
* Step 2:Enter a Port number.Eg: 445
* Step 3: Pick a scan speed -Note; Higher speeds require a faster host network.T0 -Paranoid / T1 -Sneaky / T2 -Polite / T3 -Normal / T4 -Aggressive / T5 -InsaneEg: T3
* Step 4:Select an SMB Enumeration Script to run against the target.Eg: smb-flood.nse
* Step 5: Click Scanto commence the SMB Enumeration operation.
* Step 6: View the Output block below to view the results of the Scan. 

![](https://cdn.discordapp.com/attachments/880310365961998346/1026010294939570206/unknown.png)


## SNMP-Check:
SNMP check is an enumeration tool that allows the user to enumerate the SNMP devices to allow for an output that is in a much more user-friendly standard.SNMP is an Internet Standard protocol that is used for monitoring and managing network devices that are connected over an IP. How to use SNMP-Check:

* Step 1: Enter an IP or Hostname.Eg: 127.0.0.1
* Step 2: Enter a Port number -Note; Default Port number is 161.Eg: 161
* Step 3: Click Scan to commence the SNMP Enumeration operation.
* Step 4: View the Output block below to view the results of the SNMP-Check.


## Shodan API:
The Shodan API is a powerful tool that allows external network scans to be performed with use of a valid API key. This key is obtained through account creation within [Shodan](https://developer.shodan.io/api/requirements).

### How touseShodanAPI:
* Step 1: Enter a Valid API Key -Note; See above for account creation to receive API Key.Eg: PLACEHOLDER
* Step 2: Enter a Host IP.Eg: 127.0.0.1
* Step 3: Click Scan to commence Shodan API operation.
* Step 4: View the Output block below to view the results of the tools execution.


## Dirb:
Dirb is a Web Content Scanner that acts to seek out any existing or hidden Web Objects. This is a dictionary-based attack that takes place upon a web server and will analyse the results within this process. 

### How to use Dirb:
* Step 1: Enter a valid URL.Eg: https://www.deakin.edu.au
* Step 2:Enter a file directory pathway to access a wordlist.Eg: home/wordlist/wordlist.txt
* Step 3:Click Scan to commence Dirb’s operation. 
* Step 4:View the Output block below to view the results of the tools execution.