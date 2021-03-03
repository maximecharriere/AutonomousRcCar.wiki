We could code directly on the RPi remotely using VNC, but streaming the display requires a lot of resources from the RPi. In addition, the quality of the display is poorer and there is a latency time when using VNC. And it would be more friendly to code directly on our main machine, as we're used to.  
To achieve this, we can code remotely using an SSH tunnel.  
The source code will be on the RPi, the code will be executed on the RPi, but everything will be managed and coded from the main computer. It will also be possible to debug the code remotely.  
![Remote SSH architecture](https://code.visualstudio.com/assets/docs/remote/ssh/architecture-ssh.png)

> **Note :**  
> Remote coding does not allow to execute a graphical interface. So if you want to display, for example, the stream of the camera, you will have to go through VNC.

# Copatibilities

:heavy_check_mark: Linux  
:heavy_check_mark: Windows  
:heavy_check_mark: MacOS

# Installation  

On your local system  

1. Install an [OpenSSH compatible SSH client](https://code.visualstudio.com/docs/remote/troubleshooting#_installing-a-supported-ssh-client) (PuTTY is not supported).
1. Install [Visual Studio Code](https://code.visualstudio.com).
1. Install the ["Remote - SSH"](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-ssh) VS Code extension.

# Test the connection to the RPi through SSH  

1. You must be connected to the RPi by WiFi or Ethernet.  
1. Open a terminal in your local OS  
1. Type `ssh pi@raspberrypi.local`
1. Enter the RPi pi user password (default: `raspberry`)
1. If the connection was successful, you should be able to write bash commands to the RPi from your local OS.

It's not very practical to use the RPi, code and transfert file only via bash command.
That's why we going to use remote coding with VS Code (this article) and [share folder with Samba](../Share-folder-with-Samba).

# Authentication key  

It is not practical to enter the username and password of the RPi every time you use it.
With an authentication key, your local machine and the RPi will trust each other.  

## On your local system

Create a ssh key

1. In a terminal, write `ssh-keygen`
1. Save key in `../<USERNAME>/.ssh/id_rsa.pub`
1. Don't enter passphrase (otherwise you will have to enter it every time you want to use the RPi)
1. Copy the content of the `id_rsa.pub` file

## On the RPi

Use the remote terminal previously configured to write command on the RPi.

1. create a .ssh folder in `/home/pi`

    ```bash
    cd /home/pi
    mkdir .ssh
    cd .ssh
    ```

1. Open a text editor with `nano` command
1. Past the previous copied key
1. Save file as `authorized_keys` in `.ssh` folder and exit (`CTRL` + `X` followed by `Y`, enter filename then `ENTER`)

# Code remotly with VS Code

1. Open VS Code
1. Run `Remote-SSH: Connect to Host…` from the Command Palette (CTRL+SHift+P)
1. Add a host
1. Enter `ssh pi@raspberrypi.local`
1. Save config in `../<USERNAME>/.ssh/config`
1. Connect to host and select `linux` OS
1. After you see that the connection is established just choose `Open file...` or `Open folder...` to open your development directory on the raspberry.

You can now use VS Code as if you were in local. Explore files, code, compile, debug, etc.
