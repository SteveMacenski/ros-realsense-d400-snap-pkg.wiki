Welcome to the ros-realsense-d400-snap-pkg wiki!

update firmware:
```
intel-realsense-dfu -b 002 -d 059 -f -i realsense5913.bin
```

Current versions develop around  F/W version 5.9.13.0 on the cameras with librealsense 2.10.3 and realsense ros 2.0.3-stable of my branch

Firmware can be found here: https://downloadcenter.intel.com/download/27954/Latest-Firmware-for-Intel-RealSense-D400-Product-Family?v=t

To get the tool:

```
echo 'deb http://realsense-hw-public.s3.amazonaws.com/Debian/apt-repo xenial main' | sudo tee /etc/apt/sources.list.d/realsense-public.list

sudo apt-key adv --keyserver keys.gnupg.net --recv-key 6F3EFCDE

sudo apt update

sudo apt install intel-realsense-dfu*
```



