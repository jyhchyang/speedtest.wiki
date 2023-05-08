Welcome to the speedtest wiki!

# Setup Speedtest server using Alpine Linux VM

1. Create a VM on VirtualBox. Choose Linux as its type, Linux 64-bit as its version.
> * Name: Speedtest
> * ISO Image: select the ISO which you have downloaded in Step 1.
> * Type: Linux
> * Version: Other Linux (64-bit)
> * CPU: 1
> * Memory: 2048 MB 
> * Virtual Disk: 20 GB
> * Network
> > Adapter 1 = Enable, Bridge

2.
## Install Docker on Alpine

1. Open the APK repository configuration file:
```
$ su
# vi /etc/apk/repositories
```

2. Add the following line:
```
http://dl-cdn.alpinelinux.org/alpine/latest-stable/community
```

3. To install Docker on Alpine Linux, run `apk add --update docker openrc`.

4. To start the Docker daemon at boot, run `rc-update add docker boot`.

5. To start the Docker daemon manually, run `service docker start`.

6. Execute `service docker status` to ensure the status is running.

7. Add 'docker-compose' in the 'Community' repository:
```
apk add docker-compose
```
## Install Virtualbox Guest Addition for shared folder

1. Create a mount point
```
# mkdir -p /mnt/outside
```
2. Install the linux-virt package
```
# apk add linux-virt
```

3. Reboot the VM
```
# reboot
```
4. Add vboxsf module to the kernel
```
# modprobe -a vboxsf 
```

5. Mount the `vbox_shared` folder created from Virtualbox GUI
```
# mount -t vboxsf vbox_shared /mnt/outside
```

6. To set up a permanent share, enable vboxsf module and mount at startup. 
```
echo vboxsf > /etc/modules-load.d/vboxsf.conf
rc-update add local default
mkdir /mnt/outside
echo mount -t vboxsf vbox_shared /mnt/outside > /etc/local.d/outside.start
chmod +x /etc/local.d/outside.start
```

## Install rsyslog to forward log to remote host

1. Run the following commands
```
cd /etc/apk/keys
wget http://alpine.adiscon.com/rsyslog@lists.adiscon.com-5a55e598.rsa.pub
echo 'http://alpine.adiscon.com/3.7/stable' >> /etc/apk/repositories
apk update
apk add rsyslog
```

2. Edit `/etc/rsyslog.conf` to uncomment the remote syslog forwarding

3. Restart the rsyslog service by run the command `# service rsyslog restart`