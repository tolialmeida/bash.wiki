#Example script for bluetooh:
(This send actual date in payload for beacon bluetooth, if you want update every minute do in console: while ./namescript.sh; do sleep timesecond; done)

 #!/bin/bash
DATE=`date +%Y-%m-%d:%H:%M:%S`

echo "$DATE"

 #t=`date +%s`

a=" ${DATE:0:2}"

b=" ${DATE:2:2}"

c=" ${DATE:5:2}"

d=" ${DATE:8:2}"

e=" ${DATE:11:2}"

f=" ${DATE:14:2}"

g=" ${DATE:17:2}"

text1="hcitool -i hci0 cmd 0x08 0x0008 1e 02 01 1a 1a ff 4c 00"

text2=" 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00"

cmd=$text1$a$b$c$d$e$f$g$text2

eval $cmd

exit

