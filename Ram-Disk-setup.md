We need a disk to read and write to. But because setting up a new disk can cause issues later on, we will have to create a ram disk. Since we are using a Ram Disk we do not have worry about the IOS system bugging out over a new device. <br/>
<br/>
`nileshkhetrapal$ hdiutil resize -size 1.5G -imagekey diskimage-class=CRawDiskImage 048-32651-104.dmg.out`<br/>
The hdiutil program is a native Apple command line utility for working with disk images. It uses the DiskImages framework. The `resize` command lets us resize a drive. Since the device we are trying to emulate only has 2 GB of ram, we cannot use more than 1.5G for the RAM disk. `-imagekey diskimage-class=CRawDiskImage` command forces the the disk to be attached. <br/>
`nileshkhetrapal$ hdiutil attach -imagekey diskimage-class=CRawDiskImage 048-32651-104.dmg.out` <br/>
`nileshkhetrapal$ sudo diskutil enableownership /Volumes/PeaceB16B92.arm64UpdateRamDisk/`<br/>
This command has to be run as sudo as you need sudo permissions for changing ownership of files.
diskutil is the command line version of Disk Utility, the macOS application used to manage hard drives.<br/>

`nileshkhetrapal$ hdiutil attach ./048-31952-103.dmg `<br/>
This attaches the update image.<br/>
# Loading the dynamic cache loader
These commands will create a directory for the dynamic loader cache in the ram disk, copy the cache from the update image and chown it to root. <br/>
`nileshkhetrapal$ sudo mkdir -p /Volumes/PeaceB16B92.arm64UpdateRamDisk/System/Library/Caches/com.apple.dyld/`<br/>
`nileshkhetrapal$ sudo cp /Volumes/PeaceB16B92.N56N66OS/System/Library/Caches/com.apple.dyld/dyld_shared_cache_arm64 /Volumes/PeaceB16B92.arm64UpdateRamDisk/System/Library/Caches/com.apple.dyld/`<br/>
`nileshkhetrapal$ sudo chown root /Volumes/PeaceB16B92.arm64UpdateRamDisk/System/Library/Caches/com.apple.dyld/dyld_shared_cache_arm64`<br/>
<br/>
# Getting precompiled user mode tools for iOS
To be able to do anything on the device once it's emulated we need to get the system to run something basic like a bash shell. I chose to download some precompiled tools that will help speed up the process.<br/>
`nileshkhetrapal$ git clone https://github.com/jakeajames/rootlessJB`<br/>
`nileshkhetrapal$ cd rootlessJB/rootlessJB/bootstrap/tars/`<br/>
`nileshkhetrapal$ tar xvf iosbinpack.tar`<br/>
`nileshkhetrapal$ sudo cp -R iosbinpack64 /Volumes/PeaceB16B92.arm64UpdateRamDisk/`<br/>
# Configuring Launchd
`sudo rm /Volumes/PeaceB16B92.arm64UpdateRamDisk/System/Library/LaunchDaemons/*`<br/>
This command deletes all the services that the LaunchDaemon would start. This folder has all the services that are booted when IOS is booted.<br/>
You will have to download the [bash.plist](https://github.com/nileshkhetrapal/Ios12.1-emulation/blob/main/bash.plist) file. This will let the launchDaemon know that bash is something that needs to be launched on start. For the launch Daemon, iOS accepts both xml and binary plist files.<br/>
<br/>
# Trust cache
All binaries run in iOS need to be signed by apple. iOS does this by maintaining a static trustcache. What we will do is create another static trust cache and have iOS read that instead. <br/>
`touch ./tchashes`<br/>
`tchaches` will be the name of our trustcache.
`nileshkhetrapal$ for filename in $(find /Volumes/PeaceB16B92.arm64UpdateRamDisk/iosbinpack64 -type f); do jtool --sig --ent $filename 2>/dev/null; done | grep CDHash | cut -d' ' -f6 | cut -c 1-40 >> ./tchashes`
Here I am using a tool called Jtool to sign all the files and then taking the hash from the output to the trustcache file.<br/>
`python3 xnu-qemu-arm64-tools/bootstrap_scripts/create_trustcache.py tchashes static_tc`<br/>
This command will use a python script that will create the trustcache as required by iOS. The output here is `static_tc`