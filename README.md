# Arch Linux Manual Installation With GRUB Bootloader Cheat Sheet

# 1. Downloading the installation image and creating a bootable USB device
* Download Arch Linux ISO image here via torrent or direct link:
* https://archlinux.org/download/
* Use Rufus https://rufus.ie/en/ and select GPT and ISO mode for the image
* Balena Etcher is another great tool
* https://etcher.balena.io/
* for creating bootable USB's
  
**(Optional) On Linux you can use gnome-disk-utility or Ventoy**

# 2. Before installing Arch Linux on bare metal it is recommended to remove previous filesystems and data, after backing up what the user needs

**wipefs can be used to erase existing signatures on a device:**

**For regular SSD's/HDD's**

* ``sudo wipefs -a /dev/sda``

**For NVME SSD's**

* ``sudo wipefs -a /dev/nvme0n1``

**(Opional) Deleting everything with shred command properly while overwriting so no forensics recovery is possible, also helps fix bad blocks in some cases:**

**For regular SSD's/HDD's**

* ``sudo shred -f -v /dev/sda``

**For NVME SSD's**

* ``sudo shred -f -v /nvme0n1``

**Faster way to delete everything on SSD's/HDD's/NVME SSD's**

* ``sudo blkdiscard /dev/sda``

* ``sudo blkdiscard /dev/nvme0n1``

**Checking SSD/NVME SSD/HDD Health after install,needs smartmontools installed for minimum installs:**
* ``sudo pacman -S smartmontools``
**Detailed stats** 
* ``sudo smartctl -a /dev/sda``
* ``sudo smartctl -a /dev/nvme0n1``
* ``sudo smartctl -H /dev/nvme0n1``
* ``sudo smartctl -H /dev/sda`

**Automaded installation, just run archinstall script and follow instructions:**

* ``sudo archinstall``

# 3. Use cfdisk TUI to format and create paritions on SSD/HDD before installing Arch Linux:

**For regular SSD's/HDD's**

* ``sudo cfdisk /dev/sda``

**For NVME SSD's**

* ``sudo cfdisk /dev/nvme0n1``

**When prompted by cfdisk, delete everything you see then Write>>Yes**

# 4. Creating partitions using cfdisk:

**From free space on the SSD/HDD create the following partitions using cfdisk' TUI (Terminal User Interface):**

**Required UEFI partition:**

**For regular SSD's/HDD's**

* /dev/sda1 512M  Fat32(EFI)

**For NVME SSD's**

* /dev/nvme01p1 512M  Fat32(EFI)

**The size of the EFI partition must be 512MB and type of the partition needs to be EFI.**

**(Optional) SWAP partition size can be around 8-10GB, but it is not required if you have 16GB/32GB or more RAM**

**For regular SSD's/HDD's:**

* /dev/sda2 8-10GB swap

**For NVME SSD's:**

* /dev/nvme0n1p2 8-10GB swap

**Required main partition for your main user /mnt, remaining size can be as large as you want it to be:**

**For regular SSD's/HDD's**

* /dev/sda3 1000GB ext4

**For NVME SSD's**

* /dev/nvme0n1p3 1000GB ext4

**Save changes in cfdisk, by using Write option in the cfdisk TUI and exit cfdisk.**

# 5.Format partitions,create UEFI partition, mount point partition (main user partition) and swap partition

**UEFI partition**

**For regular SSD's/HDD's**

* ``mkfs.fat -F32 /dev/sda``

**For NVME SSD's**

* ``mkfs.fat -F32 /dev/nvme0n1p1``

**SWAP partition 10-35 GB, depending on the amount of RAM**

**For regular SSD's/HDD's**

* ``mkswap /dev/sda2``

* ``swapon /dev/sda2``

**For NVME SSD's**

* ``mkswap /dev/nvme0n1p2``

* ``swapon /dev/nvme0n1p2``

**Primary partition**

**For regular SSD's/HDD's**

* ``mkfs.ext4 /dev/sda3``

**For NVME SSD's**

* ``mkfs.ext4 /dev/nvme0n1p3``

# 6. Mounting the primary partition

**For regular SSD's/HDD's**

* ``mount /dev/sda3 /mnt``

**For NVME SSD's:**

* ``mount /dev/nvme0n1p3 /mnt``

**Check if everything worked by using lsblk command.**

* ``lsblk``

# 7.Base Arch Linux installation

**Check if internet works by using the ip link command.**

**Standard Arch Linux installation with standard Ethernet and Wi-Fi support,nano as text editor:**

* ``pacstrap /mnt base base-devel linux linux-headers linux-api-headers linux-firmware nano networkmanager``

**Generate fstab file:**

* ``genfstab -U /mnt >> /mnt/etc/fstab``

**(Optional choice) LTS(Long Term Support) Arch Linux installation with standard Ethernet and Wi-Fi support,nano as text editor:**

* ``pacstrap /mnt base base-devel linux-lts linux-lts-headers linux-firmware nano networkmanager``

**Generate fstab file:**

* ``genfstab -U /mnt >> /mnt/etc/fstab``

# 8. Basic Arch Linux configuration, create a user and add user to the sudoers group with chroot

**Log into your installation as chroot:**

* ``arch-chroot /mnt /bin/bash``
  
**(Optional) Launch arch-chroot in systemd mode**

* ``arch-chroot -S``

**Set locales:**

* ``nano /etc/locale.gen``

**(Example) For US locale find this line en_US.UTF-8 in locale.gen file and uncomment the line.**

**Generate locale, run this again after exiting chroot as your sudo user:**

* ``locale-gen``

**Creating and a user and adding that user to the sudoers group:**

* ``useradd -g users -G power,storage,wheel -m username``

* ``pacman -S sudo``

* ``usermod -aG wheel username``

**You can check if the user has been added to the sudoers group by running these commands after the installation, you can try running them during installation without sudo under your root account**

* ``sudo whoami``

**Answer should be root**

* ``sudo -l -U username``

**To remove any user from the sudoers group**
  
* ``sudo deluser username wheel``

**Creating passwords for root and main user:**

**Password for root:**

* ``passwd``

**Type in the root password.**

**Password for main user:**

* ``passwd username``

**Type in the user password.**

# 9.Checking and editing the sudoers file:

* ``visudo``

**Or:**

* ``nano /etc/sudoers``

**Lines to uncomment to add sudo use properly:**

* ``%wheel=ALL=(ALL:ALL) ALL``

**(Bad Option)Add yourself to sudoers file under sudo, so it looks like this**

* ``sudo=ALL=(ALL:ALL) ALL``
* ``user=ALL=(ALL:ALL) ALL``

**(Optional)More secure way by uncommenting the following lines,without touching anything else in the sudoers file:**

* ``Defaults targetpw``

* ``ALL ALL=(ALL:ALL)``

**Save changes to the sudoers file:**

**For vi text editor:**

  *:w! + Enter to exit and write changes*
  *:q + Enter to exit*

**For nano text editor:**

*Ctrl+O to save,Ctrl+ X to exit after making changes with nano text editor.*

**(Optional) Edit sudoers file with nano any time:**

* ``sudo nano /etc/sudoers``

# 10. GRUB Bootloader Installation and configuration for UEFI boot

**Install the following packages along with GRUB Bootloader for UEFI support:**

* ``pacman -S grub efibootmgr dosfstools os-prober mtools fuse3``

**Create an EFI boot directory on the EFI partition:**

* ``mkdir /boot/efi``

**Mount the FAT32 EFI partition:**

**For regular SSD's/HDD's**

* ``mount /dev/sda1 /boot/efi``

**For NVME SSD's**

* ``mount /dev/nvme0n1p1 /boot/efi``

**GRUB Bootloader Installation:**

* ``grub-install --target=x86_64-efi --bootloader-id=grub --efi-directory=/boot/efi``

**Generating GRUB Bootloader configuration file:**

* ``grub-mkconfig -o /boot/grub/grub.cfg``

**(Optional)Additional measures for boot partition to not become unbootable**

* ``mkdir /boot/efi/EFI/BOOT``

* ``cp /boot/efi/EFI/GRUB/grubx64.efi /boot/efi/EFI/BOOT/BOOTX64.EFI``

# 11. Exit chroot,unmount Arch Linux ISO and reboot:

* ``exit``

* ``umount -R /mnt``

* ``reboot``

# 12. Desktop Environment installation,enabling the network and sound, Xorg installation,Date/Time configuration

**Ethernet**

* ``sudo systemctl enable --now NetworkManager.service``

**Ethernet + WiFi**

* ``sudo systemctl enable --now NetworkManager.service``

* ``sudo systemctl enable --now wpa_supplicant.service``

* ``sudo nmtui``

**Select the desired wireless connection,wired connections should be activated by default,connect to Wi-Fi using your password.**

**Check if internet works:**

* ``ping archlinux.org``

# 13. Set date,region and time.

* ``sudo timedatectl set-ntp true``

* ``sudo timedatectl list-timezones``

* ``sudo timedatectl set-timezone Zone/SubZone``

* ``sudo hwclock --systohc``

* ``sudo ln -sf /usr/share/zoneinfo/Region/City /etc/localtime``

**Hostname configuration**

* ``sudo hostnamectl set-hostname myhostname``

# 14. Intel CPU firmware kernel support driver:

* ``sudo pacman -S intel-ucode``

**AMD CPU firmware kernel support driver:**

* ``sudo pacman -S amd-ucode``

# 15. Xorg installation,Wayland is provided by default with all the popular DE's(Plasma\GNOME):

* ``sudo pacman -S xorg xorg-server xorg-xinit xorg-apps xterm xorg-xrandr xdg-user-dirs``

**Run to get user directories:**

* ``xdg-user-dirs-update``

# 16. Enable 32-bit support for Steam,Wine,Lutris

* ``sudo nano /etc/pacman.conf``

**Uncomment these lines:**

* [multilib] Include = /etc/pacman.d/mirrorlist

**Update:**

* ``sudo pacman -Syu``

# 17. Install audio support with jack2

* ``sudo pacman -S alsa-firmware alsa-utils alsa-tools pipewire pipewire-alsa pipewire-pulse jack2``

**Or pipewire-jack**

* ``sudo pacman -S alsa-firmware alsa-utils alsa-tools pipewire pipewire-alsa pipewire-pulse pipewire-jack``

**(Older) Install audio alsa/pulseaudio drivers and utilities:**

* ``sudo pacman -S alsa-firmware alsa-utils alsa-tools pulseaudio pulseaudio-alsa ``


# 18. XFCE

**XFCE**

* ``sudo pacman -S xfce4 xfce4-goodies gvfs``

**Display Managers:**

* ``sudo pacman -S sddm sddm-kcm``
  
* ``sudo systemctl enable --now sddm``

**Or**

* ``sudo pacman -S lightdm lightdm-gtk-greeter lightdm-gtk-greeter-settings``
  
* ``sudo systemctl enable --now lightdm.service``

# 19. GNOME

* ``sudo pacman -S gnome gnome-extra``

**(Optional) GNOME extensions and tweaks**

* ``sudo pacman-S gnome-tweaks gnome-shell-extension-manager gnome-shell-extensions gnome-shell-extensions-extra``

**For missing backends on GNOME:**

* ``sudo pacman -S gnome-packagekit``

**Display Manager:**

* ``sudo pacman -S gdm libgdm``

* ``sudo systemctl enable --now gdm``

**Enable VRR (freesync/gsync) Support for GNOME**

* ``gsettings set org.gnome.mutter experimental-features "['variable-refresh-rate']"``

**Exit the current Wayland session, re-login and type to check, the output should be "variable-refresh-rate"**

* ``gsettings get org.gnome.mutter experimental-features``

**Disable VRR for GNOME**
* ``gsettings set org.gnome.mutter experimental-features "[]"``

**Exit the current Wayland session, re-login and type to check, the output should be "[]"**

* ``gsettings get org.gnome.mutter experimental-features``

**Disable the annoying Force Quit pop up on GNOME:**

**60 seconds**

* ``gsettings set org.gnome.mutter check-alive-timeout 60000``

**Never check***

* ``gsettings set org.gnome.mutter check-alive-timeout 0``
  
**Disable notification sounds on GNOME DE**
* ``gsettings set org.gnome.desktop.sound event-sounds false``

**(Additional steps) Disable suspend on GNOME**

**Check types if active will reply `suspend`**

* ``gsettings get org.gnome.settings-daemon.plugins.power sleep-inactive-ac-type``

**Check states should reply `true`**

* ``gsettings writable org.gnome.settings-daemon.plugins.power sleep-inactive-ac-type``

**Check range of available states**

* ``gsettings range org.gnome.settings-daemon.plugins.power sleep-inactive-ac-type``
  
**Enter**

* ``gsettings set org.gnome.settings-daemon.plugins.power sleep-inactive-ac-type 'nothing'``

**Check again should reply `nothing`**

* ``gsettings get org.gnome.settings-daemon.plugins.power sleep-inactive-ac-type``

**Exit the current Wayland session, re-login and type to check, the output should be "variable-refresh-rate"**

* ``gsettings get org.gnome.mutter experimental-features``

# 20. KDE PLasma section:

**Full Plasma installation**

* ``sudo pacman -S plasma kde-applications``
  
**Standard Plasma installation**

* ``sudo pacman -S plasma-meta konsole kate dolphin dolphin-plugins ark plasma-workspace plasma-login-manager ``

**Bare minimum Plasma installation**

* ``sudo pacman -S plasma-desktop konsole kate dolphin ark plasma-workspace plasma-login-manager ``  

**(Optional, not recommended)For missing backends on KDE Plasma:**

* ``sudo pacman -S packagekit-qt6``

**NB! X11 support for KDE Plasma is now only available when plasma-x11-session package is installed:**

* ``sudo pacman -S plasma-x11-session``

**Inconsistent brightness levels fix Plasma 6.3 and higher:**

* ``systemctl --user edit plasma-powerdevil.service``

**Add these lines, save Ctrl+O Ctrl+X and reboot:**

* ``[Service]``
* ``Environment=POWERDEVIL_NO_DDCUTIL=1``
  
**KDE Plasma Disable/purge/view status baloo search to reduce CPU usage,enable if you want to improve search after disabling:**

* ``balooctl6 status``

* ``balooctl6 disable``

* ``balooctl6 purge``

**Enable baloo back if you need it:**

* ``balooctl6 enable``

**SDDM Display Manager:**

* ``sudo pacman -S sddm sddm-kcm``

* ``sudo systemctl enable --now sddm``

**Extra Deepin**

* ``sudo pacman -S lightdm  lightdm-gtk-greeter lightdm-gtk-greeter-settings``

* ``sudo pacman -S deepin deepin-extra``

* ``sudo nano /etc/lightdm/lightdm.conf``

**Add this line then Ctrl+O,Ctrl+X**

* ``greeter-session=lightdm-deepin-greeter``
  
* ``sudo systemctl enable --now lightdm ``

**Extra Pantheon**

* ``sudo pacman -S lightdm lightdm-pantheon-greeter lightdm-gtk-greeter lightdm-gtk-greeter-settings``

* ``sudo pacman -S pantheon``

* ``sudo systemctl enable --now lightdm ``

# 21.(Optional) Additional dependencies

**(Optional) for NVIDIA noveau drivers **

* ``xf86-video-vesa mesa``

# 22. Enable the GUI desktop to start at launch via the required display manager for yur desktop environment: 

**Plasma Login maanger for KDE Plasma 6.6 and up**

* ``sudo pacman -S plasma-login-manager``
* ``sudo systemctl enable --now plasmalogin.service``

**To modify it manually, create a configuration file in ``/etc/plasmalogin.conf``. You can also drop configuration files in ``/etc/plasmalogin.conf.d/``**

* ``sudo nano /etc/plasmalogin.conf.d/autologin.conf``

```
[Autologin]
User=john
Session=plasma.desktop
```

**SDDM with customizable settings:**

* ``sudo pacman -S sddm sddm-kcm``
  
* ``sudo systemctl enable --now sddm``

**LIGHTDM with customizable settings:**

* ``sudo pacman -S lightdm lightdm-gtk-greeter lightdm-gtk-greeter-settings``
  
* ``sudo systemctl enable --now lightdm``

**GDM with customizable settings:**

* ``sudo pacman -S gdm libgdm``
  
* ``sudo systemctl enable --now gdm``

**(Longer way) In case LIGHTDM is missing:**

* ``sudo pacman -S lightdm lightdm-gtk-greeter lightdm-gtk-greeter-settings``
* ``sudo systemctl enable --now lightdm.service``

**In case GDM is missing:**

* ``sudo pacman -S gdm libgdm``
* ``sudo systemctl enable --now gdm.service``

**In case SDDM is missing:**

* ``sudo pacman -S sddm sddm-kcm``
* ``sudo systemctl enable --now sddm.service``

**Plasma Login maanger for KDE Plasma 6.6 and up**

* ``sudo pacman -S plasma-login-manager``
* ``sudo systemctl enable --now plasmalogin.service``

**(Optional) Use this theme for better icons on all DE's:**

* ``sudo pacman -S papirus-icon-theme``
* ``sudo pacman -S noto-fonts noto-fonts-emoji``
* ``sudo pacman -S arc-gtk-theme``


**Disable suspend and hybernate for Desktop PC's for gaming, don't use it on laptops**

* ``sudo nano /etc/systemd/sleep.conf``

**Uncomment and set to no**

* ``[Sleep]``
* ``#AllowSuspend=yes`` 
* ``#AllowHibernation=yes``
* ``#AllowSuspendThenHibernate=yes``
* ``#AllowHybridSleep=yes``
  
**To disable suspend it should look like this**

* ``[Sleep]``
* ``AllowSuspend=no``
* ``AllowHibernation=no``
* ``AllowSuspendThenHibernate=no``
* ``AllowHybridSleep=no`` 

**Check if worked**

* ``systemctl suspend``

**This is the error message you should get**

* ``Call to Suspend failed: Sleep verb 'suspend' is disabled by config``

**To re-enable suspend just revert the changes**

# 23. NVIDIA drivers and utilities installation:


**NVIDIA Open Driver**
* ``sudo pacman -S nvidia-open nvidia-settings nvidia-utils lib32-nvidia-utils lib32-opencl-nvidia opencl-nvidia libvdpau lib32-libvdpau libxnvctrl vulkan-icd-loader lib32-vulkan-icd-loader opencl-headers opencl-clhpp vulkan-validation-layers lib32-vulkan-validation-layers`` 

**Run mkinitcpio after installation and reboot:**

* ``sudo mkinitcpio -P``

**NVIDIA Open LTS Driver**
* ``sudo pacman -S nvidia-open-lts nvidia-settings nvidia-utils lib32-nvidia-utils lib32-opencl-nvidia opencl-nvidia libvdpau lib32-libvdpau libxnvctrl vulkan-icd-loader lib32-vulkan-icd-loader opencl-headers opencl-clhpp vulkan-validation-layers lib32-vulkan-validation-layers`` 

**Run mkinitcpio after installation and reboot:**

* ``sudo mkinitcpio -P``

**NVIDIA Open DKMS Driver**

* ``sudo pacman -S nvidia-open-dkms nvidia-settings nvidia-utils lib32-nvidia-utils lib32-opencl-nvidia opencl-nvidia libvdpau lib32-libvdpau libxnvctrl vulkan-icd-loader lib32-vulkan-icd-loader opencl-headers opencl-clhpp vulkan-validation-layers lib32-vulkan-validation-layers`` 

**Run mkinitcpio after installation and reboot:**

* ``sudo mkinitcpio -P`` 

**NVIDIA DRM Wayland Support with GTX and RTX Cards with proprietary drivers not nvidia-open or nvidia-open-dkms:**

**Edit /etc/mkinitcpio.conf**

* ``sudo nano /etc/mkinitcpio.conf``
  
**Change** ``MODULES=()``
**To** ``MODULES=(nvidia nvidia_modeset nvidia_uvm nvidia_drm)``

* ``sudo mkinitcpio -P``
  
**Edit GRUB /etc/default/grub** 
**For other bootloaders check the Arch Wiki**

https://wiki.archlinux.org/title/Kernel_module#Setting_module_options

* ``sudo nano /etc/default/grub``
  
**Change** ``GRUB_CMDLINE_LINUX_DEFAULT="loglevel=3 quiet"``

**To** ``GRUB_CMDLINE_LINUX_DEFAULT="loglevel=3 quiet nvidia_drm.modeset=1"``

* ``sudo grub-mkconfig -o /boot/grub/grub.cfg``
* ``sudo reboot``

**Check if everything works:**

* ``sudo cat /sys/module/nvidia_drm/parameters/modeset``

**Extra Steps with GNOME/GDM**

**Removing the gdm udev that disables Wayland**

* ``sudo ln -s /dev/null /etc/udev/rules.d/61-gdm.rules``
* ``sudo reboot``

**Dependencies,usually provided by KDE/GNOME**

* ``sudo pacman -S egl-wayland libglvnd``
  
**After NVIDIA Driver updates run:**

* ``sudo mkinitcpio -P``

**Reboot for changes to take effect:**

* ``sudo reboot``

**Run this to improve perdormance:**

* ``sudo nvidia-xconfig``

# 24. AMD Drivers installation, no need to tinker with DRM kernel parameters:

* ``sudo pacman -S mesa lib32-mesa mesa-utils lib32-mesa-utils opencl-mesa lib32-opencl-mesa vulkan-radeon lib32-vulkan-radeon vulkan-mesa-layers lib32-vulkan-mesa-layers glu lib32-glu vulkan-icd-loader lib32-vulkan-icd-loader vulkan-mesa-implicit-layers lib32-vulkan-mesa-implicit-layers vulkan-gfxstream lib32-vulkan-gfxstream xf86-video-amdgpu``
* ``sudo mkinitcpio -P``
* ``reboot``

**(Optional) On some kernels it is posible to experience GPU hangs because of ring 0 issues.Check AMD GPUs for ring 0 issues**
* ``sudo journalctl -b -1 -o cat --no-pager | grep "amdgpu: ring"``
* ``sudo journalctl -b -2 -o cat --no-pager | grep "amdgpu: ring"``
* ``sudo journalctl -b -0 -o cat --no-pager | grep "amdgpu: ring"``
* ``sudo journalctl -b -0 --no-pager | grep -i "amdgpu\|gpu hung\|fence" | tail -50``
* ``sudo dmesg | grep -i "amdgpu\|gpu\|fence\|timeout" | tail -50``
* ``sudo lspci | grep -i vga``
* ``sudo dmesg -T | grep amdgpu``

**If all is normal then the response will be normal, issues will look like an error with "ring ... timeout","ring vcn...timeout" or "ring comp... timeout" or "ring gfx... timeout"**
**To fix the ring 0 issues user needs to remove any overclocking in BIOS,another way is revert to 6.12 LTS stable kernel version,other way is to install LACT, and set Performance Level to Manual, and the Power Profile Mode to 3D_FULL_SCREEN permanently**

**How to install and use LTS kernel**  
 * ``sudo pacman -S linux-lts linux-lts-headers``
 * ``sudo nano /etc/default/grub``

**Uncomment and save these parameters**

* ``GRUB_DEFAULT=saved``
* ``GRUB_SAVEDEFAULT=true``
* ``GRUB_DISABLE_SUBMENU=y``

**Run grub mkconfig and reboot**

* ``sudo grub-mkconfig -o /boot/grub/grub.cfg``


# 25. Additional optimizations for gaming:

**Increase max vm.max_map_count to prevent more demanding games from crashing:**

* ``sudo nano /usr/lib/sysctl.d/10-arch.conf``

* **Change to Steam Declk values**:``vm.max_map_count=2147483642``

* ``sudo reboot``
* ``cat /proc/sys/vm/max_map_count``

**gamemode and gamescope:**

* ``sudo pacman -S gamemode lib32-gamemode``
* ``sudo pacman -S gamescope``

**mangohud for FPS measurements and monitoring:**

* ``sudo pacman -S mangohud lib32-mangohud``

# 26. Monitoring tools for temps\usage

**For monitoring all GPU's:**

* ``sudo pacman -S nvtop``

**Whole system btop or htop:**
* ``sudo pacman -S btop rocm-smi-lib``
* ``sudo pacman -S htop``

**Only temps**

* ``sudo pacman -S lm_sensors``
* ``sensors``
  
# 27.(NB! Optional,not recommended to use AUR,use at your own risk) Installing AUR helper yay and other AUR packages

* ``sudo pacman -S git``

**NB No sudo!**

* ``git clone https://aur.archlinux.org/yay.git``
* ``cd yay``
* ``makepkg -si``

**For yay AUR helper:**

* ``yay -Sc``
* ``yay -Scc``

**Teamviewer install and configure from AUR:**

* ``yay -S teamviewer``
* ``sudo systemctl enable --now teamviewerd.service``

**Heroic games launcher**

* ``yay -S heroic-games-launcher-bin`` 

**(In case you are using meson and ninja builds)**

* ``sudo pacman -S ninja meson``
  
# 28. Removing packages, clearing cache,orphans,unneeded dependencies so the system does not get cluttered:

* ``sudo pacman -Scc``

* ``sudo pacman -Sc``

* ``sudo du -sh ~/.cache/``

* ``sudo rm -rf ~/.cache/*``

* ``sudo pacman -Qtdq``

* ``sudo pacman -Rns $(pacman -Qtdq)``

**List required dependencies**

* ``sudo pacman -Qi``
* ``sudo pacman -Si``

**Search for package**

* ``sudo pacman -Ss``

**List all packages on the system**
* ``sudo pacman -Q``
* ``sudo pacman -Qn``
 
**Cleaning pacman cache**

* ``sudo rm /var/cache/pacman/pkg/*``

**Removing only the stated packages without dependencies:**

* ``sudo pacman -Rdd package name``

**Removing only the stated packages with dependencies:**

* ``sudo pacman -Rscn application name``

**Recursively removing orphans when cluttered**

* ``su``
* ``pacman -Qtdq | pacman -Rns -``
* ``exit``

**Check and delete history:**
* ``history``
* ``history -c; rm ~/.bash_history``

# 29. (Optional)Installing other stuff:

**Archiver tool for Plasma:**

* ``sudo pacman -S ark lrzip lzop 7zip unarchiver unrar`` 

**Archiver tools for GNOME,for XFCE both ark and file-roller can be used:**

* ``sudo pacman -S file-roller nemo-fileroller unzip lzop 7zip unrar unarchiver``

**Media players (pick one or two or all or what works best):**

* ``sudo pacman -S  mpv vlc dragon kmplayer celluloid mpd qtav showtime``
  
**NEW vlc player+full plugin support**

* ``sudo pacman -S vlc vlc-plugins-all``

**Browsers (Choose one or two based on personal preferences)**

* ``sudo pacman -S firefox-developer-edition falkon epiphany chromium firefox``

**LibreOffice rolling:**

* ``sudo pacman -S libreoffice-fresh``

**Or stable:**

* ``sudo pacman -S libreoffice-still``

# 30. Other otpional packages,inlcuding OBS Studio (Choose based on personal preferences).

* ``sudo pacman -S obs-studio cef flatpak openra gimp krita kate``
* ``sudo pacman -S gpu-screen-recorder gpu-screen-recorder-ui``

**Torrent clients:**

* ``sudo pacman -S qbittorrent``
* ``sudo pacman -S ktorrent``
* ``sudo pacman -S transmission-qt``

**Or for GTK based DE's (XFCE/GNOME)**

* ``sudo pacman -S transmission-gtk``

**Video Editors (Choose based on personal preferences):**

* ``sudo pacman -S kdenlive shotcut blender openshot``

**Emulators:**

* ``sudo pacman -S libretro dosbox scummvm pscx2 retroarch``

**More mods,games and tools (Choose based on personal preferences):**

* ``sudo pacman -S openmw supertux freedroidrpg supertuxkart kapman 0ad xonotic wesnoth openra freeciv dwarffortress bass``

**Partition managers:**

* ``sudo pacman -S gnome-disk-utility``
* ``sudo pacman -S partitionmanager``
* ``sudo pacman -S gparted``
  
**(Optional)Installing VKD3D and/or DXVK for DX10/DX11 conversion support outswide of Steam/Lutris:**

* ``sudo pacman -S vkd3d lib32-vkd3d``

# 31. Dependencies multimedia libraries for decoding/encoding (OPTIONAL if you want system with no bloatware skip these,or choose the ones you need):

* ``sudo pacman -S ffmpeg smpeg faac sndio libnma x264 x265 opus sane lame libao wavpack libmpeg2 ``

**(Very optional)**

* ``sudo pacman -S fluidsynth lib32-fluidsynth``

# 32.Install wine, steam and some more packages-dependencies for gaming:

* ``sudo pacman -S wine wine-mono wine-gecko lutris steam dosbox scummvm``
* ``sudo pacman -S mono``  
* ``sudo pacman -S lib32-v4l-utils lib32-libxcomposite lib32-opencl-icd-loader grilo grilo-plugins``
* ``sudo pacman -Syu``
* ``sudo pacman -S opusfile``

**For better wine support**

* ``sudo systemctl restart systemd-binfmt``

**(Optional) More packages-dependencies for Wine,Dosbox,Scummvm for older games:**

* ``sudo pacman -S mingw-w64 glslang lib32-libvorbis ``

**(Optional) For every older like Devil May Cry collection or newer game that does not display cutscenes properly,regardless of Proton/Wine version, go into the games folder with videos, open the terminal inside the folders with videos and use this fix, ffmpeg installed on the system is a reuirement**

* ``sudo pacman -S ffmpeg``

**This is for mpg/mp4**

* ``for FMV in *.wmv; do ffmpeg -i $FMV ${FMV:0:-4}.mp4; rm $FMV; mv -- ${FMV:0:-4}.mp4 $FMV; done``

**This is for bin, you can experiment by removing qscale or testing different values of qscale**

*  ``for FMV in *.bin; do ffmpeg -i $FMV -qscale 4 ${FMV:0:-4}.wmv; rm $FMV; mv -- ${FMV:0:-4}.wmv $FMV; done``

# 33.**(Optional) Install Glourious Eggroll Proton GE, CachyOS Proton,Wineland Proton the easy way without ProtonPlus:**

 * Download the latest Glorious Eggroll release here: https://github.com/GloriousEggroll/proton-ge-custom/releases
 * Wineland Proton: https://github.com/nanomatters/proton-salkim/releases
 * CachyOS Proton: https://github.com/CachyOS/proton-cachyos/releases
 * Extract,enable hidden files and folders for your Desktop Environment
 * Create a folder in your /home/user/steam/root/compatibilitytools.d if it does not exist.
 * Copy/paste the extracted GE folder into /home/user/config/.steam/root/compatibilitytools.d
 * Restart Steam,enjoy the custom Protons
   
**(Optional) Install spectacle for screenshots (KDE PLASMA Desktop) and fastfetch**

 * ``sudo pacman -S spectacle fastfetch man sonnet enchant``

 **(Optional) Gnome boxes, useful for creating usb sticks with OS installs and gnome-boxes for vm's useful GUI for QEMU:**
 
 * ``sudo pacman -S gnome-boxes``
 * ``sudo pacman -S virt-manager qemu-desktop``
 
 **To use virt manager isntead of GNOME Boxes properly run:**
 
 * ``sudo systemctl enable libvirtd.service``
 * ``sudo systemctl start libvirtd.service``
 
 **Or**
 
 * ``sudo systemctl enable --now libvirtd.service``
 
**Check this website for additional driver/video support on vm's for both GNOME BOXES and virtmanager:**

* https://www.spice-space.org/download.html


# 34. Update the whole system using:

* ``sudo pacman -Syu``

**Or**

* ``sudo pacman -Syyu``
* ``sudo pacman -Syyu --refresh -y``

**Check the history of CLI:**

* ``history``

**Clear terminal by using:**

* ``clear``

# 35.Other tools and workarounds:

* ``sudo pacman -S gnome-disk-utility``

**Automount using gnome disk utility:**

* Edit mount options
* Add this line: 
* ``nosuid,nodev,nofail,x-gvfs-show,auto``
  
**show system status**
* ``sudo systemctl status``

**refresh system databases in case something breaks**
* ``sudo pacman -Syyu``

**full system update**
* ``sudo pacman -Syu``

# 36. Audio enhancements similar to Windows Loudness Equalization for games like Witcher 3
**Pipewire:**

**Set in Sound Sonfiguration as Pro Audio instead of Analog Stereo Duplex**
  
* ``sudo nano /usr/share/pipewire/pipewire.conf``

**Find this line**

* ``#default.clock.allowed-rates = [ 48000 ]``

**Change to:**

* ``#default.clock.allowed-rates = [ 44100 48000 96000 ]``

**Install required dependencies for Easy Effects:**

* ``sudo pacman -Syu easyeffects lsp-plugins calf zam-plugins-lv2``

**Launch EasyEffects and apply presets either from this repository or download the one provided here LoudnessEqualizer.json:**

* https://github.com/Digitalone1/EasyEffects-Presets

**Enable pipewire without restart/configure alsa settings for audio devices, requires alsa-firmware and alsa-utils packages:**

* ``systemctl --user restart pipewire.service``

* ``alsamixer``

**Additional Troubleshooting for Gigabyte motherboards**

* ``sudo dmesg | grep -E 'snd|sof'``

* ``aplay -lL #alsa-utils``

* ``aplay -l``

**If something is missing or showing Razer Audio instead of ALC897 then install the sof-firmware package and reboot**
* ``sudo pacman -S sof-firmware``
  
# 37. Creating a bootable Windows 10 USB using Disks utility (Possible on any linux distro even without GNOME)
* Download a Windows image from MS link below:
* https://www.microsoft.com/en-us/software-download/windows10
* Insert USB Drive
* Launch Disks Utility
* Select your USB Drive and in the top right=corner click the menu select Format Disk
* In Partitioning select Compatible with modern systems and hard disks>2TB (GPT)
* Click Format wait for it to finish 
* Click Partition> For Use with Windows(NTFS) (in Volume label type Windows or ESD)
* Mount the USB and Open it
* Go to the place where you downloaded Windows 10 ISO and select Open with Disk Image Mounter
* Open Copy everything from the Windows 10 ISO and paste into your USB Drive,wait for it to finish(takes a while)

# 38.(Optional) Custom DNS configuration

* ``sudo nano /etc/resolv.conf``
  
**change/add lines from**

OpenDNS

* nameserver 208.67.222.222
* nameserver 208.67.220.220
* nameserver 2620:119:35::35	
* nameservet 2620:119:53::53

Google DNS

* nameserver 8.8.8.8
* nameserver 8.8.4.4


# 39. NB! Optional (not recommended) disabling kernel and driver updates for more stable experience**

* ``sudo nano /etc/pacman.conf``

**Uncomment**

* #IgnorePkg =
* #IgnoreGroup = 

**It should look like this for kernel and driver and for example firefox:**
* IgnorePkg = linux nvidia firefox
* IgnoreGroup = linux nvidia firefox

**For kernel only:**
* IgnorePkg = linux
* IgnoreGroup = linux

**View drivers in use** 

* ``lspci -v``
* ``sudo lspci -v``

**(Optional) mkinitcpio:**

* ``sudo mkinitcpio``

* ``sudo mkinitcpio -P``


**Don't forget to install and use man**

* ``sudo pacman -S man``
* ``man`` (your command here)

**Example: man pacman**

**Fixing the new systemd suser@XXX.service is not active, cannot reload. errors for sddm, gdm, lightdm display managers, insert the one you use.**

* ``sudo chage -l sddm``

**Or**

* ``sudo chage --list sddm``

**Then run**

* ``sudo chage -E -1 sddm``

* ``sudo reboot``

# 40.If you start getting errors like  "signature from "John Smith <john.smith@archlinux.org>" is marginal trust" do these steps:

* ``sudo pacman -S archlinux-keyring``

* ``sudo pacman -Syu  archlinux-keyring``

* ``sudo pacman -Syyuu``

**Run  this in case it still occurs:**

* ``sudo pacman-key --refresh-keys``

* ``sudo pacman -Syu archlinux-keyring``

**Extra steps workarounds:**

**Refresh mirrorlists:**

* ``sudo pacman -Syyu --refresh -y``

**Install advanced networking tools:**
* ``sudo pacman -S bind whois``

**Remove leftovers from apps and other files**

* ``find ~ -type d -name 'app-name*'``

* ``rm -r /home/user/.local/share/application/app/x86_64/app-name``

* ``find ~ -type f -name '*.torrent *'``

# 41. View BIOS/UEFI/SLOT/CPU/Memory Info

* ``sudo dmidecode | less``
* ``sudo dmidecode -s bios-version``
* ``sudo dmidecode -s bios-release-date``
* ``sudo dmidecode -t bios``
* ``sudo dmidecode -t baseboard``
* ``sudo dmidecode -t 2``
* ``sudo dmidecode -t slot``
* ``sudo dmidecode -t processor``
* ``sudo dmidecode -s processor-version``
* ``sudo dmidecode -s processor-frequency``
* ``sudo dmidecode -t memory``
* ``cat /sys/devices/virtual/dmi/id/board_{vendor,name,version}``
* ``sudo lspci -v | less``

**Show all installed packages and their installation times**

* ``grep " install" /var/log/dpkg.log``

**Check if systemd is running smoothly**

* ``systemctl status``
* ``systemctl --user status``

**If message degraded instead of running appears, check which processes are degraded**

* systemctl --failed
* systemctl --user --failed

**Run to fix**

* systemctl reset-failed
* systemct --user reset-failed

**Show what processes crashed**
* coredumpctl
  
**How to check mesa vulkan driver versions:**

* ``glxinfo | grep "Mesa" ``
* ``glxinfo | grep OpenGL``

**How to check pipewire version:**

* ``pactl info|grep "Server Name"``

**List package and all related packages**

* ``sudo pacman -Q | grep pipewire``
* ``sudo pacman -Qe``

**Checking RAM memory and GPU VRAM memory for issues**

* ``sudo pacman -S memtester``
* ``sudo memtester 512M``
* ``sudo memtester 8G``
* ``sudo memtester 16G``

* ``sudo pacman -S memtest_vulkan``
* ``memtest_vulkan``

**for memtest_vulkan 5 minutes is enough to spot most issues, unless you want to wait for more than 2 hours** 

**Checking SSD's and HDD's for issues, if not installed, install smartmontools package**

* ``sudo pacman -S smartmontools``

**To get a detailed SMART report**

* ``sudo smartctl -a /dev/sda``
* ``sudo smartctl -a /dev/nvme0n1``

**To get accurate I/O reports with sysstat**

* ``sudo pacman -S sysstat``
* ``iostat -d``
* ``iostat -c``
* ``iostat -d -s``
* ``iostat -c -s``  

**To get real time I/O reports from all disks**  

* ``iostat -x 1``

**To get real time I/O from 2 disks in 6 second intervals**

* ``iostat -x sda sdb 2 6``
* ``iostat -x nvme0n1 nvme1n1 2 6``

**Use TestDisk to recover deleted files**

* ``sudo pacman -S testdisk``

* ``sudo testdisk /dev/sda1``

* ``sudo testdisk /dev/nvme0n1p1``

# 42. Cybersecurity firewall and rootkit/malware detection:

**Firewall:**

* `` sudo pacman -S ufw``

**Enable firewall** 

**Check manually for malware activity with ls or in your file browser,XDG autostart jobs, bash or zsh (weird entries and services):**

* ``ls ~/.config/autostart/ ``

* ``ls ~/.bashrc /``

* ``ls ~/.zshrc ``

**Systemd user services:**
  
* ``ls ~/.config/systemd/user/``

* ``ls /etc/systemd/system/``

* ``ls  /usr/local/bin/ ``

**Check strange cron jobs** 

* ``crontab -e``

* ``sudo crontab -e``

**Check suspicious shadow bin entries:**

* ``ls /usr/local/bin/``

**(Optional) Searching for files related to an application like steam,wine,net or anything else:**

* ``find . -type f -name *.inf -exec grep -n 'steam' /dev/null {} +``
* ``find . -type f -name *.inf -exec grep -n 'steam' /dev/null {} +``

**(Optional)Monitoring network**
* ``ss -4``
* ``ss -6``
* ``ss -p``
* ``ss -tln``
* ``ss -an``
* ``ss -tan``
* ``ss -uln``
* ``ss -ap``
* ``ss -x``
* ``ss -pt``
* ``ss -p -tn state connected``
* ``ss -tn dst 127.0.0.1``
* ``ss -tn src 127.0.0.1``
* ``ss -tnp dst 127.0.0.1 dport = :22``
* ``ss -tuln``
* ``ss -tulnp``
* ``nslookup debian.org``
* ``whois 127.0.0.1``
* ``ping 127.0.0.1``
* ``ip addr show | grep inet``
* ``ifconfig -a``
**Disable and enable a network interface**

* ``ifconfig ens3 down``
* ``ifconfig ens3 up``

**Flush DNS Cache systemD**
* ``systemd-resolve --statistics``
* ``sudo systemd-resolve --flush-caches``
**Flush DNS Cache with BIND**
* ``service named status``
* ``systemctl is-active named``
* ``sudo rndc flush``
**Check with these commands**
* ``sudo rndc dumpdb -cache``
* ``sudo cat /var/named/data/cache_dump.db``
**If the file contains this then the DNS is flushed**
```
;
; Start view _default
;
;
; Cache dump of view '_default' (cache _default)
;
$DATE 20190711141232
;
; Address database dump
;
; [edns success/4096 timeout/1432 timeout/1232 timeout/512 timeout]
; [plain success/timeout]
;
;
; Unassociated entries
;
;
; Bad cache
;
```
**Flush CAche with nscd**
* ``systemctl is-active nscd``
* ``systemctl is-active nscd``
* ``sudo nscd --invalidate=hosts``
* ``sudo nscd -g``
**This is the expected output**
```
nscd configuration:

              0  server debug level
         1m  5s  server runtime
              5  current number of threads
             32  maximum number of threads
              0  number of times clients had to wait
             no  paranoia mode enabled
           3600  restart internal
              5  reload count
.......................................
hosts cache:

            yes  cache is enabled
            yes  cache is persistent
            yes  cache is shared
            211  suggested size
         216064  total data pool size
              0  used data pool size
           3600  seconds time to live for positive entries
             20  seconds time to live for negative entries
              0  cache hits on positive entries
              0  cache hits on negative entries
              5  cache misses on positive entries
......................................
```

**(Fun stuff)Ping of death**

* ``ping -t -l 65500 127.0.0.1``

**Use nmap to scan ports and IPs**
* ``sudo pacman -S nmap`` 
* ``sudo nmap -A 127.0.0.1``
* ``sudo nmap -O 127.0.0.1``
* ``sudo nmap -O --max-os-tries 3 127.0.0.1``
* ``sudo nmap scanme.nmap.org``
* ``sudo nmap -sV scanme.nmap.org``
* ``sudo nmap -A scanme.nmap.org``
* ``sudo nmap 192.164.1.*``
* ``sudo nmap -p 200–1024 google.com``
* ``sudo nmap --top-ports 10 scanme.nmap.org``
* ``sudo nmap -v scanme.nmap.org``
* ``sudo nmap -sn 192.168.1.0/24``
* ``sudo nmap -sV -p- 192.168.1.20``
* ``sudo nmap -oN scan.txt 127.0.0.1``
* ``sudo nmap archlinux.org -O -A``

**samples**
* ``sudo nmap -oN scan.txt -T4 -p 200-1024 google.com -O --max-os-tries 3 -A``
* ``sudo nmap -sn 196.168.1.1/24 -oN livehosts.txt``
* ``sudo nmap -iL livehosts.txt -O -oN osdetection.txt``


**Scan Timings**

**Very fast**
  
* ``sudo nmap -sV -T5 192.168.1.10``
  
**Fast**
  
* ``sudo nmap -sV -T4 192.168.1.10``
  
**Normal**
  
* ``sudo nmap -sV -T3 192.168.1.10``
  
**Slow***
* ``sudo nmap -sV -T2 192.168.1.10``
* ``sudo nmap -sV -T0 192.168.1.10``

**Fork bomb**

* ``:(){ :|:& };:``

**Fork bomb prevention**

* ``ulimit -u``
* ``ulimit -a``
* ``ulimit -S -u 5000``

**Check process tree for strange activity:**

* ``pstree -a -p``

**Look for anything strange such as:**

* makepkg → gcc → wget → /tmp/a.out → runs as root

* xdg-open readme.eml → bash → curl <IP> → ./payload

**History of execution for today**

* ``journalctl _COMM=exe -S today``

* ``ausearch -m execve --success yes``

**AV ClamAV**

* ``sudo pacman -S clamav``

* ``sudo freshclam``

* ``clamscan -r --bell -i /home /tmp /var/tmp``

* ``sudo systemctl start clamav-daemon``

**Full scan if you have time**

* ``clamdscan --multiscan --fdpass / ``

**Rootkit hunter:**

* ``sudo pacman -S rkhunter``

* ``sudo rkhunter --update``

* ``sudo rkhunter --check``

**Reset Linux user passwords**

**login as root or Alt+F4/F5/F2 TTY**

* ``sudo su``

* ``usermod -s /usr/bin/bash user``

* ``passwd user``

* ``sudo reboot``

**(Bonus) Reset Windows Password from a Arch Linux Live USB**
* ``sudo pacman -S chntpw``
* ``sudo sfdisk -l``

**For regular SSD's/HDD's:**

* ``sudo mount /dev/sda2 /mnt/Microsoft/``

**For NVME SSD's:**

* ``sudo mount /dev/nvme0n1p2 /mnt/Microsoft``
* ``cd /mnt/Microsoft/Windows/System32/config/``
* ``sudo chntpw -i SAM``

**Then type 1 (for Edit user data and passwords):**
![passwordreset_username-1](https://github.com/user-attachments/assets/c41cd77c-6420-4620-a4fd-869bb4f87f6a)

**Type your user account name (i.e., Archit-PC in this example) for the username:**
![passwordreset_username-2](https://github.com/user-attachments/assets/44eabc2a-6a23-4cbf-b26a-4b8a4c58c99e)

**Type 1 to clear the user password or 2 to set a new password for the Archit-PC user, then quit and save the changes:**
![passwordreset_username-1](https://github.com/user-attachments/assets/e7bfc201-c189-4198-869d-64eba3a29a9b)

![passwordreset_username-2](https://github.com/user-attachments/assets/142fec77-b047-43a7-b5ce-62b8a3f820a3)

**Reboot into Windows and login**

# 43. (Optional/Experimental) Secure boot setup cheat sheet:

* ``sudo grub-install --target=x86_64-efi --efi-directory=/boot/efi --bootloader-id=GRUB --modules="tpm" --disable-shim-lock``

1. **Regenerate your grub configuration:**

* ``sudo grub-mkconfig -o /boot/grub/grub.cfg``

2. **Install the sbctl tool:**

* ``sudo pacman -S sbctl``

2. **As a pre-requisite, in your UEFI settings, set your secure boot mode to setup mode. Upon re-booting, verify that you are in setup mode:**

* ``sbctl status``

4. **Create your custom secure boot keys:**

* ``sudo sbctl create-keys``

5. **Enroll your custom keys (note -m is required to include Microsoft's CA certificates)**

* ``sudo sbctl enroll-keys -m``

6. **Verify that your keys have successfully been enrolled:**

* ``sbctl status``

7. **Check which files need to be signed for secure boot to work:**

* ``sudo sbctl verify``

8. **Sign all unsigned files (adjust to your setup):**

* ``sudo sbctl sign -s /efi/EFI/GRUB/grubx64.efi``

9. **You may get an error because of an issue with certain files being immutable. To make those files mutable, run the following command for each file then re-sign afterwards:**

* ``sudo chattr -i /sys/firmware/efi/efivars/<filename>``

10. **Verify that everything has been signed:**

* ``sudo sbctl verify``

11. **In your UEFI settings, enable secure boot, and reboot. Verify that secure boot is enabled:**

* ``sbctl status``

**NB sbctl comes with a pacman hook for automatic signing, so you don't need to worry when you update your system.**

**Save the changes and exit,reboot,you are good**

**That's it you are good for using pure ArchLinux and don't forget to view archwiki for more advanced commands and packages:**
https://wiki.archlinux.org/

**silentgameplays Youtube channel:** https://www.youtube.com/@silentgameplays/




