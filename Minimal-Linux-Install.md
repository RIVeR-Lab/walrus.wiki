The following steps were used to make a minimal linux (with desktop) install for the WALRUS Rover computers.

- Install a server distro of Ubuntu (14.04.02 when this was done)
- Run the following to install a desktop enviornment
```
sudo apt-get update
sudo apt-get upgrade
sudo apt-get install xserver-xorg xserver-xorg-core xfonts-base xinit x11-xserver-utils --no-install-recommends
sudo apt-get install xfwm4 xfce4-panel xfce4-settings xfce4-session xfce4-terminal xfdesktop4 xfce4-taskmanager tango-icon-theme --no-install-recommends
sudo apt-get install lightdm lightdm-gtk-greeter --no-install-recommends
sudo apt-get install firefox --no-install-recommends
```
- Reboot


Based on https://xpressubuntu.wordpress.com/2014/02/22/how-to-install-a-minimal-ubuntu-desktop/
