# Introduction

WSL is becoming more and more important in day to day development. For most of
embedded device the workflow have been complete the part of the work transfer
the files to Windows and then upload the system from there. However for some
projects, it will be so convenient if I can directly access the disk/ Serial
manager on WSL.

> [!Info] How to?
>
> USBIPD Tools are able to host this usb device sharing process.

# Installation

**Windows Side:**

```CMD
winget install usbipd
```

**WSL Side:**

```BASH
sudo apt update
sudo apt install linux-tools-generic hwdata
sudo update-alternatives --install /usr/local/bin/usbip usbip /usr/lib/linux-tools/*-generic/usbip 20
```

# Configuration

**Check USB Device on Windows Side**

~~~powershell
usbipd list
~~~

**Expected Output:**

~~~powershell
BUSID  VID:PID    DEVICE                                                        STATE
5-2    239a:8036  USB Serial Device (COM6), USB Mass Storage Device, USB In...  Not shared
~~~

**Identify BUSID and Attach to WSL Shell**

~~~powershell
# Bind the Device
usbipd bind --busid 5-2

# Attach the Device to wsl
# Double check the default wsl shell selected. Can potentially mount to the wrong shell
usbipd attach --wsl --busid 5-2
~~~

**wsl side**

~~~bash
# Check Mounting Disk Information
lsblk

# Expected Output
sdh      8:112  1     8M  1 disk 
└─sdh1   8:113  1     8M  1 part 
~~~

sdh1 is the disk of interests. Can check using command `sudo file -s /dev/sdh1`

Expect output: `/dev/sdh1: DOS/MBR boot sector, code offset 0xfe+2, OEM-ID "MSDOS5.0", sectors/cluster 2, FAT  1, root entries 512, sectors 16376 (volumes <=32 MB), Media descriptor 0xf8, sectors/FAT 32, sectors/track 63, heads 255, hidden sectors 1, serial number 0xc10ac0eb, unlabeled, FAT (1Y bit by descriptor)`

**Create and Mount the Disk to WSL:**

~~~bash
$ sudo mkdir -p /mnt/circuitpy

# Mount Device to /mnt
$ sudo mount -t vfat /dev/sdh1 /mnt/circuitpy -o uid=$(id -u),gid=$(id -g),umask=000
# Output Warning:
mount: /mnt/circuitpy: WARNING: source write-protected, mounted read-only.

# Unmount is needed
$ sudo umount /mnt/circuitpy
~~~

**Serial Device:**

~~~bash
sudo chmod 666 /dev/tty0
tio /dev/tty0
~~~