# Ubuntu 18.04 Gnome setup
<details>
<summary><b>Sound not working<b></summary>
<br>
This is not a solution but a workaround

* Install the pulseaudio and pavucontrol

  ```sudo apt-get install pulseaudio pavucontrol```

* Run it

  ```pulseaudio --start```

* Now you can access ```pavucontrol```


</details>

<details>
<summary><b>Brightness not working<b></summary>
<br>

* Install the ```acpi``` and ```xbacklight```

  ```sudo apt-get install acpi xbacklight```

* Check your ```/sys/class/backlight``` folder 
* If you can see an ```intel_backligh```t folder there and still you are getting the above error then creating a ```/etc/X11/xorg.conf``` file with the below configuration and save it
  ```
  Section "Device"
    Identifier  "Intel Graphics" 
    Driver      "intel"
    Option      "Backlight"  "intel_backlight"
  EndSection
  ```


* Now reboot your computer


</details>

<details>
<summary><b>Awesome not working<b></summary>
<br>

* Because of Gnome it built in in Ubuntu and my Awesomewm is using the git version so it's not going to work 

* Follow this step 
  ```
  sudo apt build-dep awesome
  git clone https://github.com/awesomewm/awesome
  cd awesome
  make package
  sudo apt install ./*.deb
  ```
* If some how the first command said can't find lobx or something like that you'll need to go to the software center and add download binary option

* Create this file ```/usr/share/xsessions/awesome.desktop```
  ```
   [Desktop Entry]
   Name=Awesome
   Comment=Tiling Window Manager
   Type=Application
   Exec=/usr/bin/awesome
   TryExec=/usr/bin/awesome
   ```
* Then reboot and you should able to login in awesomewm
</details>
