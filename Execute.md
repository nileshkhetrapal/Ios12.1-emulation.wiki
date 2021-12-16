`sudo ./xnu-qemu-arm64/aarch64-softmmu/qemu-system-aarch64 -M iPhone6splus-n66-s8000,kernel-filename=kernelcache.release.n66.out,dtb-filename=Firmware/all_flash/DeviceTree.n66ap.im4p.out,ramdisk-filename=048-32651-104.dmg.out,kern-cmd-args="debug=0x8 kextlog=0xfff cpus=1 rd=md0 serial=2",xnu-ramfb=off -cpu max -m 6G -serial mon:stdio`<br/>
This is the execute command.<br/>
The reason why this is running as sudo is because it wouldn't run without root permissions. Which it does need because this is emulation which utilizes system resources at a higher priority. It also needs access to resources which only the sudo user would have. <br/>
The `-M` command here is setting the mobile phone model. <br/>
`kernel-filename=` command is where you input the file from 
