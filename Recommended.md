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
* Create this file ```/etc/X11/xorg.conf.d/90-touchpad.conf``` then logout
```
Section "InputClass"
        Identifier "touchpad"
        MatchIsTouchpad "on"
        Driver "libinput"
        Option "Tapping" "on"
        Option "TappingButtonMap" "lrm"
EndSection
```

# Power management
* If you are using a laptop then ```tlp``` is a great method to control your battery usage 
* Create this file ```/lib/systemd/system/power_control.service```

```
[Unit]
Description=Laptop Power Management

[Service]
ExecStart=/usr/bin/tlp start 
Restart=on-failure
RestartSec=5s

[Install]
WantedBy=multi-user.target
```
* Then you enable by either using these two command 
```
sudo systemctl enable power_control.service
```
or
```
ls -s /lib/systemd/system/power_control.service /etc/systemd/system/multi-user.target.wants
```

* Then you start it with 
```
sudo systemctl start power_control.service
```
* Or you could just make a script and run it when AwesomeWM start 

# Enable open terminal here on Thunar File Manager 

* Go to **Edit**/**Custom configuration actions...**/**Open a Terminal here** 

* Then add this command in the Command field

```sh
sh -c "cd %f && lxterminal"
```
