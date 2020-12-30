# ROS network setup between multiple devices and router using DHCP over ethernet cable

In this walkthrough, we will setup a ROS network between computers connected to a router assigning IPv4 addressing via DHCP over ethernet cable. [In this walkthough](https://github.com/brennanyama/RobotOperatingSystem/wiki/ROS-network-setup-between-two-devices-via-ethernet-cable) we discussed how to setup a network using a direction connection between devices by manually setting the IPv4 address on each computer. One advantage of using a router over a direct connection or ethernet switch is the router is able to automatically assign IPv4 addresses to each device intelligently, so the manual configuration of each computer is not necessary.

# 1. Hardware setup

In this walkthough we have two Ubuntu computers running ROS. The specific ROS distribution does not matter since differing ROS distributions have no problem communicating with each other over a network. We will call the computer we want to use as the ROS Master computer A, and the second computer is called computer B. Connect computer A to a LAN port on the router and connnect computer B to a different LAN port on the router (using an ethernet cable in both cases) as shown below. Make sure that you use a LAN (local area network) port and not the "Internet" port of the router.

<img src="https://github.com/brennanyama/RobotOperatingSystem/blob/main/Documentation/Images/20201230_rosComputerToRouterEthernetConnection.jpg" width="600" class="centerImage">