#Xenomai 3.0.9 + ubuntu 18.04
## Reference website : 
[https://blog.csdn.net/weixin_41602564/article/details/105854499 ]

##Install the build-tools
sudo apt install build-essential kernel-package libncurses5-dev libelf-dev openssl libssl-dev libtool libltdl-dev git distcc xenomai-system-tools rt-tests libc-dev libc6-dev pkg-config ncurses-dev stress autoconf

(img)
## Get Linux kernel
wget https://www.kernel.org/pub/linux/kernel/v4.x/linux-4.9.90.tar.gz
tar xf linux-4.9.90.tar.gz

## Get Xenomai 3.0.5
wget https://xenomai.org/downloads/xenomai/stable/xenomai-3.0.9.tar.bz2
tar xf xenomai-3.0.9.tar.bz2

## Apply the Xenomai patch
Assume you are building a x86-64 kernel (64bits).
cd linux-4.9.90
wget https://xenomai.org/downloads/ipipe/v4.x/x86/ipipe-core-4.9.90-x86-6.patch
../xenomai-3.0.9/scripts/prepare-kernel.sh --arch=x86_64 --ipipe=ipipe-core-4.9.90-x86-6.patch

## Configure the kernel
Take the actual working config:
yes "" | make oldconfig
without GUI:
make menuconfig
Some guidelines to configure the linux kernel:(This is available for linux-4.9.xxx)
Recommended options:

* General setup
  --> Local version - append to kernel release: -xenomai-3.0.9
  --> Timers subsystem
      --> High Resolution Timer Support (Enable)
* Xenomai/cobalt
  --> Sizes and static limits
    --> Number of registry slots (512 --> 4096)
    --> Size of system heap (Kb) (512 --> 4096)
    --> Size of private heap (Kb) (64 --> 256)
    --> Size of shared heap (Kb) (64 --> 256)
    --> Maximum number of POSIX timers per process (128 --> 512)
  --> Drivers
	--> Real-time IPC drivers
		--> RTIPC protocol family(Enable)
	--> CAN drivers
		--> RT-Socket-CAN, CAN raw socket interface(Enable)
		--> Enable debug output(Enable)
		--> Vertial CAN bus driver(Enable, modules)
		--> Philips SJA1000 CAN controller(Enable, modules)
			--> Standard ISA controllers(Enable, modules)
			--> Memory mapped controllers(Enable, modules)
			--> PEAK PCI Card(Enable, modules)
			--> IXXAT PCI Card(Enable, modules)
    --> RTnet
        --> RTnet, TCP/IP socket interface (Enable)
            --> Drivers
                --> New intel(R) PRO/1000 PCIe (Enable)
                --> Realtek 8169 (Enable)
                --> Loopback (Enable)
        --> Add-Ons
            --> Real-Time Capturing Support (Enable)
* Power management and ACPI options
  --> CPU Frequency scaling
      --> CPU Frequency scaling (Disable)
  --> ACPI (Advanced Configuration and Power Interface) Support
      --> Processor (Disable)
  --> CPU Idle
      --> CPU idle PM support (Disable)
* Pocessor type and features
  --> Enable maximum number of SMP processors and NUMA nodes (Disable)
  // Ref : http://xenomai.org/pipermail/xenomai/2017-September/037718.html
  --> Processor family
      --> Core 2/newer Xeon (if "`cat /proc/cpuinfo | grep family`" returns 6, set as Generic otherwise)
  // Xenomai will issue a warning about CONFIG_MIGRATION, disable those in this order
  --> Transparent Hugepage Support (Disable)
  --> Allow for memory compaction (Disable)
  --> Contiguous Memory Allocation (Disable)
  --> Allow for memory compaction
    --> Page Migration (Disable)
* Device Drivers
  --> Staging drivers
      --> Unisys SPAR driver support
         --> Unisys visorbus driver (Disable)

## Build the real-time kernel
sudo CONCURRENCY_LEVEL=$(nproc) make-kpkg --rootcmd fakeroot --initrd kernel_image kernel_headers

cd ..
sudo dpkg -i linux-headers-4.9.90-xenomai-3.0.9_4.9.90-xenomai-3.0.9-10.00.Custom_amd64.deb linux-image-4.9.90-xenomai-3.0.9_4.9.90-xenomai-3.0.9-10.00.Custom_amd64.deb

## Allow non-root users
sudo addgroup xenomai --gid 1234
sudo addgroup root xenomai
sudo usermod -a -G xenomai $USER

## Configure GRUB and reboot
Editing the grub config:
sudo gedit /etc/default/grub

GRUB_DEFAULT="Advanced options for Ubuntu>Ubuntu, with Linux 4.9.90-xenomai-3.0.9"
#GRUB_DEFAULT=saved
#GRUB_SAVEDEFAULT=true
# Comment the following lines
#GRUB_HIDDEN_TIMEOUT=0
#GRUB_HIDDEN_TIMEOUT_QUIET=true
GRUB_TIMEOUT=5
GRUB_DISTRIBUTOR=`lsb_release -i -s 2> /dev/null || echo Debian`
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash xenomai.allowed_group=1234"
GRUB_CMDLINE_LINUX=""

If you have an Intel HD Graphics integrated GPU (any type) :
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash i915.enable_rc6=0 i915.enable_dc=0 noapic xenomai.allowed_group=1234"
# This removes powersavings from the graphics, that creates disturbing interruptions.

If you have an Intel Skylake (2015 processors), you need to add nosmap to fix the latency hang 
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash i915.enable_rc6=0 i915.enable_dc=0 xeno_nucleus.xenomai_gid=1234 nosmap"

Update grub and reboot
sudo update-grub
sudo reboot

## Installing Xenomai 3.0.5 User space libraries
First, make sure that you are running the cobalt kernel :
uname -a
# Should return Linux ${YOUR_NAME} 4.9.90-xenomai-3.0.9 #2 SMP Wed Sep 20 16:00:12 CEST 2017 x86_64 x86_64 x86_64 GNU/Linux
dmesg | grep Xenomai
# [    1.417024] [Xenomai] scheduling class idle registered.
# [    1.417025] [Xenomai] scheduling class rt registered.
# [    1.417045] [Xenomai] disabling automatic C1E state promotion on Intel processor
# [    1.417055] [Xenomai] SMI-enabled chipset found, but SMI workaround disabled
# [    1.417088] I-pipe: head domain Xenomai registered.
# [    1.417704] [Xenomai] allowing access to group 1234
# [    1.417726] [Xenomai] Cobalt v3.0.9 (Sisyphus's Boulder) [DEBUG]


cd xenomai-3.0.9
./configure --with-pic --with-core=cobalt --enable-smp --disable-tls --enable-dlopen-libs --disable-clock-monotonic-raw
make -j`nproc`
sudo make install
# --disable-clock-monotonic-raw : http://xenomai.org/pipermail/xenomai/2017-September/037695.html

Update your bashrc
echo '
### Xenomai
export XENOMAI_ROOT_DIR=/usr/xenomai
export XENOMAI_PATH=/usr/xenomai
export PATH=$PATH:$XENOMAI_PATH/bin:$XENOMAI_PATH/sbin
export PKG_CONFIG_PATH=$PKG_CONFIG_PATH:$XENOMAI_PATH/lib/pkgconfig
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$XENOMAI_PATH/lib
export OROCOS_TARGET=xenomai
' >> ~/.xenomai_rc

echo 'source ~/.xenomai_rc' >> ~/.bashrc
source ~/.bashrc

sudo chmod -R 777 /dev/rtdm/memdev-private
sudo chmod -R 777 /dev/rtdm/memdev-shared

If you have a problem that `sudo` does not recognize the SHARED LIBRARY PATH, type the following command. 
cd /etc/ld.so.conf.d/
echo '
### Multiarch support
/usr/xenomai/lib
' >> xenomai.conf
sudo ldconfig -v

## Test your installation
cd /usr/xenomai/bin
sudo ./latency

This loop will allow you to monitor a xenomai latency. Here’s the output for an i7 4Ghz :
== Sampling period: 100 us
== Test mode: periodic user-mode task
== All results in microseconds
warming up...
RTT|  00:00:01  (periodic user-mode task, 100 us period, priority 99)
RTH|----lat min|----lat avg|----lat max|-overrun|---msw|---lat best|--lat worst
RTD|      0.174|      0.464|      1.780|       0|     0|      0.174|      1.780
RTD|      0.088|      0.464|      1.357|       0|     0|      0.088|      1.780
RTD|      0.336|      0.464|      1.822|       0|     0|      0.088|      1.822
RTD|      0.342|      0.464|      1.360|       0|     0|      0.088|      1.822
RTD|      0.327|      0.462|      2.297|       0|     0|      0.088|      2.297
RTD|      0.347|      0.463|      1.313|       0|     0|      0.088|      2.297
RTD|      0.314|      0.464|      1.465|       0|     0|      0.088|      2.297
RTD|      0.190|      0.464|      1.311|       0|     0|      0.088|      2.297

## Fix negative latency issues
You need to be in root `sudo -s`, then you can set values to the latency calibration variable in nanoseconds:
$ echo 0 > /proc/xenomai/latency
# Now run the latency test

# If the minimum latency value is positive,
# then get the lowest value from the latency test (ex: 0.088 us)
# and write it to the calibration file ( here you have to write 88 ns) :
$ echo ${my_super_value_in_ns} > /proc/xenomai/latency

##Problem .1 (RTNet problem)
ps:
W: Possible missing firmware /lib/firmware/i915/kbl_guc_ver9_14.bin for module i915
W: Possible missing firmware /lib/firmware/i915/bxt_guc_ver8_7.bin for module i915

Go to the following website
https://git.kernel.org/pub/scm/linux/kernel/git/firmware/linux-firmware.git/tree/i915

Download the files to `${YOUR_DOWNLOAD_PATH}`
kbl_guc_ver9_14 
bxt_guc_ver8_7

Put them into /lib/firmware/i915
sudo cp ${YOUR_DOWNLOAD_PATH}/bxt_guc_ver8_7.bin /lib/firmware/i915/
sudo cp ${YOUR_DOWNLOAD_PATH}/kbl_guc_ver9_14.bin /lib/firmware/i915/
