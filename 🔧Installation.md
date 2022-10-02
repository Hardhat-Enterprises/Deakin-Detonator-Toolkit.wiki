![](https://cdn.discordapp.com/attachments/880310365961998346/1026089848941060106/INSTALLATION.png)
# Prerequisites
To be able to install and use the Deakin Detonator Tool several prerequisite libraries will need to be installed.
If you have all the prerequisites for Tauri installed please proceed onto the next section.

1.	Update package list

```
	$ sudo apt update
```


2.	Upgrade all packages.

```
	$ sudo apt upgrade --fix-missing -y
```


3.	Install tauri pre-requisties 

```
	$ sudo apt install libwebkit2gtk-4.0-dev \
		build-essential \
		curl \
		wget \
		libssl-dev \
		libgtk-3-dev \
		libayatana-appindicator3-dev \
		librsvg2-dev
```


4.	Install rust

```
	$ curl --proto '=https' --tlsv1.2 https://sh.rustup.rs -sSf | sh
```


5.	Install Volta, We use Volta to manage the installation of nodes.

```	
	$ curl https://get.volta.sh | bash
``` 

# Installing the Deakin Detonator Tool
Once all requisites have been installed you are now able to install the DDT

6.	Close current terminal, Open a new one

7.	Install node

```	
	$ curl https://get.volta.sh | bash
``` 


8.	Install yarn

```	
	$ curl https://get.volta.sh | bash
``` 


9.	Clone the repo

```
	$ git clone https://github.com/Hardhat-Enterprises/Deakin-Detonator-Toolkit
```


10.	Change your directory into that of the toolkit

```
	$ cd Deakin-Detonator-Toolkit
```


11.	Install the projects dependencies 

```
	$ yarn installs
```


12.	Install DDT’s exploits to the correct directory 

```
	$ ./install_exploits.sh
```


13.	Run the application in developer mode, Further changes to code will not cause the toolkit to reload

``` 
	$ yarn run tauri dev
```
