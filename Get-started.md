Use [this](https://github.com/nileshkhetrapal/Ios12.1-emulation/blob/main/setup.sh) file to perform several steps earlier. <br/>
The first file you download is an IPSW file. That is an itunes full system backup of an Iphone 5. The script will check if the file has been downloaded or not. The second task of the script is to unzip the file. The script will check if `BuildManifest.plist` exists or not, if it does then that means the unzipping did not occur properly. While it is not a full troubleshoot, it will help if the command outright fails to run. 
## XNU-QEMU-ARM64
This is the backbones of this project. This project is a fork of the official QEMU repository. QEMU is a generic and open source machine & userspace emulator and virtualizer.

QEMU is capable of emulating a complete machine in software without any need for hardware virtualization support. By using dynamic translation, it achieves very good performance. QEMU can also integrate with the Xen and KVM hypervisors to provide emulated hardware while allowing the hypervisor to manage the CPU. With hypervisor support, QEMU can achieve near native performance for CPUs. When QEMU emulates CPUs directly it is capable of running operating systems made for one machine (e.g. an ARMv7 board) on a different machine (e.g. an x86_64 PC board).<br/>
QEMU is the go to choice for emulation on machines. Everything from older game consoles to newer mobile phones use QEMU to be emulated. Hence I chose QEMU to emulate the device. <br/>
The script will use git clone to download this repository. Make sure that you have git installed and running on your computer.
<br/>
`asn1kerneldecode.py` script decodes the kernel. The kernel image is encoded using ANS1. <br/>
<br/>
`decompress_lzss.py` script decompresses the decoded kernel image. The compression format here is LZSS hence the need for this particular script.
<br/>
<br/>
`asn1dtredecode.py` script will give us the device tree. Without the device tree to work on, we won't be able to complete our task.