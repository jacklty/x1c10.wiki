# Lenovo Thinkpad x1 carbon
- Gen 10
- AlderLake (gen 11)

## Required
~~~
sudo apt-get install -y git
sudo apt-get install -y gnome-tweaks
~~~

### Power Management for ThinkPad
~~~
sudo apt-get install -y tlp tlp-rdw
~~~

- Verify TLP Status
  - Check if TLP is running:
    ~~~
    sudo systemctl status tlp
    ~~~
- View TLP's current configuration and power-saving status:
  ~~~
  sudo tlp-stat -s
  ~~~
  - If it shows "TLP power save = enabled", then TLP is active[5](https://forums.linuxmint.com/viewtopic.php?t=199662).
- Display all power settings:
  ~~~
  sudo tlp-stat
  ~~~
- Monitor Temperature
  - To check your laptop's temperature:
    ~~~
    sudo tlp-stat -t
    ~~~
    - This command will display the temperatures and fan speeds of your system[1](https://www.tecmint.com/tlp-increase-and-optimize-linux-battery-life/).
- Optimize for Cooling
  - To keep your laptop cooler:
    - Force battery mode even when plugged in:
      ~~~
      sudo tlp bat
      ~~~

### Others
~~~
sudo apt-get install -y traceroute 
sudo apt-get install -y build-essential
~~~

### Tweaks
~~~
# Disable animation
gsettings set org.gnome.desktop.interface enable-animations false
~~~

## tmux & powerline font
- `apt-get install -y powerline tmux`
- https://gist.github.com/jacklty/0473209eb386f65d76532555f68e7312

## Intel IPU6 Camera (MIPI)
- https://wiki.ubuntu.com/IntelMIPICamera
- https://wiki.ubuntu.com/Lenovo
- ubuntu 22.04 LTS only
  ~~~ 
  $ sudo apt install linux-modules-ipu6-generic-hwe-22.04 linux-modules-ivsc-generic-hwe-22.04 # (For generic kernel, like 6.2.0-32-generic)
  $ sudo apt install linux-modules-ipu6-oem-22.04d linux-modules-ivsc-oem-22.04d # (For oem kernel, like 6.1.0-1021-oem)
  $ sudo add-apt-repository ppa:oem-solutions-group/intel-ipu6 # (This ppa is still in development, might be not stable, in future you don't need this step)
  $ sudo apt install libcamhal0
  $ sudo add-apt-repository -r ppa:oem-solutions-group/intel-ipu6 # (the ppa will keep updating packages from upstream, might be broken)
  $ sudo reboot

  # Test with this command
  $ gst-launch-1.0 v4l2src ! glimagesink
  ~~~
  - For #2 cmd, there are different version of `linux-modules-ipu6-oem`, check [this page](https://packages.ubuntu.com/search?lang=cs&keywords=linux-modules-ipu6-oem&searchon=names) for the latest one
    - As of 2024-05-11, `22.04.4 LTS` works best with `d` right off the bat.
    - As of 2024-05-05, `24.04 LTS` (Apr-25 release) doesn't work due to the signed firmware not matching.
- Using [Webcam Test](https://webcamtests.com/) to verify if camera works

### As-of 2025-05-16, Lenovo now provides driver working for x1cg10 on Ubuntu 24.04.2 LTS (verified)
[link](https://wiki.ubuntu.com/Lenovo#The_Intel_MIPI_Camera)
```
Ubuntu LTS 24.04
It supports Intel MIPI camera on some Ubuntu certified Tiger Lake, Alder Lake, Raptor Lake, and Meteor Lake platforms via [OEM metapackages](https://wiki.ubuntu.com/DeveloperMembershipBoard/KnowledgeBase#Canonical_OEM_metapackage_packageset).

TGL/ADL/RPL/MTL
$ sudo apt-get install --no-install-recommends --yes \
    linux-generic-hwe-24.04 \
    linux-modules-ipu6-generic-hwe-24.04 \
    linux-modules-usbio-generic-hwe-24.04
Work In Progress

LNL/ARL
$ sudo apt-get install --no-install-recommends --yes \
    linux-oem-24.04b \
    linux-modules-ipu6-oem-24.04b \
    linux-modules-ipu7-oem-24.04b \
    linux-modules-vision-oem-24.04b \
    linux-modules-usbio-oem-24.04b 
```

## ~~AWS VPN Client~~
> **_NOTE:_**  AWS VPN now supports newer libssl now ([link#option2](https://docs.aws.amazon.com/vpn/latest/clientvpn-user/client-vpn-connect-linux-install.html))
- ~~Look for the latest libssl1 library from ubuntu (prefix with `libssl1.1_1.1.1f-1ubuntu` for `amd64`)~~
  ~~~
  wget http://security.ubuntu.com/ubuntu/pool/main/o/openssl/libssl1.1_1.1.1f-1ubuntu2.20_amd64.deb
  sudo apt-get install ./libssl1.1_1.1.1f-1ubuntu2.20_amd64.deb
  ~~~
- ~~Download the AWS VPN Client (deb installation is recommended)~~
  - https://docs.aws.amazon.com/vpn/latest/clientvpn-user/client-vpn-connect-linux.html
- ~~Note: No idea why docker build will lose internet connectivity after using AWS VPN Client~~
  - :thinking: https://www.reddit.com/r/aws/comments/uhskba/dear_aws_please_stop_your_vpn_client_from_fucking/

## Local Unbound Cache

## Multiple Python interpreters

## asdf (Multiple Runtime Version Manager)
- https://asdf-vm.com/
  - git checkout the latest and update `.bashrc` accordingly
- List of recommended plugins
  - `asdf plugin add terraform` # use tfenv instead

## Gnome extensions
- `sudo apt install chrome-gnome-shell gnome-shell-extension-prefs`
- https://extensions.gnome.org/?ref=itsfoss.com#
  * `Sound Input & Output Device Chooser`
  * [`CPU Power Manager`](https://github.com/deinstapel/cpupower)

## docker
- `docker.io` and `podman-docker` both are not the official docker engine
- follow the official instruction to install docker: [link](https://docs.docker.com/engine/install/ubuntu/#install-using-the-repository)
- Finally run `sudo usermod -aG docker $USER` and `sudo systemctl restart docker` to grant yourself access to run docker 

## Vmware Workstation
- GNOME via Wayland (Ubuntu 22+) does not work well with VMware Workstation when it comes to Keyboard Grabbing, because wayland restricts global keyboard grabbing and VMWare Workstation can only partial pick up some keyboard combination. (e.g. Alt-Tab remains on host but still impact the guest OS partially, so it messed up keyboard processing unless I restart RDP/NX, etc) ([link](https://wayland.app/protocols/xwayland-keyboard-grab-unstable-v1))
- No workaround atm, but we can switch GNOME entirely via x11 (working promising well with Ubuntu 20.0x)
  - `sudo nano /etc/gdm3/custom.conf` and uncomment `WaylandEnable=false` then restart

### [VMWARE workstation breaks after Kernel upgrade](https://community.broadcom.com/vmware-cloud-foundation/question/vmware-workstation-breaks-after-kernel-upgrade)
- With Ubuntu 24.04 and 6.17.0+, the build process no longer work when starting vmware workstation. Patching is required
- ~/shared/vmware-host-modules
```
git clone https://github.com/Technogeezer50/vmware-host-modules.git
cd vmware-host-modules

# Check out the latest commit to the workstation-17.6.4 branch

git checkout workstation-17.6.4

# Now you can go ahead and make the modules

make

# If module compilation is successful, install the new modules

sudo make install
sudo systemctl stop vmware
sudo systemctl start vmware

# The modules should now be installed and working,.
# It's up to you at this point if you want to tar up the updated module sources and copy them to
# the /usr/lib/vmware/modules/source directory per the instructions in the INSTALL file so that Workstation can
# recompile them for you the next time the kernel changes. If you don't do this, you will need to run the following each time
# the kernel is updated:

make clean
make
sudo make install
sudo systemctl stop vmware
sudo systemctl start vmware
```

## VirtualBox
> Note: Use VMWare Workstation instead as VirtualBox 7 always crash the windows VM (as-of 2025-02-15). VMWare Workstation is more stable and performant.

- Requirements
  - Install Kernel Headers
    ```
    ls -l /usr/src/linux-headers-$(uname -r)
    # if not found
    sudo apt-get install linux-headers-$(uname -r)
    ```
  - Why? `/sbin/vboxconfig` will fail the installation if kernel headers are not there. 
    ```
    This system is currently not set up to build kernel modules.
    Please install the Linux kernel "header" files matching the current kernel
    for adding new hardware support to the system.
    ```
    - Since 7.0.15, VirtualBox needs to build a kernel driver

- Option 1 (deb package)
  - Get the corresponding version for Ubuntu 22.04 (7.x or 6.x) then install the extension pack
    - https://www.virtualbox.org/wiki/Linux_Downloads
- Option 2 (Install from a virtualbox repo)
  - https://linuxiac.com/how-to-install-virtualbox-on-ubuntu-22-04/
    ```
    # Import VirtualBox’s Repo GPG Key
    wget -O- https://www.virtualbox.org/download/oracle_vbox_2016.asc | sudo gpg --dearmor --yes --output /usr/share/keyrings/oracle-virtualbox-2016.gpg
    # Add VirtualBox Repo to Ubuntu 22.04
    echo "deb [arch=amd64 signed-by=/usr/share/keyrings/oracle-virtualbox-2016.gpg] http://download.virtualbox.org/virtualbox/debian $(lsb_release -cs) contrib" | sudo tee /etc/apt/sources.list.d/virtualbox.list
    # Run System Update
    sudo apt update
    # Install VirtualBox 7 on Ubuntu 22.04
    sudo apt install gcc-12 virtualbox-7.0
    # Get the VBOX version for Extension Pack installation
    VBOX_VERSION=$(vboxmanage -v | cut -dr -f1)
    wget https://download.virtualbox.org/virtualbox/${VBOX_VERSION}/Oracle_VM_VirtualBox_Extension_Pack-${VBOX_VERSION}.vbox-extpack
    sudo vboxmanage extpack install Oracle_VM_VirtualBox_Extension_Pack-${VBOX_VERSION}.vbox-extpack
    ```
- Finally
  ```
  sudo usermod -a -G vboxusers $USER
  groups $USER # you should be enlisted in vboxusers
  ```
- Note: Sound Card Output and Input are so bad and negatively impact the VM so fast (Suggest not to enable them)
### Uninstall
- Run `sudo apt remove virtualbox-7.0`

## wine
- Performance support disabled, consider sysctl dev.i915.perf_stream_paranoid=0
  - update /etc/sysctl.conf, so mesa-intel (graphic driver) would be able to use the kernel interface to boost the performance
  - more detail: https://wiki.archlinux.org/title/intel_graphics#Enable_performance_support

## Python Development Environment
- Should use VirtualEnv (-m venv) but need to install various versions of Python yourself
- `python3.9 -m venv` or `python3.10 -m venv`
```
# For versions no longer available from default repo, try deadsnake
sudo add-apt-repository ppa:deadsnakes/ppa
sudo apt update
sudo apt install python3.7 python3.7-venv
sudo add-apt-repository --remove ppa:deadsnakes/ppa
```

# Terraform
- Install tfenv
  - https://github.com/tfutils/tfenv?tab=readme-ov-file#manual
  ```
  git clone --depth=1 https://github.com/tfutils/tfenv.git ~/.tfenv
  echo 'export PATH="$HOME/.tfenv/bin:$PATH"' >> ~/.bash_profile
  tfenv install 1.5.7
  ```
  - Use `TFENV_TERRAFORM_VERSION` or `.terraform-version` file to use different versions of Terraform

## Troubleshoot
### Screen flicking
- screen tearing/flickering with kernel 5.17 and 5.19 solved with i915.enable_psr=0

### Power Consumption
- `sudo apt install lm-sensors psensor`
- `apt-get install powertop` and get idea what conume the most power (cli) or run `sensors`
- power-profiles-daemon
  - `powerprofileclt get|list`
- Check battery condition
  - `LC_ALL=C upower --enumerate |  awk '/BAT/'| xargs upower -i`
- check system-sleep and suspend
  - `cat /var/log/syslog | grep 'systemd-sleep'`