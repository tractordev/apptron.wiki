This assumes your main workstation is Mac using VS Code, but should work using Windows or Linux as your main as well. It uses VS Code Remote Development so you can use VS Code on your main as if you were using VS Code on each platform. This includes files and terminal, but no visual GUI. If you're running other platforms in VMs on your main, you can use that for visual feedback, otherwise at the bottom there's info on using VNC.

First, set up your machines. For reference, my main is a macOS Catalina laptop, then I have a Windows 10 workstation, and an Ubuntu 18 LTS laptop. Using VMs or not, make sure they are network accessible from your main. 

Install [VS Code](https://code.visualstudio.com/download) on each. Also install the "Remote Development" extension by Microsoft from the extension browser in VS Code. This installs several Remote extensions, but the one we need if you have to pick one is the "Remote - SSH" extension. You'll also want to install [git](https://git-scm.com/downloads) and [Go](https://go.dev/dl/), which should be as straightforward as VS Code. However, you also need to install and set up OpenSSH server, which is slightly more involved. See next section.

On Windows, you also want to install [tdm-gcc](https://jmeubank.github.io/tdm-gcc/), a Windows friendly gcc compiler for building cgo programs. You want gcc on Linux as well, but it will come with the Linux specific dependency gtk-webkit2 (`libwebkit2gtk-4.0-dev` on Ubuntu apt).

## [Installing SSH on Windows](https://docs.microsoft.com/en-us/windows-server/administration/openssh/openssh_install_firstuse)

It's easiest using PowerShell. Here is how you can see if it's installed and online:
```
Get-WindowsCapability -Online | Where-Object Name -like 'OpenSSH*'
```
Install OpenSSH server with:
```
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
```
Make sure the service is started:
```
Start-Service sshd
```
By default, you should be able to connect using your Windows username and password. If you don't know what your username is on Windows, like me, you can get it in Powershell:
```
[System.Security.Principal.WindowsIdentity]::GetCurrent().Name
```
Make sure you can connect from command-line SSH on your main. If you run into authentication problems because you're not using a regular user account or something, you'll have to configure SSH on Windows. It's more or less standard sshd_config. [Here is more info](https://docs.microsoft.com/en-us/windows-server/administration/openssh/openssh_server_configuration)

## Installing SSH on Linux
Much more straightforward for non-Windows users. On Ubuntu you can:
```
sudo apt-get install openssh-server
```
Then make sure its started with:
```
sudo systemctl start ssh
```
Make sure you can connect from command-line SSH from your main. 

## Connecting with VS Code
At this point, and you don't even need VS Code running on the other machines, you should be able to add them as remote targets in VS Code on main. There's a Remote Explorer activity tab with a dropdown. Pick "SSH Targets". Now you can add the targets in user@ip form, then Connect to Host in New Window. 

Moment of truth, it should open a new window and try to connect. If you were able to connect via SSH already, this should be fine. It will prompt for the password, then you're in. To prove it, open a New Terminal in this window and see that it's not your local shell.

## VNC on Windows
If not using a VM, you'll need visual feedback when building and running GUI apps. I recommend using VNC so its the same across Windows and Linux. Plus, Home Edition of Windows doesn't come with Remote Desktop, but if you have Pro and prefer that go for it. Otherwise I recommend [TightVNC](https://www.tightvnc.com/download.php). It runs in the system tray and is configured with its own password.

## VNC on Ubuntu
There are a number of options here, and I usually recommend TigerVNC (`tigervnc-standalone-server`). However! Most VNC servers will want to create their own desktop session for you, which means you have to figure out how to get them to startup with the right desktop. Out of the box, I would get an empty X11 desktop. So I prefer a [special executable](https://tigervnc.org/doc/x0vncserver.html) that seems to be in a different package called `x0vnc4server` specifically made to connect to an existing X display, like the one you log into when you start the machine.
```
sudo apt install x0vnc4server
```
To configure a password that will be stored in `~/.vnc/passwd`:
```
vncpasswd
```
This prompts a password and asks if you want a "view-only" password (no). Now you can run `x0vncserver`, but you need to explicitly give the full path to the password file:
```
x0vncserver -PasswordFile=/home/whatever/.vnc/passwd
```

## Using VNC from Mac
There is a built-in VNC viewer on macOS. From Finder, click the `Go` menu then `Connect to Server...` and put in the machine IP prefixed with `vnc://`. Unless configured otherwise, you shouldn't need a port (VNC is usually 5900).

## Using VNC from VS Code
For a Linux Remote VS Code workspace, if you install the extension called "vnc-extension", you can keep a VNC viewer in a tab in VS Code. Unfortunately, this doesn't work on Windows, which is annoying because Windows needs this the most given you can't launch a GUI application from the VS Code terminal.