Simplified guide for setting up lab automation using pyvisa with pyvisa-py in an isolated private network  
This represents an overview of the necessary undertakings, to establish a successful connection between your Computer and Instrument.

Prerequisites:  
- Computer with a second NIC (Network adapter), Ethernet Port  
- Instrument with supported Interface (Ethernet/LXI in my case)  
- A simple Network Switch
- Ethernet Cables  
- Python IDE (Spyder in my case)  
  
  
This guide will showcase the basic steps required, to connect your computer to your lab instruments within your own private network.  

Using a separate NIC gives you the benefit of keeping your lab gear insulated from the internet and makes it easier for you to set up static IP addresses within a separate private network.
This in term means, that the only devices on the private network, should be the lab instruments and your computer.
Therefor keeping your home appliances and such outside of the private network, and in term making device discovery and debugging in case of connectivity malfunctions simpler to perform.  
  

Steps on your PC:  
- Add pyvisa and pyvisa-py to your python package library (for Ubuntu 26.04 I had to set up a separate virtual environment with venv and link the IDE Interpreter to it)
- Choose your private IPv4 address (Addresses between 10.0.0.0 and 10.255.255.255 are reserved for private networks, meaning that it sould not interfere with anything else, as long as there are no other devices on the same band with the same address)
- As an example I will choose 10.0.0.x (x reserved for the individual devices)
- For the Netmask I will choose 255.255.255.0, meaning that I will limit myself to a maximum of 254 devices on the network (the 255th address is reserved for broadcast)
- Choose your enumeration technique, for me, the computer's NIC will be 10.0.0.1 and I will ascend from there with each additional instrument
- Set your computer's IPv4 Address to manual and according to your chosen Address and Netmask
- Deactivate IPv6 on the NIC dedicated to the private network (that way, it automatically falls back to IPv4)
- Restrict your private network from using any NIC, other than the one you are planning to use for the private network
- Apply changes (for Ubuntu KDE Plasma, I found that the NIC only applies the changes after being disconnected and reconnected to the network within the Network Settings)
  
  
Steps on your Instrument:  
- Go into the settings of your device and search for "Interface" (or anything similar) and find "LAN Setup" (You can look it up in your manual, if you can not find it)
- You will want to change the IP Address, Netmask (or Subnet Mask) and possibly the Gateway
- Set your IP Address to your chosen address, in my case 10.0.0.2
- Set your Netmask to your chosen mask, in my case 255.255.255.0
- The Gateway is the access point to the broader network. I have mine set to 10.10.10.10 (nonexistent device on my network), because I could not choose to disable it.
- Apply changes
  
Connect your Instruments and Computer to your Network Switch.  
  
This setup should be sufficient for you to be able to discover your device using pyvisa and therefor proving a successful connection:  
![Test - Request Identification of Device on 10.0.0.2](image.png)
