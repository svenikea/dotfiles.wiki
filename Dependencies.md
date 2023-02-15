# Dependencies for this setup to work properly 
* I assume you are on a fresh install of Arch Linux then xorg packages are required but if you already installed Arch Linux and it dotfiles then no need to download then just skip to **awesomewm-git**
# **Required Dependencies**
|**Package**|**Description**|**Why we need it**|
|-----------|----------------|------------------|
|[awesomewm-git](https://aur.archlinux.org/awesome-git.git)|Highly configurable framework window manager|Because the community version will not work on this setup so the git version is required|
|[LighDM](https://github.com/canonical/lightdm)|Display manager for login|For sleep, suspend and hibernate feature|
|```tlp```|Power Management|This is very useful on laptop|
|```xorg-server```|Xorg X server|Required for the stock setup|
|```xorg-twm```|Tab Window Manager for the X Window System|For basic tab switching|
|```xorg-xbacklight```|Screen brightness|To control the screen brightness on laptop|
|```kitty```|A modern, hackable, featureful, OpenGL-based terminal emulator|Basic terminal emulator|
|```xorg-xinit```|X.Org initialization program|Allow to start Xorg display server|
|```xorg-xclock```|X clock|To display basic clock|
|```xf86-video-intel``` ```mesa``` ``````libva-intel-driver``````|Intel Graphic driver|These are required to boot to a GUI|



# **Optional Dependencies**

To have best experience and the same look as [my screenshot](https://github.com/kynguyen98/dotfiles/blob/master/images/pic2.png) you need an additional package from the AUR and repository of Arch

|**Package**|**Description**|**Why we need it**|
|-----------|----------------|------------------|
|[awesomewm-wm-widgets](https://github.com/streetturtle/awesome-wm-widgets)|Widgets for Awesome Window Manager|All the widget necessary to make it look like in the picture|
|[awesome-freedesktop-git](https://aur.archlinux.org/awesome-freedesktop-git.git)|Freedesktop.org compliant desktop entries and menu for Awesome WM|Right click open menu list|
|```acpi``` ```acpi_call``` ```acpid```|Client for battery, power, and thermal readings|Modules for the battery widget|
|```alsa-utils``` ```pulseaudio``` ```pulseaudio-alsa``` ```pulseaudio-bluetooth```|Sound and Bluetooth control|Obviously for media consumption|
|[dmenu-git](https://aur.archlinux.org/dmenu-git.git)|A generic menu for X|Replace the stock menu in awesomewm|
|```feh```|Fast and light imlib2-based image viewer|for viewing image and setting wallpapers|
|```htop```|Interactive process viewer|To show running process ID's|
|[picom-jonaburg-git](https://aur.archlinux.org/picom-jonaburg-git.git)|a standalone compositor for Xorg|this will add blur, animation effect|
|```lightdm-gtk-greeter```|GTK+ greeter for LightDM|A better looking login screen|
|```light-locker```|A simple session locker for LightDM|for lock when idle or close lid|
|[libinput-three-finger-drag](https://aur.archlinux.org/packages/libinput-three-finger-drag)|Input device management and event handling library|Allow 3 fingers scroll and select|
|```lxappearance```|Feature-rich GTK+ theme switcher of the LXDE Desktop|For switching themes, icons and more|
|```neofetch```|A CLI system information tool written in BASH that supports displaying|To print system information when start a new terminal|
|```nmtui```|A UI for managing network connection|To connect to wifi|
|[imagemagick-full](https://aur.archlinux.org/imagemagick-full.git)|An image viewing/manipulation program (Q32 HDRI with all features)|Very useful and command-line friendly|
|```mpd```|An MPD server|ncnmpcpp use this as a pulse server for listening to music|
|[redshift-git](https://aur.archlinux.org/redshift-git.git)|Adjusts the color temperature of your screen according to your surroundings (development version)|Best for night owl users|
|[ranger-git](https://aur.archlinux.org/ranger-git.git)|A simple, vim-like file manager|Because it highly customizable and consume fewer resources than other GUI-like file explorers |
|[rofi-git](https://aur.archlinux.org/rofi-git.git)|App Launcher|For window switcher, ssh-launcher, etc|
|[picom-git](https://aur.archlinux.org/picom-git.git)|X compositor (fork of compton) (git-version)|We need it for transparency effect for every window open|
|```xclip```|Command line interface to the X11 clipboard|Enable copy paste command|
|```xautolock```|An automatic X screen-locker/screen-saver|It will detect your activity for locking the session|
|[xfce4-power-manager-git](https://aur.archlinux.org/xfce4-power-manager-git.git)|Power manager for Xfce desktop|Support for lock and suspend the system|
