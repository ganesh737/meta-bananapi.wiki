```
U-Boot SPL 2018.09-gf88b6fa (May 13 2019 - 06:40:37 +0000)
DRAM: 1024 MiB
CPU: 912000000Hz, AXI/AHB/APB: 3/2/2
Trying to boot from MMC1


U-Boot 2018.09-gf88b6fa (May 13 2019 - 06:40:37 +0000) Allwinner Technology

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
Hit any key to stop autoboot:  2  1  0 
switch to partitions #0, OK
mmc0 is current device
Scanning mmc 0:1...
Found U-Boot script /boot.scr
714 bytes read in 2 ms (348.6 KiB/s)
## Executing script at 43100000
26878 bytes read in 4 ms (6.4 MiB/s)
** Unable to read file zImage **
** Unable to read file boot/zImage **
3995336 bytes read in 219 ms (17.4 MiB/s)
## Booting kernel from Legacy Image at 42000000 ...
   Image Name:   Linux-4.16.13
   Image Type:   ARM Linux Kernel Image (uncompressed)
   Data Size:    3995272 Bytes = 3.8 MiB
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
[    0.000000] Linux version 4.16.13 (oe-user@oe-host) (gcc version 8.2.0 (GCC)) #1 SMP Mon May 13 04:56:53 UTC 2019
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
[    0.000000] Memory: 1027836K/1046952K available (6144K kernel code, 404K rwdata, 1348K rodata, 1024K init, 262K bss, 19116K reserved, 0K cma-reserved, 260520K highmem)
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
[    0.000008] sched_clock: 56 bits at 24MHz, resolution 41ns, wraps every 4398046511097ns
[    0.000021] Switching to timer-based delay loop, resolution 41ns
[    0.000327] clocksource: timer: mask: 0xffffffff max_cycles: 0xffffffff, max_idle_ns: 79635851949 ns
[    0.000549] clocksource: hstimer: mask: 0xffffffff max_cycles: 0xffffffff, max_idle_ns: 6370868154 ns
[    0.000792] Console: colour dummy device 80x30
[    0.001206] console [tty1] enabled
[    0.001250] Calibrating delay loop (skipped), value calculated using timer frequency.. 48.00 BogoMIPS (lpj=240000)
[    0.001279] pid_max: default: 32768 minimum: 301
[    0.001446] Mount-cache hash table entries: 2048 (order: 1, 8192 bytes)
[    0.001475] Mountpoint-cache hash table entries: 2048 (order: 1, 8192 bytes)
[    0.002182] CPU: Testing write buffer coherency: ok
[    0.002601] /cpus/cpu@0 missing clock-frequency property
[    0.002635] /cpus/cpu@1 missing clock-frequency property
[    0.002658] CPU0: thread -1, cpu 0, socket 0, mpidr 80000000
[    0.003107] Setting up static identity map for 0x40100000 - 0x40100060
[    0.003269] Hierarchical SRCU implementation.
[    0.003818] smp: Bringing up secondary CPUs ...
[    0.014538] CPU1: thread -1, cpu 1, socket 0, mpidr 80000001
[    0.014674] smp: Brought up 1 node, 2 CPUs
[    0.014715] SMP: Total of 2 processors activated (96.00 BogoMIPS).
[    0.014730] CPU: All CPU(s) started in HYP mode.
[    0.014743] CPU: Virtualization extensions available.
[    0.015722] devtmpfs: initialized
[    0.021662] VFP support v0.3: implementor 41 architecture 2 part 30 variant 7 rev 4
[    0.021986] clocksource: jiffies: mask: 0xffffffff max_cycles: 0xffffffff, max_idle_ns: 19112604462750000 ns
[    0.022029] futex hash table entries: 512 (order: 3, 32768 bytes)
[    0.022211] pinctrl core: initialized pinctrl subsystem
[    0.023085] NET: Registered protocol family 16
[    0.023447] DMA: preallocated 256 KiB pool for atomic coherent allocations
[    0.024593] cpuidle: using governor menu
[    0.024819] hw-breakpoint: found 5 (+1 reserved) breakpoint and 4 watchpoint registers.
[    0.024846] hw-breakpoint: maximum watchpoint size is 8 bytes.
[    0.038343] cryptd: max_cpu_qlen set to 1000
[    0.039844] reg-fixed-voltage gmac-3v3: could not find pctldev for node /soc@1c00000/pinctrl@1c20800/gmac_power_pin@0, deferring probe
[    0.040343] SCSI subsystem initialized
[    0.040813] usbcore: registered new interface driver usbfs
[    0.040899] usbcore: registered new interface driver hub
[    0.040976] usbcore: registered new device driver usb
[    0.041085] pps_core: LinuxPPS API ver. 1 registered
[    0.041103] pps_core: Software ver. 5.3.6 - Copyright 2005-2007 Rodolfo Giometti <giometti@linux.it>
[    0.041139] PTP clock support registered
[    0.042226] clocksource: Switched to clocksource arch_sys_counter
[    0.043107] simple-framebuffer 7fe79000.framebuffer: framebuffer at 0x7fe79000, 0x178e00 bytes, mapped to 0x(ptrval)
[    0.043151] simple-framebuffer 7fe79000.framebuffer: format=x8r8g8b8, mode=656x536x32, linelength=2880
[    0.049887] Console: switching to colour frame buffer device 82x33
[    0.056177] simple-framebuffer 7fe79000.framebuffer: fb0: simplefb registered!
[    0.064364] NET: Registered protocol family 2
[    0.065237] tcp_listen_portaddr_hash hash table entries: 512 (order: 0, 6144 bytes)
[    0.074455] TCP established hash table entries: 8192 (order: 3, 32768 bytes)
[    0.079174] TCP bind hash table entries: 8192 (order: 4, 65536 bytes)
[    0.083913] TCP: Hash tables configured (established 8192 bind 8192)
[    0.088604] UDP hash table entries: 512 (order: 2, 16384 bytes)
[    0.093232] UDP-Lite hash table entries: 512 (order: 2, 16384 bytes)
[    0.097996] NET: Registered protocol family 1
[    0.103319] RPC: Registered named UNIX socket transport module.
[    0.107875] RPC: Registered udp transport module.
[    0.112390] RPC: Registered tcp transport module.
[    0.116696] RPC: Registered tcp NFSv4.1 backchannel transport module.
[    0.121645] hw perfevents: no interrupt-affinity property for /pmu, guessing.
[    0.126364] hw perfevents: enabled with armv7_cortex_a7 PMU driver, 5 counters available
[    0.137263] Initialise system trusted keyrings
[    0.141717] workingset: timestamp_bits=30 max_order=18 bucket_order=0
[    0.152877] NFS: Registering the id_resolver key type
[    0.157233] Key type id_resolver registered
[    0.161543] Key type id_legacy registered
[    0.167595] Key type asymmetric registered
[    0.171907] Asymmetric key parser 'x509' registered
[    0.176275] bounce: pool size: 64 pages
[    0.180550] Block layer SCSI generic (bsg) driver version 0.4 loaded (major 249)
[    0.189047] io scheduler noop registered
[    0.193259] io scheduler deadline registered
[    0.197591] io scheduler cfq registered (default)
[    0.201583] io scheduler mq-deadline registered
[    0.205483] io scheduler kyber registered
[    0.210069] sun4i-usb-phy 1c13400.phy: could not find pctldev for node /soc@1c00000/pinctrl@1c20800/usb0_id_detect_pin@0, deferring probe
[    0.221080] sun4i-pinctrl 1c20800.pinctrl: initialized sunXi PIO driver
[    0.283019] Serial: 8250/16550 driver, 8 ports, IRQ sharing disabled
[    0.289716] console [ttyS0] disabled
[    0.313687] 1c28000.serial: ttyS0 at MMIO 0x1c28000 (irq = 47, base_baud = 1500000) is a U6_16550A
[    1.023229] console [ttyS0] enabled
[    1.053691] 1c28c00.serial: ttyS1 at MMIO 0x1c28c00 (irq = 48, base_baud = 1500000) is a U6_16550A
[    1.093399] 1c29c00.serial: ttyS2 at MMIO 0x1c29c00 (irq = 49, base_baud = 1500000) is a U6_16550A
[    1.202296] ahci-sunxi 1c18000.sata: controller can't do PMP, turning off CAP_PMP
[    1.218137] ahci-sunxi 1c18000.sata: SSS flag set, parallel bus scan disabled
[    1.229582] ahci-sunxi 1c18000.sata: AHCI 0001.0100 32 slots 1 ports 3 Gbps 0x1 impl platform mode
[    1.246890] ahci-sunxi 1c18000.sata: flags: ncq sntf stag pm led clo only pio slum part ccc 
[    1.264687] scsi host0: ahci-sunxi
[    1.272833] ata1: SATA max UDMA/133 mmio [mem 0x01c18000-0x01c18fff] port 0x100 irq 35
[    1.291293] libphy: Fixed MDIO Bus: probed
[    1.300582] sun7i-dwmac 1c50000.ethernet: PTP uses main clock
[    1.310900] sun7i-dwmac 1c50000.ethernet: no reset control found
[    1.322002] ehci_hcd: USB 2.0 'Enhanced' Host Controller (EHCI) Driver
[    1.333027] ehci-platform: EHCI generic platform driver
[    1.343052] ohci_hcd: USB 1.1 'Open' Host Controller (OHCI) Driver
[    1.353718] ohci-platform: OHCI generic platform driver
[    1.363822] usbcore: registered new interface driver usb-storage
[    1.375533] sunxi-rtc 1c20d00.rtc: rtc core: registered rtc-sunxi as rtc0
[    1.387063] sunxi-rtc 1c20d00.rtc: RTC enabled
[    1.396289] i2c /dev entries driver
[    1.406455] sunxi-wdt 1c20c90.watchdog: Watchdog enabled (timeout=16 sec, nowayout=0)
[    1.425218] sunxi-mmc 1c0f000.mmc: Got CD GPIO
[    1.459824] sunxi-mmc 1c0f000.mmc: base:0x(ptrval) irq:30
[    1.470829] ledtrig-cpu: registered to indicate activity on CPUs
[    1.481709] sun4i-ss 1c15000.crypto-engine: Die ID 0
[    1.492787] usbcore: registered new interface driver usbhid
[    1.502910] usbhid: USB HID core driver
[    1.512011] NET: Registered protocol family 10
[    1.522103] Segment Routing with IPv6
[    1.530165] sit: IPv6, IPv4 and MPLS over IPv4 tunneling driver
[    1.541082] NET: Registered protocol family 17
[    1.549827] Key type dns_resolver registered
[    1.558271] Registering SWP/SWPB emulation handler
[    1.568725] registered taskstats version 1
[    1.576832] Loading compiled-in X.509 certificates
[    1.587974] sun7i-dwmac 1c50000.ethernet: PTP uses main clock
[    1.597680] sun7i-dwmac 1c50000.ethernet: no reset control found
[    1.612717] ata1: SATA link down (SStatus 0 SControl 300)
[    1.628759] mmc0: host does not support reading read-only switch, assuming write-enable
[    1.649054] mmc0: new high speed SDXC card at address aaaa
[    1.659470] mmcblk0: mmc0:aaaa SC64G 59.5 GiB 
[    1.672796]  mmcblk0: p1 p2 p3
[    1.722314] sun7i-dwmac 1c50000.ethernet: Ring mode enabled
[    1.731720] sun7i-dwmac 1c50000.ethernet: DMA HW capability register supported
[    1.742763] sun7i-dwmac 1c50000.ethernet: Normal descriptors
[    1.760327] libphy: stmmac: probed
[    1.767463] mdio_bus stmmac-0:00: attached PHY driver [unbound] (mii_bus:phy_addr=stmmac-0:00, irq=POLL)
[    1.784417] mdio_bus stmmac-0:01: attached PHY driver [unbound] (mii_bus:phy_addr=stmmac-0:01, irq=POLL)
[    1.804335] sunxi-rtc 1c20d00.rtc: setting system clock to 1970-01-01 00:00:08 UTC (8)
[    1.820559] vcc3v0: disabling
[    1.827457] vcc5v0: disabling
[    1.834256] usb0-vbus: disabling
[    1.841237] usb1-vbus: disabling
[    1.848132] usb2-vbus: disabling
[    1.864036] EXT4-fs (mmcblk0p2): mounted filesystem with ordered data mode. Opts: (null)
[    1.879655] VFS: Mounted root (ext4 filesystem) readonly on device 179:2.
[    1.895015] devtmpfs: mounted
[    1.903088] Freeing unused kernel memory: 1024K
[    2.126961] systemd[1]: System time before build time, advancing clock.
[    2.186799] systemd[1]: systemd 239 running in system mode. (-PAM -AUDIT -SELINUX +IMA -APPARMOR +SMACK +SYSVINIT +UTMP -LIBCRYPTSETUP -GCRYPT -GNUTLS +ACL +XZ -LZ4 -SECCOMP +BLKID -ELFUTILS +KMOD -IDN2 -IDN -PCRE2 default-hierarchy=hybrid)
[    2.220928] systemd[1]: Detected architecture arm.
[    2.251550] systemd[1]: Set hostname to <bananapi>.
[    2.269385] random: systemd: uninitialized urandom read (16 bytes read)
[    2.280379] systemd[1]: Initializing machine ID from random generator.
[    2.291389] systemd[1]: Installed transient /etc/machine-id file.
[    2.485696] systemd[1]: File /lib/systemd/system/systemd-journald.service:36 configures an IP firewall (IPAddressDeny=any), but the local system does not support BPF/cgroup based firewalling.
[    2.515732] systemd[1]: Proceeding WITHOUT firewalling in effect! (This warning is only shown for the first loaded unit using IP firewalling.)
[    2.795046] random: systemd: uninitialized urandom read (16 bytes read)
[    2.807223] systemd[1]: Started Forward Password Requests to Wall Directory Watch.
[    2.828998] random: systemd: uninitialized urandom read (16 bytes read)
[    2.840872] systemd[1]: Created slice User and Session Slice.
[    2.857442] systemd[1]: Created slice system-getty.slice.
[    3.291327] random: fast init done
[    3.311472] EXT4-fs (mmcblk0p2): re-mounted. Opts: (null)
[    3.463189] systemd-journald[100]: Received request to flush runtime journal from PID 1

Poky (Yocto Project Reference Distro) 2.6.2 bananapi ttyS0

bananapi login:
```