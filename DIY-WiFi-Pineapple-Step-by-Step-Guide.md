
Step by Step Tutorial:
This project has a three major steps. These are Creating the Wi-Fi Pineapple, Setting up the Software, and Enabling/Using the Modules. 

Creating the Wi-Fi Pineapple:
1.	Gather the Supplies. You will need a Gl/iNET AR150, a USB Wi-Fi card that is able to go into promiscuous mode. I used the TP-LINK TL-WN722N Version 1. You will also need an Ethernet cable, a 5V 2A power supply, and a micro USB cord. 
2.	Download the appropriate firmware from this link: https://github.com/SecurityAddicted/pineapple-ar150 . It is recommended to use the 2.02 version of the firmware.
3.	Plug the Ethernet cable into your computer and the LAN port on the AR150.
4.	Hold down the reset button on the AR150 and then plug it in while keeping the button pressed.
5.	Release the reset button after the red light has blinked 7 times and the second green light turns on. This puts the router into UBOOT which we will use to flash the custom firmware. 
6.	Set the IP of your computer to 192.168.1.2 and then navigate to 192.168.1.1 in a browser of your choice. If the UBOOT page does not appear, use a different browser. If it still does not appear, unplug the AR150 from power and then repeat steps 4-6. This may take a few tries, but it does work. 
7.	Unzip the file from the .zip that you downloaded from Github. Then select the firmware that you want to use. Again, I recommend the 2.02 version of the firmware so that there are less incompatibility issues. 
8.	Once the flashing process begins, let it run until it says it completes or 30 minutes, whichever happens first. The reason for this is that UBOOT tends to not refresh and instead just says the flashing is complete. 

Setting up the software:
1.	Go to 172.16.42.1:1471 in the browser of choice. This will display the wifi pineapple login screen. The default credentials are:
a.	Username: root
b.	Password: pineapplesareyummy
2.	Once setup is complete, go to the Networking tab and click scan next to “WiFi Client Mode”. This will show the various networks in the area. Connect to one that you know the password to. This will allow the pineapple to connect to the internet to download modules. 
3.	Go to the Modules tab and click on the Manage Modules sub-tab. 
4.	Then click on “Get Modules from WiFiPineapple.com”. This will get a list of available Modules.
a.	To install a module, click on install next to the name.
b.	Scroll to the top of the page and click install again.
c.	Do this for:
i.	DNSMasq Spoof
ii.	DNSspoof
iii.	DWall
iv.	Deauth
v.	Evil Portal
vi.	SSLsplit
vii.	Site Survey
viii.	Ettercap
5.	From here, our software is installed and we will be using these either as a main module or they are Dependencies for one of the other Modules we will be using.

Enabling/Using the Modules:
1.	To enable the Modules to work correctly, go to the PineAP tab.
2.	Click “Switch”. This will enable the PineAP Daemon that allows for the modules to fully utilize their functionality.
3.	Check the boxes, “Allow Associations”, “Capture SSIDs to Pool”, “Beacon Response”, and “Broadcast SSID Pool”. This will capture all of the SSIDs that any connected device has as automatically connect. Then it will rebroadcast them and the process can continue as more people attempt to connect to the various networks. 
4.	To start this process, manually add a SSID that you know would be useful to the SSID Pool. For testing purposes, I used as private network that only I had access to. 
5.	Go to the Site Survey module and install it/its dependencies as needed. Then select the “AP & Client” button, select 1 Minute, and click scan. This will scan all networks in the area and aggregate both the MAC address of the access points and the clients connected to said access point. This is useful for gathering information about how many devices are where and identifying what you need to do to proceed if you have a particular target you are after.
6.	  Repeat the following steps for each module that is installed
a.	Click the Modules in the sidebar
b.	Click “Not Installed” for the dependencies 
c.	Click the location of where you want it installed. For the DIY Pineapple, Internal is the only option.

Where we go from here:
1.	Ideally we would use the Ettercap, evil portal, both DNS related modules, and the SSLSplit modules to do man-in-the-middle attacks to gather information.
2.	Evil Portal- Use the premade portals from https://github.com/kbeflo/evilportals. This a way to fake and capture inputs various login pages for online services such as Google Accounts, Twitter, Facebook, etc. This can be combined with either of the DNS spoofing modules to make people’s devices redirect people to the fake login pages and they will be none the wiser.
3.	SSLsplit is a module that is supposed to remove the secure part of HTTPS so that there is less likelihood of error messages occurring.
4.	The issues with these are that they require more resources than the Wi-Fi Pineapple Nano is able to handle as well as some of them are not kept updated so are unable to be used with the current builds of the firmware.
5.	The conclusion is that the Wi-Fi Pineapple is best used in conjunction with other devices and software. It pairs well will a separate install of Kali and even has a module to allow for a meterpreter shell to be installed on it. 
6.	The size of the Pineapple allows for it to possibly be hidden away in a ceiling to allow for remote access to a network if a reliable power source.
