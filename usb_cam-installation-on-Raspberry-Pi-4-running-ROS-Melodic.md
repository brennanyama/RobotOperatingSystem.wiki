# usb_cam installation on Raspberry Pi 4 running ROS Melodic
Last update: 20201217

# 1. Hardware setup
* A Raspberry Pi 4 running ROS Melodic on top of Raspberry Pi OS
* Any USB Video Class (UVC) camera/webcam
  * [This model was used in this walkthrough](https://www.amazon.com/Arducam-Distortion-Microphones-Windows-Android/dp/B0867CL876/)
  * Commercial off the shelf webcams should also work, [here is a non-comprehensive list of UVC-compliant webcams](https://en.wikipedia.org/wiki/List_of_USB_video_class_devices)

# 2. Check that your USB camera
You could [follow these instructions](https://www.raspberrypi.org/documentation/usage/webcams/), but if you are running Raspberry Pi OS, you should already have VLC media player installed. VLC has the convenient ability to play from a capture device in real time. We will go with this route instead.

First, plug in the USB camera. Open VLC media player:
```
vlc
```
Then in the VLC window, navigate to `Media`>`Open Capture Device` (also Ctrl+C rather confusingly). A new `Open Media` window will open. Ensure you are in the `Capture Device` tab. Under `Capture Mode` select `Video Camera`. Under `Device Selection`>`Video Device Name`, select `/dev/video0`. Leave `Audio Device Name` blank, and `Video Standard` as `undefined`. Click `Play`, and the video stream from the USB camera should open in the original VLC window. 

## 2.1. Understanding your USB camera driver finename
When you plug in any device to a Linux computer, it will assign an appropriate driver to the device, and create a new driver "file" in the `/dev` directory. You can view this directory in terminal using:
```
ls /dev
```
Generally, to interact with your USB camera, you need to know the specific filename of the driver associated with that device. You can determine this by unplugging the device, running `ls /dev`, plugging back in the device, running `ls /dev` again. Compare the difference between the two outputs to figure out which filename is assigned to your device. Generally speaking, the first USB camera you plug in will instantiate as `/video0` (unless your computer already has a built in webcam!). Plugging in more devices without unplugging the original will create more numbered driver files `/video1`, `/video2`, etc...

## 2.2. Understanding specific parameters about your USB camera