We could code directly on the RPi remotely using VNC, but streaming the display requires a lot of resources from the RPi. In addition, the quality of the display is poorer and there is a latency time when using VNC. And it would be more friendly to code directly on our main machine, as we're used to.  
To achieve this, we can code remotely using an SSH tunnel.  
The source code will be on the RPi, the code will be executed on the RPi, but everything will be managed and coded from the main computer. It will also be possible to debug the code remotely.  
![Remote SSH architecture](https://code.visualstudio.com/assets/docs/remote/ssh/architecture-ssh.png)

> **Note :**  
> Remote coding does not allow to execute a graphical interface. So if you want to display, for example, the stream of the camera, you will have to go through VNC.

# Installation

1. Install an [OpenSSH compatible SSH client](https://code.visualstudio.com/docs/remote/troubleshooting#_installing-a-supported-ssh-client) (PuTTY is not supported).
1. Install [Visual Studio Code](https://code.visualstudio.com).
1. Install the "Remote - SSH" VS Code extension.

> <a class="tutorial-install-extension-btn" href="vscode:extension/ms-vscode-remote.remote-ssh">Install the Remote - SSH extension</a>

# Connect to the RPi terminal through SSH  

1. You must be connected to the RPi by WiFi or Ethernet.  
1. Open a terminal in your local OS  
1. Type `ssh pi@raspberrypi.local` (`ssh {RPi username}@{RPi adrress}`)  
1. Enter the RPi pi user password (default: `raspberry`)
1. If the connection was successful, you should be able to write bash commands to the RPi from your local OS.

It's not very practical to use the RPi, code and transfert file only via bash command.
That's why we going to use remote coding with VS Code (this article) and share folder with Samba
