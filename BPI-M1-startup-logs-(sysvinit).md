```
U-Boot SPL 2018.09-gf88b6fa (Apr 08 2019 - 05:35:29 +0000)
DRAM: 1024 MiB
CPU: 912000000Hz, AXI/AHB/APB: 3/2/2
Trying to boot from MMC1


U-Boot 2018.09-gf88b6fa (Apr 08 2019 - 05:35:29 +0000) Allwinner Technology

CPU:   Allwinner A20 (SUN7I)
Model: LeMaker Banana Pi
I2C:   ready
DRAM:  1 GiB
MMC:   SUNXI SD/MMC: 0
Loading Environment from FAT... *** Warning - bad CRC, using default environment

Setting up a 720x576i composite-pal console (overscan 32x20)
In:    serial
Out:   vga
Err:   vga
SCSI:  SATA link 0 timeout.
AHCI 0001.0100 32 slots 1 ports 3 Gbps 0x1 impl SATA mode
flags: ncq stag pm led clo only pmp pio slum part ccc apst 

Net:   eth0: ethernet@01c50000
starting USB...
USB0:   USB EHCI 1.00
USB1:   USB OHCI 1.0
USB2:   USB EHCI 1.00
USB3:   USB OHCI 1.0
scanning bus 0 for devices... 1 USB Device(s) found
scanning bus 2 for devices... 1 USB Device(s) found
       scanning usb for storage devices... 0 Storage Device(s) found
Hit any key to stop autoboot:  2  1  0 
switch to partitions #0, OK
mmc0 is current device
Scanning mmc 0:1...
Found U-Boot script /boot.scr
714 bytes read in 2 ms (348.6 KiB/s)
## Executing script at 43100000
26878 bytes read in 4 ms (6.4 MiB/s)
** Unable to read file zImage **
** Unable to read file boot/zImage **
3995416 bytes read in 219 ms (17.4 MiB/s)
## Booting kernel from Legacy Image at 42000000 ...
   Image Name:   Linux-4.16.13
   Image Type:   ARM Linux Kernel Image (uncompressed)
   Data Size:    3995352 Bytes = 3.8 MiB
   Load Address: 40008000
   Entry Point:  40008000
   Verifying Checksum ... OK
## Flattened Device Tree blob at 43000000
   Booting using the fdt blob at 0x43000000
EHCI failed to shut down host controller.
EHCI failed to shut down host controller.
   Loading Kernel Image ... OK
   Loading Device Tree to 49ff6000, end 49fff8fd ... OK

Starting kernel ...

[    0.000000] Booting Linux on physical CPU 0x0
[    0.000000] Linux version 4.16.13 (oe-user@oe-host) (gcc version 8.2.0 (GCC)) #1 SMP Mon Apr 8 04:08:50 UTC 2019
[    0.000000] CPU: ARMv7 Processor [410fc074] revision 4 (ARMv7), cr=10c5387d
[    0.000000] CPU: div instructions available: patching division code
[    0.000000] CPU: PIPT / VIPT nonaliasing data cache, VIPT aliasing instruction cache
[    0.000000] OF: fdt: Machine model: LeMaker Banana Pi
[    0.000000] Memory policy: Data cache writealloc
[    0.000000] psci: probing for conduit method from DT.
[    0.000000] psci: Using PSCI v0.1 Function IDs from DT
[    0.000000] random: get_random_bytes called from start_kernel+0xa0/0x3f4 with crng_init=0
[    0.000000] percpu: Embedded 16 pages/cpu @(ptrval) s34508 r8192 d22836 u65536
[    0.000000] Built 1 zonelists, mobility grouping on.  Total pages: 260202
[    0.000000] Kernel command line: console=ttyS0,115200 console=tty1 root=/dev/mmcblk0p2 rootwait panic=10
[    0.000000] Dentry cache hash table entries: 131072 (order: 7, 524288 bytes)
[    0.000000] Inode-cache hash table entries: 65536 (order: 6, 262144 bytes)
[    0.000000] Memory: 1027836K/1046952K available (6144K kernel code, 404K rwdata, 1352K rodata, 1024K init, 262K bss, 19116K reserved, 0K cma-reserved, 260520K highmem)
[    0.000000] Virtual kernel memory layout:
[    0.000000]     vector  : 0xffff0000 - 0xffff1000   (   4 kB)
[    0.000000]     fixmap  : 0xffc00000 - 0xfff00000   (3072 kB)
[    0.000000]     vmalloc : 0xf0800000 - 0xff800000   ( 240 MB)
[    0.000000]     lowmem  : 0xc0000000 - 0xf0000000   ( 768 MB)
[    0.000000]     pkmap   : 0xbfe00000 - 0xc0000000   (   2 MB)
[    0.000000]     modules : 0xbf000000 - 0xbfe00000   (  14 MB)
[    0.000000]       .text : 0x(ptrval) - 0x(ptrval)   (7136 kB)
[    0.000000]       .init : 0x(ptrval) - 0x(ptrval)   (1024 kB)
[    0.000000]       .data : 0x(ptrval) - 0x(ptrval)   ( 405 kB)
[    0.000000]        .bss : 0x(ptrval) - 0x(ptrval)   ( 263 kB)
[    0.000000] SLUB: HWalign=64, Order=0-3, MinObjects=0, CPUs=2, Nodes=1
[    0.000000] Hierarchical RCU implementation.
[    0.000000] 	RCU restricting CPUs from NR_CPUS=8 to nr_cpu_ids=2.
[    0.000000] RCU: Adjusting geometry for rcu_fanout_leaf=16, nr_cpu_ids=2
[    0.000000] NR_IRQS: 16, nr_irqs: 16, preallocated irqs: 16
[    0.000000] GIC: Using split EOI/Deactivate mode
[    0.000000] arch_timer: cp15 timer(s) running at 24.00MHz (phys).
[    0.000000] clocksource: arch_sys_counter: mask: 0xffffffffffffff max_cycles: 0x588fe9dc0, max_idle_ns: 440795202592 ns
[    0.000009] sched_clock: 56 bits at 24MHz, resolution 41ns, wraps every 4398046511097ns
[    0.000022] Switching to timer-based delay loop, resolution 41ns
[    0.000331] clocksource: timer: mask: 0xffffffff max_cycles: 0xffffffff, max_idle_ns: 79635851949 ns
[    0.000555] clocksource: hstimer: mask: 0xffffffff max_cycles: 0xffffffff, max_idle_ns: 6370868154 ns
[    0.000796] Console: colour dummy device 80x30
[    0.001209] console [tty1] enabled
[    0.001252] Calibrating delay loop (skipped), value calculated using timer frequency.. 48.00 BogoMIPS (lpj=240000)
[    0.001283] pid_max: default: 32768 minimum: 301
[    0.001454] Mount-cache hash table entries: 2048 (order: 1, 8192 bytes)
[    0.001483] Mountpoint-cache hash table entries: 2048 (order: 1, 8192 bytes)
[    0.002189] CPU: Testing write buffer coherency: ok
[    0.002617] /cpus/cpu@0 missing clock-frequency property
[    0.002650] /cpus/cpu@1 missing clock-frequency property
[    0.002673] CPU0: thread -1, cpu 0, socket 0, mpidr 80000000
[    0.003112] Setting up static identity map for 0x40100000 - 0x40100060
[    0.003280] Hierarchical SRCU implementation.
[    0.003824] smp: Bringing up secondary CPUs ...
[    0.014550] CPU1: thread -1, cpu 1, socket 0, mpidr 80000001
[    0.014684] smp: Brought up 1 node, 2 CPUs
[    0.014724] SMP: Total of 2 processors activated (96.00 BogoMIPS).
[    0.014739] CPU: All CPU(s) started in HYP mode.
[    0.014752] CPU: Virtualization extensions available.
[    0.015738] devtmpfs: initialized
[    0.021662] VFP support v0.3: implementor 41 architecture 2 part 30 variant 7 rev 4
[    0.021991] clocksource: jiffies: mask: 0xffffffff max_cycles: 0xffffffff, max_idle_ns: 19112604462750000 ns
[    0.022035] futex hash table entries: 512 (order: 3, 32768 bytes)
[    0.022211] pinctrl core: initialized pinctrl subsystem
[    0.023087] NET: Registered protocol family 16
[    0.023448] DMA: preallocated 256 KiB pool for atomic coherent allocations
[    0.024611] cpuidle: using governor menu
[    0.024841] hw-breakpoint: found 5 (+1 reserved) breakpoint and 4 watchpoint registers.
[    0.024870] hw-breakpoint: maximum watchpoint size is 8 bytes.
[    0.038339] cryptd: max_cpu_qlen set to 1000
[    0.039849] reg-fixed-voltage gmac-3v3: could not find pctldev for node /soc@1c00000/pinctrl@1c20800/gmac_power_pin@0, deferring probe
[    0.040349] SCSI subsystem initialized
[    0.040819] usbcore: registered new interface driver usbfs
[    0.040901] usbcore: registered new interface driver hub
[    0.040978] usbcore: registered new device driver usb
[    0.041086] pps_core: LinuxPPS API ver. 1 registered
[    0.041103] pps_core: Software ver. 5.3.6 - Copyright 2005-2007 Rodolfo Giometti <giometti@linux.it>
[    0.041138] PTP clock support registered
[    0.042237] clocksource: Switched to clocksource arch_sys_counter
[    0.043117] simple-framebuffer 7fe79000.framebuffer: framebuffer at 0x7fe79000, 0x178e00 bytes, mapped to 0x(ptrval)
[    0.043160] simple-framebuffer 7fe79000.framebuffer: format=x8r8g8b8, mode=656x536x32, linelength=2880
[    0.049898] Console: switching to colour frame buffer device 82x33
[    0.056190] simple-framebuffer 7fe79000.framebuffer: fb0: simplefb registered!
[    0.064438] NET: Registered protocol family 2
[    0.065297] tcp_listen_portaddr_hash hash table entries: 512 (order: 0, 6144 bytes)
[    0.074511] TCP established hash table entries: 8192 (order: 3, 32768 bytes)
[    0.079222] TCP bind hash table entries: 8192 (order: 4, 65536 bytes)
[    0.083953] TCP: Hash tables configured (established 8192 bind 8192)
[    0.088640] UDP hash table entries: 512 (order: 2, 16384 bytes)
[    0.093261] UDP-Lite hash table entries: 512 (order: 2, 16384 bytes)
[    0.098024] NET: Registered protocol family 1
[    0.103368] RPC: Registered named UNIX socket transport module.
[    0.107924] RPC: Registered udp transport module.
[    0.112407] RPC: Registered tcp transport module.
[    0.116708] RPC: Registered tcp NFSv4.1 backchannel transport module.
[    0.121625] hw perfevents: no interrupt-affinity property for /pmu, guessing.
[    0.126345] hw perfevents: enabled with armv7_cortex_a7 PMU driver, 5 counters available
[    0.137221] Initialise system trusted keyrings
[    0.141669] workingset: timestamp_bits=30 max_order=18 bucket_order=0
[    0.152838] NFS: Registering the id_resolver key type
[    0.157191] Key type id_resolver registered
[    0.161497] Key type id_legacy registered
[    0.167535] Key type asymmetric registered
[    0.171847] Asymmetric key parser 'x509' registered
[    0.176234] bounce: pool size: 64 pages
[    0.180501] Block layer SCSI generic (bsg) driver version 0.4 loaded (major 249)
[    0.188990] io scheduler noop registered
[    0.193209] io scheduler deadline registered
[    0.197551] io scheduler cfq registered (default)
[    0.201547] io scheduler mq-deadline registered
[    0.205441] io scheduler kyber registered
[    0.210038] sun4i-usb-phy 1c13400.phy: could not find pctldev for node /soc@1c00000/pinctrl@1c20800/usb0_id_detect_pin@0, deferring probe
[    0.221066] sun4i-pinctrl 1c20800.pinctrl: initialized sunXi PIO driver
[    0.282944] Serial: 8250/16550 driver, 8 ports, IRQ sharing disabled
[    0.289653] console [ttyS0] disabled
[    0.313637] 1c28000.serial: ttyS0 at MMIO 0x1c28000 (irq = 47, base_baud = 1500000) is a U6_16550A
[    1.023101] console [ttyS0] enabled
[    1.053521] 1c28c00.serial: ttyS1 at MMIO 0x1c28c00 (irq = 48, base_baud = 1500000) is a U6_16550A
[    1.093216] 1c29c00.serial: ttyS2 at MMIO 0x1c29c00 (irq = 49, base_baud = 1500000) is a U6_16550A
[    1.202309] ahci-sunxi 1c18000.sata: controller can't do PMP, turning off CAP_PMP
[    1.218161] ahci-sunxi 1c18000.sata: SSS flag set, parallel bus scan disabled
[    1.229604] ahci-sunxi 1c18000.sata: AHCI 0001.0100 32 slots 1 ports 3 Gbps 0x1 impl platform mode
[    1.246923] ahci-sunxi 1c18000.sata: flags: ncq sntf stag pm led clo only pio slum part ccc 
[    1.264725] scsi host0: ahci-sunxi
[    1.272876] ata1: SATA max UDMA/133 mmio [mem 0x01c18000-0x01c18fff] port 0x100 irq 35
[    1.291342] libphy: Fixed MDIO Bus: probed
[    1.300632] sun7i-dwmac 1c50000.ethernet: PTP uses main clock
[    1.310948] sun7i-dwmac 1c50000.ethernet: no reset control found
[    1.322055] ehci_hcd: USB 2.0 'Enhanced' Host Controller (EHCI) Driver
[    1.333084] ehci-platform: EHCI generic platform driver
[    1.343100] ohci_hcd: USB 1.1 'Open' Host Controller (OHCI) Driver
[    1.353770] ohci-platform: OHCI generic platform driver
[    1.363864] usbcore: registered new interface driver usb-storage
[    1.375568] sunxi-rtc 1c20d00.rtc: rtc core: registered rtc-sunxi as rtc0
[    1.387094] sunxi-rtc 1c20d00.rtc: RTC enabled
[    1.396312] i2c /dev entries driver
[    1.406458] sunxi-wdt 1c20c90.watchdog: Watchdog enabled (timeout=16 sec, nowayout=0)
[    1.425221] sunxi-mmc 1c0f000.mmc: Got CD GPIO
[    1.459824] sunxi-mmc 1c0f000.mmc: base:0x(ptrval) irq:30
[    1.470825] ledtrig-cpu: registered to indicate activity on CPUs
[    1.481690] sun4i-ss 1c15000.crypto-engine: Die ID 0
[    1.492821] usbcore: registered new interface driver usbhid
[    1.502926] usbhid: USB HID core driver
[    1.512019] NET: Registered protocol family 10
[    1.522117] Segment Routing with IPv6
[    1.530163] sit: IPv6, IPv4 and MPLS over IPv4 tunneling driver
[    1.541021] NET: Registered protocol family 17
[    1.549760] Key type dns_resolver registered
[    1.558187] Registering SWP/SWPB emulation handler
[    1.568592] registered taskstats version 1
[    1.576718] Loading compiled-in X.509 certificates
[    1.587870] sun7i-dwmac 1c50000.ethernet: PTP uses main clock
[    1.597596] sun7i-dwmac 1c50000.ethernet: no reset control found
[    1.612725] ata1: SATA link down (SStatus 0 SControl 300)
[    1.628749] mmc0: host does not support reading read-only switch, assuming write-enable
[    1.649040] mmc0: new high speed SDXC card at address aaaa
[    1.659459] mmcblk0: mmc0:aaaa SC64G 59.5 GiB 
[    1.672794]  mmcblk0: p1 p2
[    1.722331] sun7i-dwmac 1c50000.ethernet: Ring mode enabled
[    1.731740] sun7i-dwmac 1c50000.ethernet: DMA HW capability register supported
[    1.742786] sun7i-dwmac 1c50000.ethernet: Normal descriptors
[    1.760375] libphy: stmmac: probed
[    1.767510] mdio_bus stmmac-0:00: attached PHY driver [unbound] (mii_bus:phy_addr=stmmac-0:00, irq=POLL)
[    1.784466] mdio_bus stmmac-0:01: attached PHY driver [unbound] (mii_bus:phy_addr=stmmac-0:01, irq=POLL)
[    1.804414] sunxi-rtc 1c20d00.rtc: setting system clock to 2019-04-08 05:58:15 UTC (1554703095)
[    1.821435] vcc3v0: disabling
[    1.828332] vcc5v0: disabling
[    1.835131] usb0-vbus: disabling
[    1.842112] usb1-vbus: disabling
[    1.849003] usb2-vbus: disabling
[    1.863894] EXT4-fs (mmcblk0p2): mounted filesystem with ordered data mode. Opts: (null)
[    1.879514] VFS: Mounted root (ext4 filesystem) readonly on device 179:2.
[    1.894728] devtmpfs: mounted
[    1.902808] Freeing unused kernel memory: 1024K
[    2.237889] udevd[110]: starting version 3.2.7
[    2.249885] random: udevd: uninitialized urandom read (16 bytes read)
[    2.263936] random: udevd: uninitialized urandom read (16 bytes read)
[    2.274269] random: udevd: uninitialized urandom read (16 bytes read)
[    2.295420] udevd[110]: specified group 'kvm' unknown
[    2.327514] udevd[111]: starting eudev-3.2.7
[    3.037775] EXT4-fs (mmcblk0p2): re-mounted. Opts: data=ordered
[    3.480630] urandom_read: 2 callbacks suppressed
[    3.480640] random: dd: uninitialized urandom read (512 bytes read)
[    3.660097] Generic PHY stmmac-0:00: attached PHY driver [Generic PHY] (mii_bus:phy_addr=stmmac-0:00, irq=POLL)
[    3.663530] random: udevd: uninitialized urandom read (16 bytes read)
[    3.682379] sun7i-dwmac 1c50000.ethernet eth0: RX IPC Checksum Offload disabled
[    3.688283] random: udevd: uninitialized urandom read (16 bytes read)
[    3.699033] sun7i-dwmac 1c50000.ethernet eth0: No MAC Management Counters available
[    3.711879] udevd[111]: specified group 'kvm' unknown
[    3.724121] sun7i-dwmac 1c50000.ethernet eth0: PTP not supported by HW
[    3.743503] IPv6: ADDRCONF(NETDEV_UP): eth0: link is not ready
[    8.103023] random: fast init done
[   12.093068] sun7i-dwmac 1c50000.ethernet eth0: Link is Up - 100Mbps/Full - flow control off
[   12.108929] IPv6: ADDRCONF(NETDEV_CHANGE): eth0: link becomes ready

Poky (Yocto Project Reference Distro) 2.6.2 bananapi /dev/ttyS0


bananapi login:root
root@bananapi:~#
```