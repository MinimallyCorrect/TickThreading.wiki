Welcome to the TickThreading wiki!

##  Commands
### [Usage](https://github.com/nallar/TickThreading/wiki/Commands)
### Permission Nodes
* ticks with permission node nallar.tickthreading.minecraft.commands.TicksCommand
* tps with permission node nallar.tickthreading.minecraft.commands.TPSCommand
* profile with permission node nallar.tickthreading.minecraft.commands.ProfileCommand
* dump with permission node nallar.tickthreading.minecraft.commands.DumpCommand

## [Mod Compatibility](https://github.com/nallar/TickThreading/wiki/Mod-Compatibility)

## Automatic update script
- Create the file "update.sh" in your server folder containing [this script](https://github.com/nallar/TickThreading/wiki/SSH-Update-Script)
- Change "ftbserver.jar" in the script to your server jar name
- Stop the server
- `cd /path/to/server` for example, cd /home/minecraft/StarswirlsServer/
- `sh update.sh lastSuccessfulBuild`
- Start the server

## VisualVM snapshot Remote connection
- Edit your server's java parameters to be like [this](https://github.com/nallar/TickThreading/wiki/start) then 
[download](http://java.net/projects/visualvm/downloads/download/release135/visualvm_135.zip) and run VisualVM (the exe is in VisualVM/bin)
- Remember to revert to your old start.sh after - leaving it like this is a security risk!
- Add your server ip to remote host
![](https://imageshack.us/a/img94/2908/m1s5.jpg)
- Right click remote host and add jmx connection
![](https://imageshack.us/a/img594/4728/1sw.png)
- Add server ip and port 3333 and click OK
![](https://imageshack.us/a/img607/8408/zpeb.png)
- Double click the jmx connection, go to sampler. Click settings, and set sampling frequency to 20ms. Then click CPU to start sampling.
![](https://imageshack.us/a/img547/2684/yb3i.png)
- Let the sampler run for 20-40 minutes, stop it, then click the snapshot button
![](https://imageshack.us/a/img259/2294/jkih.png)
- Save the result and upload to a host site (recommend dropbox public folder)
![](https://imageshack.us/a/img560/2757/odhv.png)
- Go back to your normal server start script