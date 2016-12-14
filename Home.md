# bash
## utility bash
- tail -f ubicación tomcat/logs/catalina.out | grep loquequieres ver
- tail -f /var/log/messages    (para ver los logs)
- Renombrar: mv name1 name2
- Buscar: first su updatedb, then like user locate -b name

### PATH
- export PATH:$PATH:/home/... where update environment variable PATH, $PATH = all content from PATH, : = plus /...new paths add. 
- If you want keep path--> put it into a .bashrc file in your home (There are other places where you can put it).

## discos duros
- mount /dev/sdf1 /mnt/disco ; la ubicación y destino, porque para montarla se debe hacer a través de carpeta, esta carpeta simboliza sdf1 por lo que cualquier modificacion realmente lo estás haciendo ahí
- umount /dev/sdf1 ; pero debes salirte de la carpeta donde montastes
- df: ves los montados
- fdisk -l: montados y sin montar.

## tcpdump
Capturar paquetes: como root o sudo, 

* tcpdump -i "enp1s0(interfaz de conexión)" -nn -vvv -XX -U -w "ficherosalidaguardar.pcap"  host  "ip a analizar"
* tcpdump -r ficheroleer.pcap -nn -vvv -XX | less  ----> visualiza por página el fichero captura

## Crear script
1. make fichero.sh you can do it: cd $HOME && touch script.sh && chmod +x script.sh (place, file, change permit)
2. open script.sh and write #!/bin/bash (enter) and now write setences....finaly last line: exit
3. you should change script chmod 775 or 777 fichero.sh

for example
* #!/bin/bash
* # now # = comment echo "hola caracola" > /home/toli/test.out
* mergehex -m s130_nrf51_2.0.0_softdevice.hex $1 -o salida
* nrfjprog --recover -f NRF51
* nrfjprog --program salida --verify --chiperase -f NRF51
* nrfjprog --rbp ALL -f NRF51
* nrfjprog -r -f NRF51
* exit 
