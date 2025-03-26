# Installing WSL to a Drive other than C:

https://superuser.com/a/1818070

# Installing SSH Daemon

1. First, install the SSH server in your WSL distribution:
```bash
sudo apt update
sudo apt install openssh-server
```

2. Create/edit the SSH config file:
```bash
sudo nano /etc/ssh/sshd_config
```

Make sure these lines are set:
```
Port 2222  # Use a different port than 22 to avoid conflicts with Windows
PasswordAuthentication yes
```

3. Start the SSH service:
```bash
sudo service ssh start
```

4. Get your WSL IP address:
```bash
ip addr show eth0
```
Look for the inet address like 172.x.x.x

5. From another machine, you can now connect using:
```bash
ssh username@wsl-ip-address -p 2222
```

To make the SSH service start automatically when WSL launches, add this to your ~/.bashrc:
```bash
sudo service ssh start
```

Would you like me to explain any of these steps in more detail?

# Network Connectivity Issues

... can be due to name server issues.

    sudo vi /etc/resolv.conf

and then comment out the old server and just use 

    nameserver 8.8.8.8

Shell script to do this:

    sudo rm /etc/resolv.conf
    echo "nameserver 8.8.8.8" | sudo tee /etc/resolv.conf