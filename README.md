# intel-ultra-rom
build ROM files for Intel Ultra 1th-2th Gen iGPU passthrough in PVE VMs（intel ultra 1-2代pve虚拟机核显直通使用rom）use source https://github.com/tomitamoeko/VfioIgdPkg

intel 6-14代pve虚拟机核显直通请使用 intel6-14rom

intel ultra 1-2代pve虚拟机核显直通使用rom 使用说明，只支持qemu 10及以上（不支持qemu 7 8 9）

dpkg -l|grep kvm 运行这个命名，查看qemu版本，下面的10.0.2-1代表qemu 10 

ii pve-qemu-kvm             10.0.2-4              amd64    Full virtualization on x86 hardware

可以使用我的项目 pve-anti-detection 的10.0版本deb实现q35有bios画面pve核显直通。


一、关于虚拟机机型设置：

intel核显直通ultra 1-2代统一使用ovmf+i440fx机型（i440fx至少10.0以上到最新都可以），当然也支持ovmf+q35

二、关于编译源码：

如果你不想编译直接使用，请在Build文件夹中直接使用ultra-1-2-qemu10.rom就是

2.1 编译准备工作：

可以直接fork本项目后点Actions进行云编译，也可以下面步骤下载到本地编译。

①、首先下载本项目

git clone intel-ultra-rom 可能会断掉，请多试几次。你可以使用代理加速（如何切换git clone后的版本自行百度）。 因为只使用编译后的efi以及生成的rom

②、进入intel-ultra-rom目录运行一下 bash build_efi_rom.sh 成功

③、到Build目录进行操作，合并出来具体型号的rom或者cmdrom.bat 参考build_efi_rom.sh 最后一行命令

或者你在windows上直接双击运行 cmdrom.bat 就是，
Build目录下的是生成rom必备的各种efi文件及efirom（efirom.exe）

2.2 如何使用

①、nano /etc/default/grub 文件中增加内容add text GRUB_CMDLINE_LINUX_DEFAULT="quiet intel_iommu=on"

②、nano /etc/modprobe.d/pve-blacklist.conf 文件中增加内容add text

blacklist i915

blacklist snd_hda_intel

options vfio_iommu_type1 allow_unsafe_interrupts=1

③、执行下面三个命令run the following three commands

update-grub

update-initramfs -u -k all

reboot

④、新建win虚拟机并修改虚拟机参数（nano /etc/pve/qemu-server/100.conf ）为类似下面（i440fx机型）：

args: -set device.hostpci0.addr=02.0 -set device.hostpci0.x-igd-gms=0x2 -set device.hostpci0.x-igd-opregion=on -set device.hostpci0.x-igd-legacy-mode=on

bios:ovmf

cpu: host

hostpci0: 0000:00:02.0,romfile=ultra-1-2-qemu10.rom

hostpci1: 0000:00:1f.3

vga: none

machine: pc-i440fx-10.0

选择 ovmf+机型i440fx 10.0以上就是 0000:00:02.0是核显的pci编号

0000:00:1f.3是声卡的pci编号

ultra-1-2-qemu10.rom这个文件请用winscp等软件传输到/usr/share/kvm/ 目录下

当然unraid也可以使用ultra-1-2-qemu10.rom

！！qemu10及以上可以使用精简参数（i440fx机型，默认qemu就有开机画面）：

args: -set device.hostpci0.romfile=ultra-1-2-qemu10.rom -set device.hostpci0.addr=02.0 -set device.hostpci0.x-igd-lpc=on

！！qemu10及以上可以使用精简参数（q35机型，不用修改版的qemu开机没bios画面）：

args: -set device.hostpci0.romfile=ultra-1-2-qemu10.rom -set device.hostpci0.bus=pcie.0 -set device.hostpci0.addr=0x02.0 -set device.hostpci0.x-igd-lpc=on

参数解释Parameter Explanation：

1⃣️x-igd-opregion=on：实现物理输出，它是实验性的（x代表experimental实验性的，官方不支持就一直是实验性）（The x-igd-opregion property exposes opregion (VBT included) to guest driver so that the guest driver could parse display connector information from. This property mandatory for the Windows VM to enable display output.）

2⃣️x-igd-gms=0x2代表使用核显预分配显存大小，解决虚拟机内存占用过大问题，这个要大于bios中的核显显存大小，源码是gms * 32 * MiB;这样计算的，0x1代表32M，0x2=64M，0x3=96M，0x4=128M，0x5=160M，0x6=192M，0x7=224M，0x8=256m，0x9=288M，0x10=320M，0xf0=5120M（The x-igd-gms property sets a value multiplied by 32 as the amount of pre-allocated memory (in units of MB) to support IGD in VGA modes.）

3⃣️legacy-igd=1这个是pve私有参数（其他没这个参数比如unraid）让核显Legacy模式显示画面

④ x-igd-legacy-mode=on Enable/Disable legacy mode，这个是qemu10才有的通用参数，完全可以 x-igd-legacy-mode=on替代pve的legacy-igd=1私有参数

参数解释详见refer to https://eci.intel.com/docs/3.3/components/kvm-hypervisor.html Passthrough KVM Graphics Device部分sub

2.3 虚拟机开机点不亮bios画面

①、检查下你虚拟机配置如上类似

②、可能我的rom里面没有增加你机器的IntelGopDriver.efi，你使用2.5步骤 获取到你机器的bios，然后使用2.4提取出来IntelGopDriver.efi文件。然后放到\Build目录下，你照着 cmdrom.bat 这个程序增加IntelGopDriver.efi改出来命令行，自己合成rom就是。

③、合并了新的ultra-1-2-qemu10.rom你直接用就是

④、因上游qemu代码目前对ultra1、2、3代代码判断不全，可能这些处理器支持不好，只有等qemu更新了。

qemu [docs/igd-assign.txt](https://github.com/qemu/qemu/blob/master/docs/igd-assign.txt)

qemu [hw/vfio/igd.c](https://github.com/qemu/qemu/blob/master/hw/vfio/igd.c)
```
目前qemu 11.2.0也只是这个代码判断intel核显代数，对ultra1 2 3代判断都不全
static int igd_graphics_ver(VFIOPCIDevice *vdev)
{
    /*
     * Device IDs for Broxton/Apollo Lake are 0x0a84, 0x1a84, 0x1a85, 0x5a84
     * and 0x5a85, match bit 11:1 here
     * Prefix 0x0a is taken by Haswell, this rule should be matched first.
     */
    if ((vdev->device_id & 0xffe) == 0xa84) {
        return 900;
    }

    switch (vdev->device_id & 0xff00) {
    case 0x0100:    /* SandyBridge, IvyBridge */
        return 600;
    case 0x0400:    /* Haswell */
    case 0x0a00:    /* Haswell */
    case 0x0c00:    /* Haswell */
    case 0x0d00:    /* Haswell */
    case 0x0f00:    /* Valleyview/Bay Trail */
        return 700;
    case 0x1600:    /* Broadwell */
    case 0x2200:    /* Cherryview */
        return 800;
    case 0x1900:    /* Skylake */
    case 0x3100:    /* Gemini Lake */
    case 0x5900:    /* Kaby Lake */
    case 0x3e00:    /* Coffee Lake */
    case 0x9B00:    /* Comet Lake */
        return 900;
    case 0x8A00:    /* Ice Lake */
    case 0x4500:    /* Elkhart Lake */
    case 0x4E00:    /* Jasper Lake */
        return 1100;
    case 0x9A00:    /* Tiger Lake */
    case 0x4C00:    /* Rocket Lake */
    case 0x4600:    /* Alder Lake */
    case 0xA700:    /* Raptor Lake */
        return 1200;
    case 0x7D00:    /* Meteor Lake / Arrow Lake */
    case 0xB600:    /* Arrow Lake */
        return 1270;
    }

    /*
     * Unfortunately, Intel changes it's specification quite often. This makes
     * it impossible to use a suitable default value for unknown devices.
     * Return -1 for not applying any generation-specific quirks.
     */
    return -1;
}
```

2.4、IntelGopDriver.efi如何得来

①、用ubu提取物理bios的IntelGopDriver.efi

UBU 1.79.17下载地址：https://pan.baidu.com/s/1pD7NqJoOThQawJw59NyTHQ 提取码: ivwk

②、物理bios可以到华擎官网下载 https://www.asrockind.com/zh-cn/single-board-computer

里面各个类目都点开试试，?SBC?UTX?NUC等等，intel和amd型号都有哦

③、使用mmtool也可以提取

2.5 物理机的bios如何得来

①、到你机器的官网去下载

②、用AMI bios（ami固件）提取工具 直接提取

2.6 如何稳定使用

①、设置物理机bios核显建议为64m,最大只能320M（配合x-igd-gms=0x10参数使用）

②、设置虚拟机类型为linux，这个很重要！从而避免虚拟机跑着跑着内部错误。

③、参数x-igd-gms=0x2改为0x8 或者 0x10，最大只能0x10，qemu9版本以下超过就要报错 Unsupported IGD GMS value 0x11，最新的qemu9版本不作限制了，可以到0xf0也就是5120M 5G核显了 对应 源码if (gms < 0xf0) {return gms * 32 * MiB;}

④、args: -cpu host,host-phys-bits=true,guest-phys-bits=39 如果你的物理机的bits只有39，设置guest-phys-bits=39参数可以解决 warning: vfio_container_dma_map(0x55fab36ce610, 0x380010000000, 0x108000, 0x7fd336000000) = -22 (Invalid argument) 这种警告问题，从而彻底避免虚拟机跑着跑着内部错误（尤其是机型设置为win10 win11后内部错误频繁）

```echo $(( ((0x$(cat /sys/devices/virtual/iommu/dmar0/intel-iommu/cap) & 0x3F0000) >> 16) + 1 )) ```

可以查询你的iommu寻址位数是不是39。qemu [docs/igd-assign.txt](https://github.com/qemu/qemu/blob/master/docs/igd-assign.txt)

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=AICodo/intel-ultra-rom&type=Date)](https://www.star-history.com/#AICodo/intel-ultra-rom&Date)

