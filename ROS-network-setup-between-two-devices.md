# ROS network setup between two devices

In this walkthrough, we will setup a ROS network between two computers connected via ethernet cables. In subsequent walkthroughs we will incrementally add more complexity to the network. This walkthrough assumes that both computers are running Ubuntu.

## 1. Hardware setup


## 2. Software setup

Install `net_tools` on both computers:
```
sudo apt install net-tools
```
Find the MAC address of your computer by running:
```
ifconfig
```
Typically the first device listed will be associated with your hardware MAC address. This is usually called `eth0`, but can often be named by the hardware device. The MAC address will be of the form xx:xx:xx:xx:xx:xx (each 'x' could be a letter or a number). 

On your "robot" device, navigate to your Ubuntu network settings, and find the `IPv4` tab. This will be slightly different depending on your version of Ubuntu, but generally entails: Settings>Network, click on your wired connection, and open detailed settings of your wired connection. You should be presented with a window similar to this:

<img src="https://github.com/brennanyama/RobotOperatingSystem/blob/main/Documentation/Images/20201223_ubuntuNetworkSettingsIpv4.png" width="500" class="centerImage">

Click on the `IPv4` tab (circled red in above image). Change the IPv4 method from "Automatic (DHCP)" to "Manual". Then add a new address; set the Address to `10.10.10.1`, set the Netmask to `255.255.255.0`, and leave the Gateway blank. 

Repeat this process for your "ground station" device; however, this time set the Address to `10.10.10.2`, set the Netmask to `255.255.255.0`, and leave the Gateway blank.

