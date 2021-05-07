# Ubuntu 18.04 setup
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

* Because of Gnome it built-in in Ubuntu and my Awesomewm is using the git version so it's not going to work 

* Follow this step 
  ```
  sudo apt build-dep awesome
  git clone https://github.com/awesomewm/awesome
  cd awesome
  make package
  sudo apt install ./*.deb
  ```
* If somehow the first command said can't find lobx or something like that you'll need to go to the software center and add download binary option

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

<details>
<summary><b>Ranger failed to start<b></summary>
<br>
For some reason Ubuntu doesn't set its latest python as default and this dotfiles use the latest python which is 3.8.6

First, we need to set python3 as default by issuing this command

```
sudo update-alternatives --config python
```

If it says ```update-alternatives: error: no alternatives for python3``` then do the following

```
sudo update-alternatives --install /usr/bin/python python /usr/bin/python3.6 1
```
Then:

```
sudo update-alternatives --config python
```

We also need exports python environment in our ```.bashrc``` file 

```
export PYTHONPATH=/usr/local/lib/python3.6/dist-packages
```

And Finally: 

* Install the ```ranger-fm``` with pip

  ```pip install ranger-fm```

</details>

<details>
<summary><b>Sleep kills internet connection<b></summary>
<br>

This is a bug in ubuntu 18.04 and apprently using unity has no issues but when running bare bone windows manager this is a big hassle 

* This is a temporary solution but it will work

* Run this command: 
```
sudo systemctl restart NetworkManager
```

This will restart the internet and it should be working. However, after 3-5 minutes the internet stop working again* so instead just disable and re-enable the service again for future proof




</details>

<details>
<summary><b>Can't use apt because some proces is using it<b></summary>
<br>

There are two solutions:

* The first one is **rebooting**
* This solution however is for people who don't want to reboot:
```
sudo rm /var/lib/dpkg/lock*
sudo rm /var/cache/apt/archives/lock
sudo rm /var/lib/apt/lists/lock
sudo dpkg --configure -a
```

</details>

<details>
<summary><b>Can't use Virt-Manager with QEMU<b></summary>
<br>
Virt-manager and QEMU usually require sudo to run but we can add non-root user to libvirtd group so non-root user can run virt-manager

We will create polkit rule by using libvirt group. Create a file like
```
/etc/polkit-1/rules.d/80-libvirt.rules
```

And put following content to the file. This rule will give ```libvirt``` groups users access to the virtualization capabilities without password.

```
polkit.addRule(function(action, subject) {
 if (action.id == "org.libvirt.unix.manage" && subject.local && subject.active && subject.isInGroup("libvirt")) {
 return polkit.Result.YES;
 }
});
```
</details>

<details>
<summary><b>Another composite manager is already runningg<b></summary>
<br>
Ubuntu use mutter as a default compositor manager so we need to uninstall it

* Unisntall mutter

  ```sudo apt-get remove --purge --autoremove mutter```

* Now you can use the effect from picom


</details>

<details>
<summary><b>w3mingdisplay executable not found<b></summary>
<br>
TO fix this in ubuntu try to install ```w3m-img`` package

* Install ```w3-img``

  ```sudo apt-get install w3m-img```

* Now you can preview image in ranger
</details>
<details>
<summary><b>Thunar can't connect to NAS server<b></summary>
<br>
TO fix this in ubuntu try to install ```gvfs-backends, gvfs-common, gvfs-fuse etc`` package

* Install ```gvfs-backends, gvfs-common, gvfs-fuse etc```

```sudo apt-get install gvfs-backends gvfs-common gvfs-fuse etc```

* Now you can connect to NAS server by typing ```samba://<IP Address>```
</details>

# Arch Setup
<details>
<summary><b>Unable to use virsh without root privilege <b></summary>
<br>

To fix this in Arch Linux try copy the libvirt config from ```/etc/libvirt/libvirt.conf``` to ```$XDG_CONFIG_HOME/libvirt/libvirt.conf```


```cat /etc/libvirt/libvirt.conf > $XDG_CONFIG_HOME/libvirt/libvirt.conf```

* Uncomment these line 

```
uri_default = "qemu:///system"
uri_aliases = [
  "hail=qemu+ssh://root@hail.cloud.example.com/system",
  "sleet=qemu+ssh://root@sleet.cloud.example.com/system",
]
```
* Restart libvirt systemd

```
sudo systemctl restart libvirtd
```
</details>
