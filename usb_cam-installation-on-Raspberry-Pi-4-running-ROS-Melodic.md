# usb_cam installation on Raspberry Pi 4 running ROS Melodic
Last update: 20201217

# 1. Hardware setup
* A Raspberry Pi 4 running ROS Melodic on top of Raspberry Pi OS
* Any USB Video Class (UVC) webcam
  * [This model was used in this walkthrough](https://www.amazon.com/Arducam-Distortion-Microphones-Windows-Android/dp/B0867CL876/)
  * Commercial off the shelf webcams should also work, [here is a non-comprehensive list of UVC-compliant webcams](https://en.wikipedia.org/wiki/List_of_USB_video_class_devices)

# 2. Check your USB camera
You could [follow these instructions](https://www.raspberrypi.org/documentation/usage/webcams/), but if you are running Raspberry Pi OS, you should already have VLC media player installed. VLC has the convenient ability to play from a capture device in real time. We will go with this route instead.

First, plug in the USB camera. Open VLC media player:
```
vlc
```
Then in the VLC window, navigate to `Media`>`Open Capture Device` (also Ctrl+C rather confusingly). A new `Open Media` window will open. Ensure you are in the `Capture Device` tab. Under `Capture Mode` select `Video Camera`. Under `Device Selection`>`Video Device Name`, select `/dev/video0`. Leave `Audio Device Name` blank, and `Video Standard` as `undefined`. Click `Play`, and the video stream from the USB camera should open in the original VLC window. 

## 2.1. Understanding your video device name, driver, and other parameters
You can view the names of all of your USB devices in terminal using:
```
lsusb
```
By unplugging the device, running `lsusb`, plugging back in the device, and running `lsusb` again, you can determine which device name belongs to your USB camera by looking at which line changed. 

When you plug in a USB camera device into a Linux computer, it will assign an appropriate drive to the device, and create a new driver "file" in the `/dev` directory. You can view this directory in terminal using:
```
ls /dev
```
To interact with your device, you need to know the driver filename. In a similar fashion, you can figure this out by running `ls /dev`, plugging back in the device, and running `ls /dev` again. Generally speaking, the first UVC device you plug in will instantiate as `/video0`. Plugging in more devices without unplugging the original will create more numbered driver files `/video1`, `/video2`, `/video3`, etc...