Welcome to the Ios12.1-emulation wiki! <br/>
The goal of this wiki is to give you everything you would need to know to get started on your IOS emulation journey. Please note that this is a forever work in progress repository, as such do not expect to find EVERYTHING you would need to know to perform this task. Just the fact that you are here reading this generally means that you have some experience in bash scripting, if you do not know what that is do not start this without COMPLETELY UNDERSTANDING AND EXPERIENCING what that is. <br/>
<br/>
<br/>
Quick Q & A with the Author <br/>
<br/>
Q: I'm here to emulate an IOS device for whatever reason, what do I click first?<br/>
A: The original authors now support a docker container for IOS emulation on QEMU. The project seems healthy. <br/>
https://github.com/sickcodes/Docker-eyeOS<br/>
Q: Why did you make this directory?<br/>
A: I was investigating methods of being able to emulate an IOS device on a machine for digital forensics purposes. The idea was that by being able to emulate an device, we could not only datagen faster but also be able to emulate full system backups to see how a suspect was using their phone, not to mention the advance malware analysis capabilities that it open the IOS system to.
<br/>
Q: Do I need a mac?<br/>
A: Well No, but if you got one it would work. I originally started work on an ubuntu machine but because the original security research team @aleph_security gave the instructions and screenshots from a mac I decided to switch to a loaner Macbook 12' from 2016. 
<br/>
Q: How successful is the emulation so far?</br>
A: The security research team I am following is so far able to emulate a bash shell on IOS 14. I was able to get an IOS error from being unable to read my bash.plist file on IOS 12.1. You will find out later. I would highly recommend you follow their guide as soon as they release an updated version. Alot of the tools mentioned in the original guide are now outdated.  https://alephsecurity.com/2019/06/17/xnu-qemu-arm64-1/ which was then later updated to https://github.com/alephsecurity/xnu-qemu-arm64/wiki/Build-iOS-on-QEMU . 
####as I was writing this I realized that they have already released a newer version. Read the first Q.