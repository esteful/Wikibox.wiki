## RPi prestatu
* Formateatu mikroSD txartela aplikazio hau erabiliz ([hemendik deskargatu](https://www.sdcard.org/downloads/formatter_4/))
* Deskargatu Raspbian ([hemendik](https://www.raspberrypi.org/downloads/raspbian/))
* Raspbian-eko artxiboak txartelan gorde eta RPian sartu, piztu eta instalatu agertuko diren urratsak jarraituz. 
* Behin Raspbian instalatuta, RPi-a internetera konektatu, WIFI bidez edo Ethernet bidez (horretarako IP finko bat jartzea komeni da).  
* Driverrak deskargatu RPi-an bertan [tutorial hau jarraituz](http://scruss.com/blog/2015/07/12/thermal-printer-driver-for-cups-linux-and-raspberry-pi-zj-58/:).
````
sudo apt-get install libcups2-dev libcupsimage2-dev git 
build-essential cups system-config-printer 
git clone https://github.com/klirichek/zj-58.git
cd zj-58/
make
sudo ./install
````
* Imprimagailua konfiguratu CUPS (common Unix printing system) interfazearen bidez.
Letraren tamaina aldatzea komeni da, linea bakoitzean letra gehiago sartzeko. 
Raspbian-en:
````
Printer Properties/ Job Options / Characters per inch:14.5 
````

## Python script-a prestatu
Textu editore batean (nano) [script hau](https://github.com/esteful/Wikibox/blob/master/wikibox.py) kopiatu edo zuzenan wikibox.py gorde ondorengo direktorioan. 

````
RPi: home/pi
````
## Botoia prestatu
Kable baten bidez konektatu interruptorea eta pin-13 GPIO-tik (General Purpose Input Output) RPian. Pausu honetan estainadorea beharko da. 

##Interruptorea prestatu
(Atal hau falta da)


### Konfiguratu python programa hasieratik ejekutatzeko
Hasieratik ejekutatzeko: /etc/rc.local artxiboan honako lerroa idatzi

````
/path_to_program/wikibox.py &
````
## RPi-ra konektatu ssh bidez eta interneteko konexioa konfiguratu
Terminaletik (wifia deskonektatu konfliktoan ez sartzeko ethernetarekin)
(pasahitza nola konfiguratu falta da)
````
ssh pi@192.168.1.220 
password: my_password 
pi@raspberrypi:~ $ wpa_cli
scan
scan_results
set_network 0 ssid "sarearen_izena"
set_network 0 psk "sarearen_pasahitza"
select_network 0
save_config
list_networks
````
Hemengo tutorial hauek jarraitu daitezke:
* [Tutoriala](http://codefoster.com/pi-wifi/ ) (Honekin nahikoa da)
* [Tutorial luzeagoa](https://wiki.archlinux.org/index.php/WPA_supplicant) (bertsio luzeago bat)

###Wifi bidez konektatu RPira
Behin RPi-a internetera konektatua dagoela bertara wifi bidez konektatu gaitezke. 
Horretarako ip-a topatu behar dugu lehengo
````
ifconfig
````
(hau falta da)

###Frogak egiteko reboot egin gabe
Prozesua topatu
````
ps aux | grep wikibox.py
````
Lista bat irtengo da, hortik dagokion ID-a hartu eta

````
sudo kill "id_zenbakia"
python3 wikibox.py
````
Orduan sistema abiarazi egin behar da. 











   