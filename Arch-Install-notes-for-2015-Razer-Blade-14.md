These are my brain dumping(s) for a decent install of Arch Linux w/ GNOME fallback.



`loadkeys us.map.gz`
`timedatectl set-ntp true`
`sgdisk -Z /dev/sda -o /dev/sda -a 2048`
`sgdisk -n 1:0:+100M -t 1:ef00 -c 1:"EFI"  /dev/sda`
`sgdisk -n 2:0:+10G  -t 2:8300 -c 2:"ROOT" /dev/sda`
`sgdisk -n 3:0:0     -t 3:8300 -c 3:"HOME" /dev/sda`
`mkfs.vfat -F32 /dev/sda1`
`mkfs.ext4 -F /dev/sda2`
`mkfs.ext4 -F /dev/sda3`
`mount /dev/sda2 /mnt`
`mkdir /mnt/{boot,home}`
`mount /dev/sda1 /mnt/boot`
`mount /dev/sda3 /mnt/home`
`pacman -Sy reflector  --noconfirm`
`reflector --verbose --country 'United States' -l 10 -p http --sort rate --save /etc/pacman.d/mirrorlist`
`pacstrap /mnt base base-devel`
`genfstab -U -p /mnt >> /mnt/etc/fstab`
`sed -i.bak$(date +'%Y%m%d.%H%M%S') -e '1itmpfs       /tmp    tmpfs   nodev,nosuid    0   0\' /mnt/etc/fstab`
`arch-chroot /mnt /bin/bash`

`pacman -S intel-ucode efibootmgr openssh iw wpa_supplicant wireless_tools dialog dhclient --noconfirm`

`mkinitcpio -p linux`
`echo "PermitRootLogin yes" >> /etc/ssh/sshd_config`
`systemctl enable sshd`
`rmmod pcspkr && echo "blacklist pcspkr" > /etc/modprobe.d/nobeep.conf`
`rmmod nouveau && echo "blacklist nouveau" > /etc/modprobe.d/nouveau_blacklist.conf`
`efibootmgr -d /dev/sda -p 1 -c -L "Arch Linux" -l /vmlinuz-linux -u "root=/dev/sda2 rw initrd=/intel-ucode.img initrd=/initramfs-linux.img"`
`passwd root`
`exit`
`umount -R /mnt`
`reboot`


`# ------------------------------------------------------------------------------------ #`
`#   REBOOT - REBOOT - REBOOT - REBOOT - REBOOT - REBOOT - REBOOT - REBOOT - REBOOT     #`
`# ------------------------------------------------------------------------------------ #`



`# ------------------------------------------------------------------------------------ #`
`# locale crap && hostname                                                              #`
`# ------------------------------------------------------------------------------------ #`
`export LANG="en_US.UTF-8"`
`echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen`
`locale-gen`

`cat << EOF > /etc/locale.conf`
`LANG="en_US.UTF-8"`
`LC_COLLATE="C"`
`EOF`

`cat << EOF > /etc/vconsole.conf`
`KEYMAP="us"`
`FONT="eurlatgr"`
`EOF`

`ln -s /usr/share/zoneinfo/America/Chicago /etc/localtime`
`hwclock --systohc --utc`
`echo "arch" > /etc/hostname`
`hostname "arch"`

`# A Python 3 module and script to retrieve and filter the latest Pacman mirror list.`
`pacman -Sy reflector  --noconfirm`
`reflector --verbose --country 'United States' -l 10 -p http --sort rate --save /etc/pacman.d/mirrorlist`

`# ------------------------------------------------------------------------------------ #`
`#  misc system crap to install                                                         #`
`# ------------------------------------------------------------------------------------ #`
`acpid                  # A daemon for delivering ACPI power management events with netlink support`
`linux-headers          # Header files and scripts for building modules for Linux kernel`

`xorg-server            # Xorg X server`
`xorg-server-devel      # Development files for the X.Org X server`
`xorg-server-utils      # Transition package depending on xorg server utilities`
`xorg-xinit             # X.Org initialisation program`

`bumblebee              # NVIDIA Optimus support for Linux through VirtualGL`
`primus                 # Faster OpenGL offloading for Bumblebee`
`bbswitch               # Kernel module allowing to switch dedicated graphics card on Optimus laptops`

`xf86-video-intel       # X.org Intel i810/i830/i915/945G/G965+ video drivers`
`mesa                   # an open-source implementation of the OpenGL specification`
`mesa-libgl             # Mesa 3-D graphics library`

`nvidia                 # NVIDIA drivers for linux`
`nvidia-libgl           # NVIDIA drivers libraries symlinks`
`nvidia-utils           # NVIDIA drivers utilities`

`xf86-input-evdev       # X.org evdev input driver`
`xf86-input-mouse       # X.org mouse input driver`
`xf86-input-synaptics   # Synaptics driver for notebook touchpads`
`xf86-video-fbdev       # X.org framebuffer video driver`

`alsa-utils             # An alternative implementation of Linux sound support`
`alsa-plugins           # Extra alsa plugins`

`pulseaudio             # A featureful, general-purpose sound server`
`pulseaudio-alsa        # ALSA Configuration for PulseAudio`

`bluez                  # Daemons for the bluetooth protocol stack`
`bluez-libs             # Deprecated libraries for the bluetooth protocol stack`

`libx264                # Library for encoding H264/AVC video streams`
`gnome-flashback        # GNOME Flashback session`
`gnome-control-center   # The Control Center for GNOME`
`gnome-terminal         # The GNOME Terminal Emulator`
`gnome-tweak-tool       # A tool to customize advanced GNOME 3 options`
`network-manager-applet # Applet for managing network connections`
`notification-daemon    # Notification daemon for the desktop notifications framework`
`chromium               # The open-source project behind Google Chrome`
`gnome-keyring          # GNOME Password Management daemon`
`networkmanager         # Qt wrapper for NetworkManager API`
`wireless_tools         # Tools allowing to manipulate the Wireless Extensions`

`pacman -S xorg-server xorg-server-devel xorg-server-utils xorg-xinit bumblebee primus bbswitch xf86-video-intel mesa mesa-libgl nvidia nvidia-libgl nvidia-utils xf86-input-evdev xf86-input-mouse xf86-input-synaptics xf86-video-fbdev alsa-utils alsa-plugins pulseaudio pulseaudio-alsa bluez bluez-libs libx264 gnome-flashback gnome-control-center gnome-terminal gnome-tweak-tool network-manager-applet notification-daemon chromium gnome-keyring networkmanager wireless_tools`

`# ------------------------------------------------------------------------------------ #`
`# misc config crap                                                                     #`
`# ------------------------------------------------------------------------------------ #`
`# perl -0777 -i.bak$(date +'%Y%m%d.%H%M%S') -pe "s/^#(\[multilib\])\n#(.+)/\1\n\2/m" /etc/pacman.conf`

`systemctl enable acpid`
`systemctl enable NetworkManager`
`systemctl enable wpa_supplicant`

`useradd -m -g users -G wheel,storage,power,network,bumblebee,video user`
`echo "user ALL=(ALL) ALL" >> /etc/sudoers`
`passwd user`

`# ------------------------------------------------------------------------------------ #`
`# bumblebee crap                                                                       #`
`# ------------------------------------------------------------------------------------ #`
`perl -i.bak$(date +"%Y.%d.%m-%T") -0777 -pe 's/^#.*\n//gm; s/\n\n/\n/gm; s/^KeepUnusedXServer=.*$/KeepUnusedXServer=true/gm; s/^Driver=.*$/Driver=nvidia/gm; s/^KernelDriver=.*$/KernelDriver=nvidia/gm; s/^PMMethod=.*$/PMMethod=none/gm;' /etc/bumblebee/bumblebee.conf`
`systemctl enable bumblebeed`

`# ------------------------------------------------------------------------------------ #`
`# GNOME                                                                                #`
`# ------------------------------------------------------------------------------------ #`
`# remove the extra line breaks && default twm settings..`
`perl -i.bak$(date +'%Y%m%d.%H%M%S') -0777 -pe "s/\n\n/\n/gm;s/^\s//gm;s/\ntwm.+\nxclock.+\n+xterm.+\nxterm.+\nexec.+//gm" /etc/X11/xinit/xinitrc`

`# append gnome-flashback settings`
`echo "export XDG_CURRENT_DESKTOP=GNOME-Flashback:GNOME" >> /etc/X11/xinit/xinitrc`
`echo "exec gnome-session --session=gnome-flashback-metacity" >> /etc/X11/xinit/xinitrc`
`cp /etc/X11/xinit/xinitrc ~/.xinitrc`

`# ------------------------------------------------------------------------------------ #`
`# install current nvidia                                                               #`
`# ------------------------------------------------------------------------------------ #`
`cat << EOF > /etc/X11/xorg.conf.d/20-nvidia.conf`
`Section "Device"`
    `Identifier "nvidia"`
    `Driver "nvidia"`
    `Option "NoLogo" "True"`
    `BusID "PCI:1:0:0"`
`EndSection`
`EOF`

`# ------------------------------------------------------------------------------------ #`
`# install current intel                                                                #`
`# ------------------------------------------------------------------------------------ #`
`cat << EOF > /etc/X11/xorg.conf.d/20-intel.conf`
`Section "Device"`
    `Identifier "Intel Graphics"`
    `Driver "intel"`
    `Option "AccelMEthod" "sna"`
    `Option "TearFree" "true"`
    `BusID "PCI:0:2:0"`
`EndSection`
`EOF`

`# ------------------------------------------------------------------------------------ #`
`# xorg.conf                                                                            #`
`# ------------------------------------------------------------------------------------ #`
`cat << EOF > /etc/X11/xorg.conf`
`Section "ServerLayout"`
        `Identifier     "X.org Configured"`
        `Screen      0  "Screen0" 0 0`
        `InputDevice    "Mouse0" "CorePointer"`
        `InputDevice    "Keyboard0" "CoreKeyboard"`
`EndSection`

`Section "Files"`
        `ModulePath   "/usr/lib/xorg/modules"`
        `FontPath     "/usr/share/fonts/misc/"`
        `FontPath     "/usr/share/fonts/TTF/"`
        `FontPath     "/usr/share/fonts/OTF/"`
        `FontPath     "/usr/share/fonts/Type1/"`
        `FontPath     "/usr/share/fonts/100dpi/"`
        `FontPath     "/usr/share/fonts/75dpi/"`
`EndSection`

`Section "Module"`
        `Load  "x11glvnd"`
        `Load  "glx"`
`EndSection`

`Section "InputDevice"`
        `Identifier  "Keyboard0"`
        `Driver      "kbd"`
`EndSection`

`Section "InputDevice"`
        `Identifier  "Mouse0"`
        `Driver      "mouse"`
        `Option      "Protocol" "auto"`
        `Option      "Device" "/dev/input/mice"`
        `Option      "ZAxisMapping" "4 5 6 7"`
`EndSection`

`Section "Monitor"`
        `Identifier   "Monitor0"`
        `VendorName   "Monitor Vendor"`
        `ModelName    "Monitor Model"`
`EndSection`

`Section "Screen"`
        `Identifier "Screen0"`
        `Device     "Card0"`
        `Monitor    "Monitor0"`
    `SubSection             "Display"`
        `Depth               24`
        `Modes              "3200x1800" "2048x1536" "1920x1440" "1856x1392" "1792x1344" "1600x1200" "1400x1050" "1280x1024" "1280x960" "1024x768" "800x600" "800x600" "640x480"`
    `EndSubSection`
`EndSection`
`EOF`

`# ------------------------------------------------------------------------------------ #`
`# synaptics crap                                                                       #`
`# ------------------------------------------------------------------------------------ #`
`cat << EOF > /etc/X11/xorg.conf.d/10-keyboard.conf`
`Section "InputClass"`
    `Identifier "system-keyboard"`
    `MatchIsKeyboard "on"`
    `Option "XkbOptions" "ctrl:nocaps"`
`EndSection`
`EOF`

`cat << EOF > /etc/X11/xorg.conf.d/50-synaptics.conf`
`Section "InputClass"`
    `Identifier "touchpad"`
    `Driver "synaptics"`
    `MatchIsTouchpad "on"`
    `MatchDevicePath "/dev/input/by-id/usb-Razer_Razer_Blade-event-mouse"`
        `Option "TapButton1" "1"`
        `Option "TapButton2" "2"`
        `Option "TapButton3" "3"`
        `Option "VertTwoFingerScroll" "on"`
        `Option "HorizTwoFingerScroll" "on"`
        `Option "PalmDetect" "1"`
        `Option "PalmMinWidth" "5"`
        `Option "PalmMinZ" "100"`
`EndSection`
`EOF`

`# ------------------------------------------------------------------------------------ #`
`# Touchscreen                                                                          #`
`# ------------------------------------------------------------------------------------ #`
`# aura -A xinput_calibrator`
`# xinput_calibrator`

`cat << EOF > /etc/X11/xorg.conf.d/99-touchscreen.conf`
`Section "InputClass"`
    `Identifier "touchscreen"`
    `MatchProduct "ELAN Touchscreen"`
    `Option "EmulateWheel" "1"`
    `Option "Calibration" "17 3965 -24 2256"`
`EndSection`
`EOF`



`# bypass sandbox`
`# chromium --no-sandbox --user-data-dir`

`# AUR Install & sound / audio`
`su user && mkdir ~/downloads && cd ~/downloads`
`curl -0 https://aur.archlinux.org/cgit/aur.git/snapshot/aura-bin.tar.gz | tar -zx`
`curl -0 https://aur.archlinux.org/cgit/aur.git/snapshot/pasystray.tar.gz | tar -zx`
`curl -0 https://aur.archlinux.org/cgit/aur.git/snapshot/pulseaudio-ctl.tar.gz | tar -zx`

`cd ~/downloads/aura-bin`
`makepkg -s`
`sudo pacman -U aura-bin-*.tar.xz`

`cd ~/downloads/pasystray`
`makepkg -s`
`sudo pacman -U pasystray.tar.gz`

`cd ~/downloads/pulseaudio-ctl`
`makepkg -s`
`sudo pacman -U pulseaudio-ctl.tar.gz`

`# exiting su'ed user account`
`exit `