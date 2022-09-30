# Conceptualising
Before you begin to develop these tools there are 2/3 main steps that should be explored beforehand.

## First Step
The first step is to find your target of your tool. This can be done more traditionally by scanning devices or servers which you may think could potentially be vulnerable. 
Or you can use already found vulnerabilities (such as from the CVEs), both these options are equally valid, though obviously finding your own vulnerabilities can require far more work.

## Second Step
After you know your vulnerability, now you need to figure out how can you exploit this vulnerability and what can you do once you gain access to this system. 
Depending on the Vulnerability and its severity you will only have enough access to do certain things. From here you should think with what’s available would be the most devastating thing you could do.


# Development
After you have conceptualised, a tool based on a known or found exploit, now comes time to develop this tool for incorporation into the GUI. 

All exploit scripts are expected to live in /usr/share/ddt/, and they will be executed by the Tauri application. It is recommended that you use Python for exploit development.

For the exploit scripts, it is important to ensure they are executable entirely with command line arguments, eg. python3 my_exploit.py <ip> <port>. This will simplify the integration of the exploit into the Tauri application.

install_exploits.sh is a helper script that will install all the exploit scripts in the /usr/share/ddt/ directory. If you add new exploits, be sure to run this command again.

```
$ install_exploits.sh
```
