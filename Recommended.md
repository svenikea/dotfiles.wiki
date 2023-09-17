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

# Nvidia Optimus QT start at boot
* Create this file ```~/.config/systemd/user/nvidia-optimus-qt.service``` then enable it
```
[Unit]
Description=Optimus Manager
[Service]
Type=simple
Restart=always
RestartSec=1
ExecStart=/usr/bin/optimus-manager-qt

[Install]
WantedBy=graphical-session.target
```

# SSH Agent
* Sometimes when we add SSH key into ssh agent we have to start the session, this could be annoying. To mitigate this, we can create a user systems for this 
* Create his file on `~/.config/systemd/user/ssh-agent.service` and enable it
* Then set the environment variable by exporting this to the shell ```echo export SH_AUTH_SOCK=$XDG_RUNTIME_DIR/ssh-agent.socket >> ~/.zshrc or ~/.bashrc```

```
[Unit]
Description=SSH key agent

[Service]
Type=simple
Environment=SSH_AUTH_SOCK=%t/ssh-agent.socket
ExecStart=/usr/bin/ssh-agent -D -a $SSH_AUTH_SOCK

[Install]
WantedBy=default.target
```

# Power management
* If you are using a laptop then ```tlp``` is an excellent method to control your battery usage 
* Then you enable by using this two command 
```
sudo systemctl enable tlp.service && sudo systemctl start tlp.service
```
>If there's any warning about rfkill then proceed to typing this command

```
sudo systemctl mask systemd-rfkill.socket
```


# Enable open terminal here on Thunar File Manager 

* Go to **Edit**/**Custom configuration actions...**/**Open a Terminal here** 

* Then add this command in the Command field

```sh
sh -c "cd %f && lxterminal"
```

# Fix Laptop brightness not working while using Nvidia driver

* Go to `sudo vim /etc/default/grub` and add this piece of code to Grub config 

```
pcie_aspm=force acpi_osi=
```

Then Update reload Grub config `sudo grub-mkconfig -o /boot/grub/grub.cfg`
