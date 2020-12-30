# ROS network setup between multiple devices and router using DHCP over ethernet cable

In this walkthrough, we will setup a ROS network between computers connected to a router assigning IPv4 addressing via DHCP over ethernet cable. [In this walkthough](https://github.com/brennanyama/RobotOperatingSystem/wiki/ROS-network-setup-between-two-devices-via-ethernet-cable) we discussed how to setup a network using a direction connection between devices by manually setting the IPv4 address on each computer. One advantage of using a router over a direct connection or ethernet switch is the router is able to automatically assign IPv4 addresses to each device intelligently, so the manual configuration of each computer is not necessary.

# 1. Hardware setup

In this walkthough we have two Ubuntu computers running ROS. The specific ROS distribution does not matter since differing ROS distributions have no problem communicating with each other over a network. We will call the computer we want to use as the ROS Master computer A, and the second computer is called computer B. Connect computer A to a LAN port on the router and connnect computer B to a different LAN port on the router (using an ethernet cable in both cases) as shown below. Make sure that you use a LAN (local area network) port and not the "Internet" port of the router.

<img src="https://github.com/brennanyama/RobotOperatingSystem/blob/main/Documentation/Images/20201230_rosComputerToRouterEthernetConnection.jpg" width="600" class="centerImage">

# 2. Network setup and SSH validation

## 2.1. Software installation

Install `openssh` on both computers:
```
sudo apt-get install openssh-server
```

Install `net_tools` on both computers:
```
sudo apt install net-tools
```

## 2.2. Find your MAC address

Find the MAC address of your computer by running:
```
ifconfig
```

Typically the first device listed will be associated with your hardware MAC address. This is usually called `eth0` or `enp1s0`, but can be called something else. The MAC address will be of the form xx:xx:xx:xx:xx:xx (each 'x' could be a letter or a number). Make note of the MAC address for both computers.

## 2.3. Set both computers to DHCP mode

First, ensure that both computer A and computer B are set to DHCP mode; DHCP allows the router to set the IPv4 address of the computer. Computers are typically in DHCP mode by default, but if you have ever set the IPv4 address of your computer manually, then you will need to revert this setting back. To do this on Ubuntu, navigate to your Ubuntu network settings, click on your wired connection, and open detailed settings of your wired connection. You should be presented with a window similar to this:

<img src="https://github.com/brennanyama/RobotOperatingSystem/blob/main/Documentation/Images/20201223_ubuntuNetworkSettingsDetails.png" width="600" class="centerImage">

Under `IPv4 Method`, check the box for `Automatic (DHCP). Note that this might look slightly different depending on your operating system.

<img src="https://github.com/brennanyama/RobotOperatingSystem/blob/main/Documentation/Images/20201230_ubuntuNetworkSettingsIpv4Dhcp.png" width="600" class="centerImage">

Click "Apply" or "Save" as appropriate. Ensure that the wired network is enabled. Do this for both computer A and computer B.

## 2.2. Log into router to config