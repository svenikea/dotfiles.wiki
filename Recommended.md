# Recommended packages for ricing up the setup

* **Terminal emulator**: ```termite```, ```kitty``` or any emulator
* **Wallpaper switcher**: ```nitrogen``` or ```feh```
* **Bluetooth GUI**: ```blueman```
* **Text editor**: highly recommend ```neovim``` or ```neovim-qt``` for GUI like application and of course lots of plugins
* **Office** suite I use ```freeoffice```
* **Browser** could be ```firefox``` or ```google-chrome``` whatever

# Recommend fonts for neovim and other terminal-based application to have icons 
* **Nerd-fonts**: ```nerdfont-complete``` or follow [ryanoasis](https://github.com/ryanoasis/nerd-fonts) to patch your own font
* **File icons** [alexanderjeurissen](https://github.com/alexanderjeurissen/ranger_devicons)

# Switching default time format
* It's easy to change the time format from 24-hours to 12-hours, just need to add this line 
```" %a %b %d, %I:%M %P"``` in ```mytextclock = wibox.widget.textclock()```, it's pretty easy
# Enable Tap to click
* Create this file then logout
```
Section "InputClass"
    Identifier "touchpad"
    Driver "libinput"
    MatchIsTouchpad "on"
    Option "Tapping" "on"
    Option "TappingButtonMap" "lmr"
EndSection
```