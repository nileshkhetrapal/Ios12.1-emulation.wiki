We need a disk to read and write to. But because setting up a new disk can cause issues later on, we will have to create a ram disk. Since we are using a Ram Disk we do not have worry about the IOS system bugging out over a new device. <br/>
<br/>
`nileshkhetrapal$ hdiutil resize -size 1.5G -imagekey diskimage-class=CRawDiskImage 048-32651-104.dmg.out`<br/>
The hdiutil program is a native Apple command line utility for working with disk images. It uses the DiskImages framework. The `resize` command lets us resize a drive. Since the device we are trying to emulate only has 2 GB of ram, we cannot use more than 1.5G for the RAM disk. `-imagekey diskimage-class=CRawDiskImage` command forces the the disk to be attached. <br/>
`nileshkhetrapal$ hdiutil attach -imagekey diskimage-class=CRawDiskImage 048-32651-104.dmg.out` <br/>
`nileshkhetrapal$ sudo diskutil enableownership /Volumes/PeaceB16B92.arm64UpdateRamDisk/`<br/>
This command has to be run as sudo as you need sudo permissions for changing ownership of files.
diskutil is the command line version of Disk Utility, the macOS application used to manage hard drives.<br/>

