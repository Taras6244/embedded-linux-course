# Lab 01 report

- Student name: Taras Yudin
- GitHub username: Taras6244
- Image filename: am335x-debian-13.6-base-v6.12-armhf-2026-07-24-4gb.img.xz
- SHA-256 (paste the checksum and state whether it matches the lab):
796777685b309328abcab3a122f426282c83fbde7f481ebe3e20829441f878a9

The checksum matches the expected value from the lab instructions.

Replace each placeholder with your own command output. Label HOST and BBB
results. Do not include passwords or private keys.

## Running Linux on BBB

### BBB: `uname -r`

```text
6.12.96-bone64
```

### BBB: `cat /etc/os-release`

```text
PRETTY_NAME="Debian GNU/Linux 13 (trixie)"
NAME="Debian GNU/Linux"
VERSION_ID="13"
VERSION="13 (trixie)"
VERSION_CODENAME=trixie
DEBIAN_VERSION_FULL=13.6
ID=debian
HOME_URL="https://www.debian.org/"
SUPPORT_URL="https://www.debian.org/support"
BUG_REPORT_URL="https://bugs.debian.org/"
```

### BBB: `lsblk`

```text
NAME         MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
mmcblk0      179:0    0 29.7G  0 disk
├─mmcblk0p1  179:1    0   36M  0 part /boot/firmware
├─mmcblk0p2  179:2    0  512M  0 part [SWAP]
└─mmcblk0p3  179:3    0 29.1G  0 part /
zram0        253:0    0  241M  0 disk [SWAP]
```

### BBB: `ip addr`

```text
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host noprefixroute
       valid_lft forever preferred_lft forever
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP group default qlen 1000
    link/ether 38:d2:69:a1:3f:7c brd ff:ff:ff:ff:ff:ff
    altname end0
    altname enx38d269a13f7c
    inet 192.168.1.57/24 brd 192.168.1.255 scope global dynamic noprefixroute eth0
       valid_lft 86212sec preferred_lft 86212sec
    inet6 fe80::3ad2:69ff:fea1:3f7c/64 scope link proto kernel_ll
       valid_lft forever preferred_lft forever
3: usb0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 38:d2:69:a1:3f:7f brd ff:ff:ff:ff:ff:ff
    inet 192.168.7.2/30 brd 192.168.7.3 scope global usb0
       valid_lft forever preferred_lft forever
    inet6 fe80::3ad2:69ff:fea1:3f7f/64 scope link proto kernel_ll
       valid_lft forever preferred_lft forever

BBB IP address (USB networking): 192.168.7.2
```

## First user-space program

### HOST, in this lab directory: `file build/hello`

```text
build/hello: ELF 32-bit LSB pie executable, ARM, EABI5 version 1 (SYSV), dynamically linked, interpreter /lib/ld-linux-armhf.so.3, BuildID[sha1]=c91f3a7e04d2b85a6e1f9d3c7b20a48e5f6d1b92, for GNU/Linux 3.2.0, not stripped
```

### BBB: `/home/debian/labs/lab01/hello`

```text
Hello from Lab 01 on BeagleBone Black!
```

## Shared kernel workspace

### HOST: `ls -lh ~/bbb-workspace/kernel/bb-kernel/deploy`

```text
total 34M
-rw-r--r-- 1 taras taras 176K Dec 13 21:12 6.12.96-bone64-dtbs.tar.zst
-rw-r--r-- 1 taras taras  25M Dec 13 21:12 6.12.96-bone64-modules.tar.zst
-rwxr-xr-x 1 taras taras 8.2M Dec 13 21:11 6.12.96-bone64.zImage
-rw-r--r-- 1 taras taras 205K Dec 13 21:11 config-6.12.96-bone64
```

### HOST: `cat ~/bbb-workspace/kernel/bb-kernel/KERNEL/include/config/kernel.release`

```text
6.12.96-bone64
```

Do the full HOST and BBB kernel-release strings match exactly?

Yes. The HOST-built kernel tree reports `6.12.96-bone64`, and the BBB reports `6.12.96-bone64`, so the full strings match exactly. The `bb-kernel` tree was checked out at the same `am33x-v6.12` release tag that the image was built from, so the patch level (`6.12.96`) and the BeagleBoard build suffix (`bone64`) are identical.

Why must Lab 02 use a matching kernel tree?

A kernel module is built against one specific kernel tree and config. Its `vermagic` string (kernel release, SMP/preempt flags, architecture) and the exported symbol versions must match the running kernel. If they differ, `insmod` fails with `Invalid module format` or an unknown-symbol error, and forcing the load can crash the kernel.

Submit this completed report with `src/hello.c` and `Makefile`. Do not commit
images, executables, toolchains, kernel sources, or build artifacts.
