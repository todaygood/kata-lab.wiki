# 准备环境，一个kvm虚拟机
使用Fedora28,研究新技术用社区版更为方便，并且研究新技术时要求服务器能上网，不能上网的话将会非常麻烦。

下载Fedora-Cloud-Base，因为默认的image是为了给cloud用的，因此virtual size 很小。
做实验需要修改大一些，更为方便。
```bash
qemu-imge resize Fedora-Cloud-Base-28-1.1.x86_64.qcow2 +96G 
```


## 打开host kvm nested

因为在这个虚拟机中跑kata, 而kata是一个轻量的kvm虚拟机，所以要求在该虚拟机中能跑kvm 

```bash
[root@cloud-host parameters]# cd /sys/module/kvm_intel/parameters
[root@cloud-host parameters]# cat nested 
Y
```
如果是N, 修改为Y 

```bash 

[root@cloud-host parameters] chmod a+w nested 
[root@cloud-host parameters] echo Y > nested
```
### 持久化

```bash 
[root@cloud-host /]# cd /etc/modprobe.d/
[root@cloud-host modprobe.d]# cat kvm.conf 
options kvm_intel nested=1
```


## 新建Kvm虚拟机Fedora28 

virt-manager 使用Fedora-Cloud-Base-28-1.1.x86_64.qcow2

```bash
[root@cloud-host /]# virsh list   |grep -i fedora
 215   Fedora28                       running
```

注意在cpu选项中，勾选copy host configuration,这样该虚拟机的cpuinfo就有"vmx" flag.

这里提一下,启动这个image,发现很慢，因为cloud-init的原因，

可以在host中进行修改
```bash 
guestmount -a Fedora-Cloud-Base-28-1.1.x86_64.qcow2 -i /mnt/image/
cd /mnt/image
touch etc/cloud-init/cloud-init.disabled
vim etc/ssh/sshd_config # Password改为yes 
```

再次启动就会发现，该虚拟机很快就启动好了。

# Install kata and docker 

```bash
cd /etc/yum.repos.d/
wget https://download.opensuse.org/repositories/home:/katacontainers:/release/Fedora_28/home:katacontainers:release.repo

dnf makecache
dnf install -y kata-runtime kata-proxy kata-shim qemu-lite

$ sudo dnf config-manager --add-repo https://download.docker.com/linux/fedora/docker-ce.repo
$ sudo dnf makecache
$ sudo dnf -y install docker-ce
```

# configure container runtime to kata 

```bash
$ sudo mkdir -p /etc/systemd/system/docker.service.d/
$ cat <<EOF | sudo tee /etc/systemd/system/docker.service.d/kata-containers.conf
[Service]
ExecStart=
ExecStart=/usr/bin/dockerd -D --add-runtime kata-runtime=/usr/bin/kata-runtime --default-runtime=kata-runtime
EOF
```

# run kata container 

```bash
[root@fedora28 ~]# systemctl daemon-reload
[root@fedora28 ~]# systemctl restart docker 
[root@fedora28 cloud]# docker info 
Containers: 1
 Running: 0
 Paused: 0
 Stopped: 1
Images: 1
Server Version: 18.03.1-ce
Storage Driver: overlay2
 Backing Filesystem: extfs
 Supports d_type: true
 Native Overlay Diff: true
Logging Driver: json-file
Cgroup Driver: cgroupfs
Plugins:
 Volume: local
 Network: bridge host macvlan null overlay
 Log: awslogs fluentd gcplogs gelf journald json-file logentries splunk syslog
Swarm: inactive
Runtimes: runc kata-runtime
Default Runtime: kata-runtime
Init Binary: docker-init
containerd version: 773c489c9c1b21a6d78b5c538cd395416ec50f88
runc version: bf1cf68 (expected: 4fc53a81fb7c994640722ac585fa9ca548971871)
init version: 949e6fa
Security Options:
 seccomp
  Profile: default
Kernel Version: 4.17.5-200.fc28.x86_64
Operating System: Fedora 28 (Cloud Edition)
OSType: linux
Architecture: x86_64
CPUs: 16
Total Memory: 9.755GiB
Name: fedora28
ID: HWED:UIBL:7HM4:PXSE:MVMT:VAEE:7JOB:FGXG:KHAX:5PHO:ACUD:DNXR
Docker Root Dir: /var/lib/docker
Debug Mode (client): false
Debug Mode (server): true
 File Descriptors: 19
 Goroutines: 33
 System Time: 2018-07-14T11:24:14.348243976Z
 EventsListeners: 0
Registry: https://index.docker.io/v1/
Labels:
Experimental: false
Insecure Registries:
 127.0.0.0/8
Live Restore Enabled: false
```
注意到"Default Runtime: kata-runtime" ，这说明docker的runtime已经从runc改为了kata-runtime.

```bash 
[root@fedora28 ~]# docker run -it busybox 
Unable to find image 'busybox:latest' locally
latest: Pulling from library/busybox
07a152489297: Pull complete 
Digest: sha256:141c253bc4c3fd0a201d32dc1f493bcf3fff003b6df416dea4f41046e0f37d47
Status: Downloaded newer image for busybox:latest
/ # ip r
default via 172.17.0.1 dev eth0 
172.17.0.0/16 dev eth0 scope link  src 172.17.0.2 
/ # 
/ # ps axu 
PID   USER     TIME  COMMAND
    1 root      0:00 sh
    6 root      0:00 ps axu
/ # 
```

## kata容器信息

```bash
[root@fedora28 ~]# ps aux |grep qemu 
root      1225  3.4  1.6 3048880 169600 ?      Sl   10:57   0:03 /usr/bin/qemu-lite-system-x86_64 -name sandbox-b1e4766dc
b75244b157549e69dcd855e4ee5c2e72b8139df8a63836bf8adefe2 -uuid b3ffdfe0-ac28-4e88-92bd-c982dbbe1a76 -machine pc,accel=kvm,kernel_irqchip,nvdimm -cpu host,pmu=off -qmp unix:/run/vc/sbs/b1e4766dcb75244b157549e69dcd855e4ee5c2e72b8139df8a63836bf8adefe2/qmp.sock,server,nowait -m 2048M,slots=2,maxmem=11013M -device pci-bridge,bus=pci.0,id=pci-bridge-0,chassis_nr=1,shpc=on,addr=2 -device virtio-serial-pci,disable-modern=true,id=serial0 -device virtconsole,chardev=charconsole0,id=console0 -chardev socket,id=charconsole0,path=/run/vc/sbs/b1e4766dcb75244b157549e69dcd855e4ee5c2e72b8139df8a63836bf8adefe2/console.sock,server,nowait -device nvdimm,id=nv0,memdev=mem0 -object memory-backend-file,id=mem0,mem-path=/usr/share/kata-containers/kata-containers-image_clearlinux_agent_7b458b1.img,size=536870912 -device virtio-scsi-pci,id=scsi0,disable-modern=true -device virtserialport,chardev=charch0,id=channel0,name=agent.channel.0 -chardev socket,id=charch0,path=/run/vc/sbs/b1e4766dcb75244b157549e69dcd855e4ee5c2e72b8139df8a63836bf8adefe2/kata.sock,server,nowait -device virtio-9p-pci,disable-modern=true,fsdev=extra-9p-kataShared,mount_tag=kataShared -fsdev local,id=extra-9p-kataShared,path=/run/kata-containers/shared/sandboxes/b1e4766dcb75244b157549e69dcd855e4ee5c2e72b8139df8a63836bf8adefe2,security_model=none -netdev tap,id=network-0,vhost=on,vhostfds=3:4:5:6:7:8:9:10,fds=11:12:13:14:15:16:17:18 -device driver=virtio-net-pci,netdev=network-0,mac=02:42:ac:11:00:02,disable-modern=true,mq=on,vectors=18 -rtc base=utc,driftfix=slew -global kvm-pit.lost_tick_policy=discard -vga none -no-user-config -nodefaults -nographic -daemonize -kernel /usr/share/kata-containers/vmlinuz-4.14.51.1-132.1.container -append tsc=reliable no_timer_check rcupdate.rcu_expedited=1 i8042.direct=1 i8042.dumbkbd=1 i8042.nopnp=1 i8042.noaux=1 noreplace-smp reboot=k console=hvc0 console=hvc1 iommu=off cryptomgr.notests net.ifnames=0 pci=lastbus=0 root=/dev/pmem0p1 rootflags=dax,data=ordered,errors=remount-ro rw rootfstype=ext4 quiet systemd.show_status=false panic=1 initcall_debug nr_cpus=16 ip=::::::b1e4766dcb75244b157549e69dcd855e4ee5c2e72b8139df8a63836bf8adefe2::off:: init=/usr/lib/systemd/systemd systemd.unit=kata-containers.target systemd.mask=systemd-networkd.service systemd.mask=systemd-networkd.socket -smp 1,cores=1,threads=1,sockets=1,maxcpus=16
```

# 查看kata容器的kernel
```bash
[root@fedora28 kata-containers]# docker run -it busybox
/ # 
/ # uname -a 
Linux 89fec7905261 4.14.51-132.1.container #1 SMP Tue Jul 3 17:26:26 UTC 2018 x86_64 GNU/Linux
```
前面说过，kata容器是一个kvm虚拟机，其内核版本跟host的内核应该是不一样的，我们来确认一下：

```bash
[root@fedora28 ~]# uname -a 
Linux fedora28 4.17.5-200.fc28.x86_64 #1 SMP Tue Jul 10 13:39:04 UTC 2018 x86_64 x86_64 x86_64 GNU/Linux
```


注意我们下载的image是一个docker image,而运行的时候是一个虚拟机，我们知道docker image是不包含kernel的
所以这个kvm虚拟机是借助外部的kernel和initrd文件启动的。

```bash
[root@fedora28 kata-containers]# cd /usr/share/kata-containers/
[root@fedora28 kata-containers]# ls -alh 
total 550M
drwxr-xr-x.  2 root root 4.0K Jul 14 10:38 .
drwxr-xr-x. 77 root root 4.0K Jul 14 10:46 ..
-rwxr-xr-x.  1 root root 512M Jul  2 20:30 kata-containers-image_clearlinux_agent_7b458b1.img
lrwxrwxrwx.  1 root root   77 Jul  2 20:57 kata-containers.img -> /usr/share/kata-containers/kata-containers-image_clearl
inux_agent_7b458b1.img-rwxr-xr-x.  1 root root 8.7M Jul  2 20:29 kata-containers-initrd_alpine_agent_7b458b1.initrd
lrwxrwxrwx.  1 root root   77 Jul  2 20:57 kata-containers-initrd.img -> /usr/share/kata-containers/kata-containers-initr
d_alpine_agent_7b458b1.initrd-rwxr-xr-x.  1 root root  25M Jul  3 17:26 vmlinux-4.14.51.1-132.1.container
lrwxrwxrwx.  1 root root   33 Jul  3 17:26 vmlinux.container -> vmlinux-4.14.51.1-132.1.container
-rwxr-xr-x.  1 root root 4.9M Jul  3 17:26 vmlinuz-4.14.51.1-132.1.container
lrwxrwxrwx.  1 root root   33 Jul  3 17:26 vmlinuz.container -> vmlinuz-4.14.51.1-132.1.container
[root@fedora28 kata-containers]# 
```

 

# Ref 
https://github.com/kata-containers/documentation/blob/master/install/docker/fedora-docker-install.md


