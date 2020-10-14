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
