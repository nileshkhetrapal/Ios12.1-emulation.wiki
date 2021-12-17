To get the kernel to start bash instead of looking at the instructions in xpcd_cache.dylib, we need to patch the binary file. <br/>
`/Volumes/PeaceB16B92.arm64UpdateRamDisk/sbin/launchd`<br/>
Open this file in Ghidra. Ghidra is a binary disassembler that can be used to patch kernels as well.<br/>
<img width="255" alt="Screen Shot 2021-12-17 at 05 44 01" src="https://user-images.githubusercontent.com/71113185/146532810-e1e97558-1301-4cf6-95db-9c29cb002fdb.png"> <br/>
Look for this instruction. This is what it should look like once it is patched.<br/>
<img width="1280" alt="Screen Shot 2021-12-17 at 05 45 45" src="https://user-images.githubusercontent.com/71113185/146532927-3e8040d1-cae8-48e5-a9bc-4d14414a3358.png"> <br/>
Save the file as `exported.bin`<br/>
Replace the original `launchd` with the patched binary<br/>
`$ sudo mv /Volumes/PeaceB16B92.arm64UpdateRamDisk/sbin/launchd /Volumes/PeaceB16B92.arm64UpdateRamDisk/sbin/launchd.orig`<br/>
`$ sudo cp exported.bin /Volumes/PeaceB16B92.arm64UpdateRamDisk/sbin/launchd`<br/>
Sign the new binary appropriately.<br/>
`$ sudo jtool --sign --ent ent.xml --ident com.apple.xpc.launchd --inplace /Volumes/PeaceB16B92.arm64UpdateRamDisk/sbin/launchd`<br/>
`com.apple.xpc.launchd` is the name of the identity that iOS uses to sign the launchd.
All that is left now is to compile the XNU library and execute