# ROS network setup between two devices via ethernet cable

In this walkthrough, we will setup a ROS network between two computers connected via ethernet cables. In subsequent walkthroughs we will incrementally add more complexity to the network. This walkthrough assumes that both computers are running Ubuntu.

## 1. Hardware setup


## 2. Network setup and SSH validation
Install `openssh` on both computers:
```
sudo apt-get install openssh-server
```
Install `net_tools` on both computers:
```
sudo apt install net-tools
```
Find the MAC address of your computer by running:
```
ifconfig
```
Typically the first device listed will be associated with your hardware MAC address. This is usually called `eth0` or `enp1s0`, but can be called something else. The MAC address will be of the form xx:xx:xx:xx:xx:xx (each 'x' could be a letter or a number). 

On computer A, navigate to your Ubuntu network settings, and find the `IPv4` tab. This will be slightly different depending on your version of Ubuntu, but generally entails: Settings>Network, click on your wired connection, and open detailed settings of your wired connection. You should be presented with a window similar to this:

<img src="https://github.com/brennanyama/RobotOperatingSystem/blob/main/Documentation/Images/20201223_ubuntuNetworkSettingsDetails.png" width="500" class="centerImage">

Click on the `IPv4` tab (circled red in above image). Change the IPv4 method from "Automatic (DHCP)" to "Manual". Then add a new address; set the Address to `10.10.10.1`, set the Netmask to `255.255.255.0`, and leave the Gateway blank. You may see the Netmask automatically change from `255.255.255.0` to `24`; this is fine. Click "Apply" or "Save" as appropriate. Ensure that the wired network is enabled. 

<img src="https://github.com/brennanyama/RobotOperatingSystem/blob/main/Documentation/Images/20201223_ubuntuNetworkSettingsIpv4Address.png" width="500" class="centerImage">

Repeat this process on computer B; however, this time set the Address to `10.10.10.2` (keep the Netmask and Gateway settings the same as the previous step: `255.255.255.0` and blank, respectively).

Computer A is now set to address `10.10.10.1` and computer B is now set to address `10.10.10.2`. On computer A (`10.10.10.1`), first test that the system can ping itself. Do this using:
```
ping 10.10.10.1
```
This should print successive successful ping messages. This tells us that computer A can correctly communicate with itself. Now test that that computer A (`10.10.10.1`) can ping computer B (`10.10.10.2`) using:
```
ping 10.10.10.2
```
This should also print successive successful ping messages. This tells us that computer A can correctly communicate with computer B. Repeat this process on computer B to validate bi-directional communication. 

Finally test that you can open an SSH connection between the two computers. On computer A, enter:
```
ssh 10.10.10.2
```
The first time you open an SSH connection between two machines, SSH may ask you if you are sure you want to open the connection; type `yes` to continue. If the connection succeeds, terminal will prompt you to enter the password for computer B. Doing so should open a SSH connection between the two machines. 

You should also repeat this process on computer B (this time using `ssh 10.10.10.1`).

# 3. ROS network setup