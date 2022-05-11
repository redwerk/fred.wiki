# Утечка памяти в Fuqid под Wine

Bash Script позволяет избежать сбоев за счет перезапуска процесса

```
#!/bin/bash
MAXVMSIZE=2097152 # in kbytes
MAXTERMTRY=3
getvmsize() {
grep "^VmSize:" /proc/$1/status | awk '{print $2}'
} r
un=0
while truea
do
run=$[$run+1]
echo "run $run:`date`" 
wine Fuqid.exe&
winepid=$!
echo -n "Monitoring process $winepid (`cat /proc/$winepid/cmdline`) "
echo "max size allowed: $MAXVMSIZE"
while [[ `getvmsize $winepid` -lt $MAXVMSIZE ]]
do
sleep 60
done
echo "VmSize too great: "`getvmsize $winepid`
TRY=1
while [[ $TRY -le $MAXTERMTRY && -d /proc/$winepid ]]
do
echo "Sending SIGTERM to processus $winepid, TRY $TRY"
TRY=$[$TRY+1]
kill $winepid
sleep 10
done
if [[ -d /proc/$winepid ]]
then
echo "Sending SIGKILL to processus $winepid"
kill -9 $winepid
fi
done
```