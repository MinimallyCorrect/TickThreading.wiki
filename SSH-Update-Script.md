For 1.4.7:

````bash
#!/bin/sh
 
if [ $# -ne 1 ]; then
    echo "Usage: ./update.sh <enter build number or just use lastSuccessfulBuild>"
    exit 1
fi
 
rm mods/TickThreading-*.jar
wget http://nallar.me/buildservice/job/TickThreading/$1/artifact/target/TickThreading.jar -O mods/TickThreading-$1.jar
java -cp "mods/TickThreading-$1.jar:lib/guava-12.0.1.jar" me.nallar.tickthreading.patcher.PatchMain patcher "ftbserver.jar,coremods,mods" "$@"````