In this Raspberry Pi Samba tutorial, we will be showing you how you can share directories from your RPi using a Samba server.  
This way, you will be able to explore files in your RPi from your local OS file explorer.

# Copatibilities

:heavy_check_mark: Linux  
:heavy_check_mark: Windows  
:heavy_check_mark: MacOS

# Setting up Samba on your RPi

> Use a remote terminal via SSH to write command on the RPi (see [SSH tutorial](Remote-coding-via-SSH-(with-key)#test-the-connection-to-the-rpi-through-ssh)).  

1. Update all apt packages

    ```bash
    sudo apt-get update && sudo apt-get upgrade && sudo apt-get dist-upgrade
    ```

1. Install Samba packages

    ```bash
    sudo apt-get install samba samba-common-bin
    ```

    > If asked to activate `Winds`, accept

1. Backup the Samba config file.  
    The `smb.conf` configuration file is where you will store all your settings for your shares folders.  
    For security (an accident happened quickly), copy the config file with this command

    ```bash
    sudo cp /etc/samba/smb.conf /etc/samba/smb.conf_copy
    ```

1. Open the Samba config file with `nano`

    ```bash
    sudo nano /etc/samba/smb.conf
    ```

1. Modify the Samba config file  
    Within this file, modify the following parameters under the `[homes]` section

    ```config
    browseable = yes
    read only = no
    create mask = 0777
    directory mask = 0777
    ```

    Save and quit file (`CTRL` + `X` then `Y` followed by `ENTER`)

1. Add a user  
    Next, we need to set up a user for our Samba share on the RPi. Without it, we won’t be able to make a connection to the shared network drive.  
    We will be creating a Samba user called `pi` with the password set to `raspberry` (as default).  
    Run the following command then enter the password.

    ```bash
    sudo smbpasswd -a pi
    ```

1. Restart Samba

    ```bash
    sudo systemctl restart smbd
    ```

# Connect to the shared folder

## On Windows

1. Open `File Explorer`
1. Go in `This PC`
1. Under `Computer` tab, click `Map network drive`
1. Under `Folder` enter `\\raspberrypi\homes`
1. Select `Connect using different credentials`
1. Finish
1. Enter the network credentials created previously (`pi` and `raspberry`)
1. The new shared folder corresponding to the `home/pi` folder of the RPi must appear in File Explorer.
