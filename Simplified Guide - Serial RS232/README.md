
Simplified guide for setting up lab automation using pyvisa with pyvisa-py for Instruments with Serial Communication Ports (RS232).  
This represents an overview of the necessary undertakings, to establish a successful connection between your Computer and Instruments.  

Prerequisites:  
- Computer with a Serial Communication Port (RS232 in this case) or a Communication Card (PCIe in my case)
- Instrument with Serial Interface compatible with your Communication Port (RS232 DB9 in my case)
- A Zero-Modem-Communication Cable (or a Pass-Through Cable with a Zero-Modem-Adapter)  

Ensure that your Zero-Modem-Cable/Adapter is compatible with your Make and Model of the Instrument.
Especially for more advanced Instruments, which may use some pins of the Serial Interface for different purposes.
Some manufacturers may choose to use pins to supply power to custom Periphery.
Make sure to not damage the Serial Interface on your computer, by choosing an inadequate harness.  
  

Steps:  
- Find your Serial Interface (for Linux, in my case Ubuntu)  
```console
$ sudo dmesg | grep tty

[    0.096125] printk: legacy console [tty0] enabled
[    2.785611] 00:00: ttyS0 at I/O 0x3f8 (irq = 4, base_baud = 115200) is a 16550A
[    7.996799] 0000:05:00.0: ttyS4 at I/O 0xe020 (irq = 36, base_baud = 921600) is a Sunix
```   
- For me, ttyS4 is the correct Serial Port
- Connect your Instrument to the Computer Interface
- Configure your pyVISA program
- Test your connection

Ensure that you set your Baud-Rate and Communication Terminations correctly.  
To find those, consult your user manual for the best results, or with an AI-Query for the fastest.  
For best compatibility use the Default Baud-Rate after Instrument Boot-Up, especially for devices with volatile memory.  
In case the Default has been changed, dive into the menu of your Instrument and find the correct values.  

![Test - Request Identification of Device ttyS4](image.png)
