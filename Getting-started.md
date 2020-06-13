A guide to my Awesome WM setup

##### This guide only focuses on Arch/Arch-based distro. If you are using Debian, Ubuntu or any Linux distribution, you can find tutorials on the internet on how to install awesome wm and ricing it up
<ol>
<li>Install the <b>AwesomeWM</b> git version because I believe the command syntax of the stable and development package is different and in this setup I use the git version so I recommend installing the git version of <b>AwesomeWM</b>. You can install it from AUR 
        
    $ git clone https://aur.archlinux.org/awesome-git.git
    $ cd awesome-git && makepkg -sri

Or you can build it from source. Clone the [repository](https://github.com/awesomeWM/awesome) and follow the instruction there
</li>
<li>Download and install dependencies. If you want minimalist install then look for the required packages and if you want to look just like on the picture then download it all and install, you can change the configuration file if you like </li>
<li>If you have your <b>AwesomeWM</b> config then please make a <b>BACKUP</b> in case my configuration break your <b>AwesomeWM</b> configuration. The config file is at     
    
    $(HOME)/.config/awesome/
</li>
<li>Clone my repo

    $ git clone https://github.com/kynguyen98/dotfiles.git
    $ cd dotfiles/.config

</li>
<li>Copy the content inside the <code>.config</code> folder to your <code>$(HOME)/.config/</code> folder. You may not see it because it's an hidden folder so you have to enable <code>show hidden files</code> in your current DE or open a terminal and type the command <code>cp * $(HOME)/.config/</code>, it will basicaly copy all folder to your <code>.config</code> folder</li>
<li>Next, <b>AwesomeWM</b> can't start by it self and you have to do it manually in terminal so copy all the dotfiles outside the <code>.config</code> folder to your <code>$(HOME)</code> directory </li>
<li>Finally, combo press <code>Ctrl</code> + <code>Windows key</code> + <code>r</code> to reload <b>Awesomewm</b></li>
</ol>

##### If you don't want to go through all the step above, I have provided a script to automate all the process for you just a simple command
```
./install.sh
```