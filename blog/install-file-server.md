---
layout: default
title: "Install and configure a File Server on Ubuntu"
---

# Install and configure a File Server on Ubuntu

Samba enables file and print sharing between Linux and Windows systems over the network using the SMB/CIFS protocol.

This guide explains how to install Samba on Ubuntu and configure public, private, and group-based shared folders.

First, update your package lists and install the Samba package:

```bash
sudo apt update
sudo apt install samba -y
```

## Configure a Public Share

Open the Samba configuration file in the `nano` text editor:

```bash
sudo nano /etc/samba/smb.conf
```

Add the following section at the end of the file to create a public share that anyone on the network can read from and write to without authentication:

```ini
[public]
   path = /srv/samba/public
   browsable = yes
   guest ok = yes
   read only = no
   create mask = 0666
   directory mask = 0777
```

- `path`: The directory on the server to share.
- `browsable`: Makes the share visible when browsing the server.
- `guest ok`: Allows anonymous access without a password.
- `read only`: Setting this to `no` allows users to create and modify files.
- `create mask` / `directory mask`: Sets the permissions for newly created files and directories.

After making changes, save the file by pressing Ctrl + O, then press Enter, and exit nano by pressing Ctrl + X.

Test the Samba configuration file for syntax errors:

```bash
sudo testparm -s
```

Create the shared directory and set its ownership and permissions so guest users can access it:

```bash
sudo mkdir -p /srv/samba/public
sudo chown -R nobody:nogroup /srv/samba/public
sudo chmod -R 777 /srv/samba/public
```

Restart the Samba service to apply the changes and verify that it is running:

```bash
sudo systemctl restart smbd.service
sudo systemctl status smbd.service
```

## Configure a Private Share

To create a share that requires user authentication, edit the Samba configuration file again:

```bash
sudo nano /etc/samba/smb.conf
```

Add the following section at the end of the file:

```ini
[private]
   path = /srv/samba/private
   browsable = yes
   read only = no
   create mask = 0640
   directory mask = 0750
```

Because `guest ok` is omitted (it defaults to `no`), users must authenticate with a valid Samba account to access this share. Save and exit the file, then check your configuration:

```bash
sudo testparm -s
```

Create the private directory, add a Linux user account named `user1`, and set ownership of the directory:

```bash
sudo mkdir -p /srv/samba/private
sudo adduser user1
sudo chown -R user1:user1 /srv/samba/private
```

Add `user1` to the Samba password database and set a Samba password when prompted:

```bash
sudo smbpasswd -a user1
```

> **Note:** To restrict this share strictly to `user1`, you can also add `valid users = user1` under `[private]` and run `sudo chmod -R 750 /srv/samba/private`.

Restart the Samba service and check its status:

```bash
sudo systemctl restart smbd.service
sudo systemctl status smbd.service
```

## Configure a Group Share

To share a folder with a specific group of users, open the Samba configuration file:

```bash
sudo nano /etc/samba/smb.conf
```

Add the following section at the end of the file:

```ini
[shared]
   path = /srv/samba/shared
   browsable = yes
   read only = no
   create mask = 0660
   directory mask = 2770
   valid users = @smbusers
   force group = smbusers
```

- `valid users = @smbusers`: Restricts access to members of the `smbusers` group.
- `force group = smbusers`: Ensures all new files and folders are owned by the `smbusers` group.
- `directory mask = 2770`: Grants full access to the owner and group, blocks others, and sets the `setgid` bit (`2`) so new items inherit the directory's group.

Save and exit the file, then validate the configuration:

```bash
sudo testparm -s
```

Create the `smbusers` group, create a second user (`user2`), and set a Samba password for `user2`:

```bash
sudo addgroup smbusers
sudo adduser user2
sudo smbpasswd -a user2
```

Add both `user1` and `user2` to the `smbusers` group:

```bash
sudo usermod -aG smbusers user1
sudo usermod -aG smbusers user2
```

Create the shared directory and configure its group ownership and permissions:

```bash
sudo mkdir -p /srv/samba/shared
sudo chown -R :smbusers /srv/samba/shared
sudo chmod -R 2770 /srv/samba/shared
```

Finally, restart the Samba service to apply the changes:

```bash
sudo systemctl restart smbd.service
```

## Access the Shares

Replace `<SERVER_IP>` with your Samba server's IP address or hostname.

### From Windows

Press **Win + R**, enter the share path, and press **Enter**:

- Public: `\\<SERVER_IP>\public`
- Private: `\\<SERVER_IP>\private`
- Shared: `\\<SERVER_IP>\shared`

When prompted for credentials on the `private` or `shared` shares, enter the Samba username (`user1` or `user2`) and the password you configured with `smbpasswd -a`.

> **Note:** On Windows 10/11, guest access to `\\<SERVER_IP>\public` may be blocked by default unless insecure guest logons are enabled.

### From Linux

Open the file manager, choose Other Locations / Connect to Server, and enter:

- `smb://<SERVER_IP>/public`
- `smb://<SERVER_IP>/private`
- `smb://<SERVER_IP>/shared`

Your Samba server is now configured and ready to share files across both Linux and Windows clients.
