Welcome to the TickThreading wiki!

##  Permissions
* ticks with permission node nallar.tickthreading.minecraft.commands.TicksCommand
* tps with permission node nallar.tickthreading.minecraft.commands.TPSCommand
* profile with permission node nallar.tickthreading.minecraft.commands.ProfileCommand
* dump with permission node nallar.tickthreading.minecraft.commands.DumpCommand

### Command Usage
All Command usage can be found [here](https://github.com/nallar/TickThreading/wiki/Commands).

## Mod Compatibility
You can find the mod compatibility list located [HERE](https://github.com/nallar/TickThreading/wiki/Mod-Compatibility)

## SSH Auto update/patch script
Make a update.sh with the code found [HERE](https://github.com/nallar/TickThreading/wiki/SSH-Update-Script) ,
put update.sh in the minecraft server root folder ( where the ftbserver.jar is (for ftb server))
log in to ssh and do the commands:
stop server
- `cd /patch/to/server` mine is ( cd /home/haos/service192/ )
- `sh update.sh lastSuccessfulBuild`
wait for script to finish then start server :)

## VisualVM snapshot Remote connection
Edit your Minecraft startup to be like [THIS](https://github.com/nallar/TickThreading/wiki/start) then 
[Download](http://java.net/projects/visualvm/downloads/download/release135/visualvm_135.zip) and run VisualVM (the exe is in VisualVM/bin)
- Add your server ip to remote host
![](https://imageshack.us/a/img94/2908/m1s5.jpg)
- Right click remote host and add jmx connection
![](https://imageshack.us/a/img594/4728/1sw.png)
- Add server ip and port 3333 and click OK
![](https://imageshack.us/a/img607/8408/zpeb.png)
- Double click the jmx connection, go to sampler and click CPU to start sampling.
![](https://imageshack.us/a/img547/2684/yb3i.png)
- Let the sampler run for 20-40 minutes, stop it, then click the snapshot button
![](https://imageshack.us/a/img259/2294/jkih.png)
- Save the result and upload to a host site or attach it directly to your issue
![](https://imageshack.us/a/img560/2757/odhv.png)