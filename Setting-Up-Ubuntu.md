Download the Ubuntu 16.04 image,  [ubuntu-16.04-preinstalled-server-armhf+raspi3.img.xz](http://www.finnie.org/software/raspberrypi/ubuntu-rpi3/ubuntu-16.04-preinstalled-server-armhf+raspi3.img.xz) from https://wiki.ubuntu.com/ARM/RaspberryPi

Copy the image to a SD card. In a MAC, something like: 
```
diskutil list
diskutil unmountDisk /dev/rdiskX
xzcat ubuntu-16.04-preinstalled-server-armhf+raspi3.img.xz | sudo dd bs=4M of=/dev/rdiskX
```
For which ever 'diskX' is reported by `diskutil list`


Log in change the host name in:
* /etc/hosts
* /etc/hostname

Get rid of Cloud Init
```
echo 'datasource_list: [ None ]' | sudo -s tee /etc/cloud/cloud.cfg.d/90_dpkg.cfg
sudo apt-get purge cloud-init
sudo rm -rf /etc/cloud/; sudo rm -rf /var/lib/cloud/
```
Delete the cloud init file for dynamic ip addresses
```
rm 50-cloud-init.cfg 
```

Create a new config file for static ip addresses in `/etc/network/interfaces.d/50-static.cfg`:

```
auto eth0
iface eth0 inet static
address 192.168.2.24
netmask 255.255.248.0
gateway 192.168.0.1
dns-nameservers 192.168.1.177 192.168.1.178
```
Change `192.168.2.24` to be the machines IP address. 

Install ROS according to: http://wiki.ros.org/kinetic/Installation/Ubuntu:

```
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
sudo apt-key adv --keyserver hkp://ha.pool.sks-keyservers.net:80 --recv-key 421C365BD9FF1F717815A3895523BAEEB01FA116
sudo apt-get update
sudo apt-get install -y ros-kinetic-desktop-full

```

Then, configure ROS:
```
sudo rosdep init
rosdep update

echo "source /opt/ros/kinetic/setup.bash" >> ~/.bashrc
source ~/.bashrc
```
Install some required packages:
```
sudo apt-get-install -y byobu git python-pip
sudo apt-get install -y ros-kinetic-rosserial ros-kinetic-rosserial-python ros-kinetic-rosserial-server ros-kinetic-rosserial-client ros-kinetic-rosserial-arduino
sudo apt-get install -y ros-kinetic-joy ros-kinetic-joy-listener ros-kinetic-joystick-drivers
sudo apt-get install -y python-rosinstall ros-kinetic-robot-upstart
```

Get the idx6dof soruces

```
sudo mkdir /opt/idx6dof
sudo chown ubuntu /opt/idx6dof
cd /opt/idx6dof
git clone https://github.com/Busboombot/ros_idx6dof.git
git clone https://github.com/Busboombot/idx6dof.git
```

Other setup:
```
cd /opt/idx6dof/idx6dof/trajectory
sudo python setup.py develop
```
## USB Rules


Udev rule for arduino due. Write to `/lib/udev/rules.d/70-arduino-due.rules`
```
# create symlinks and set permissions on device connection
# /lib/udev/rules.d/70-arduino-due.rules
# update rules with: udevadm control --reload-rules

# Real Arduino Due
SUBSYSTEMS=="usb", ATTRS{idProduct}=="003d", ATTRS{idVendor}=="2341", SYMLINK+="arduino_due", MODE="0666"
SUBSYSTEMS=="usb", ATTRS{idProduct}=="003e", ATTRS{idVendor}=="2341", SYMLINK+="arduino_due_host" MODE="0666"
# "Dog Hunter" Clone
SUBSYSTEMS=="usb", ATTRS{idProduct}=="003d", ATTRS{idVendor}=="2a03", SYMLINK+="arduino_due", MODE="0666"
SUBSYSTEMS=="usb", ATTRS{idProduct}=="003e", ATTRS{idVendor}=="2a03", SYMLINK+="arduino_due_host" MODE="0666"
# Clone, but with the Atmel SAM chip
SUBSYSTEMS=="usb", ATTRS{idProduct}=="6124", ATTRS{idVendor}=="03eb", SYMLINK+="arduino_due_host" MODE="0666"

# Specific Devices
SUBSYSTEMS=="usb", ATTRS{idProduct}=="0043", ATTRS{idVendor}=="2a03", ATTRS{serial}=="5543130393735101E001", SYMLINK+="idexpendant" MODE="0666"
```

After editing the udev rules, run: 
```
sudo udevadm control --reload-rules && sudo udevadm trigger
```

If you need to dump the information for a device to create a new rule: 

```
udevadm info -a -p $(udevadm info -q path -n /dev/ttyACM0)
```
Some important vendor codes:
- 2341  Arduino SA
    - 2341:003e Arduino Due
- 2a03 Arduino Srl
    - 2a03:0043 Arduino Uno
- 03eb Atmel
    - 03eb:6124 Atmel SAM chip
- 2a03  dog hunter AG
    - 2a03:003d  Arduino Due (usb2serial)
    - 2a03:003e  Arduino Due

Some important Serial numbers: 

- 2a03:0043 (Arduino Uno) 5543130393735101E001 : A Pendant Controller

You can find these codes in the [usb ids list for linux. ](http://www.linux-usb.org/usb.ids)

## Services

Disable the X server: https://askubuntu.com/a/800245

Make sure the SSH server starts on boot: 
```
sudo systemctl enable ssh
```

Make the controllers run at startup, using robot_upstart, http://docs.ros.org/jade/api/robot_upstart/html/
```
rosrun robot_upstart install motion_control/motion_control.launch
sudo systemctl daemon-reload && sudo systemctl start motion
```

Then, to start stop and disable:
```
sudo service motion start
sudo service motion stop
sudo systemctl enable motion
```

