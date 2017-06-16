Exim is een Mail Transfer Agent (MTA). Een MTA is een soort postkantoor; het ontvangt mails en verstuurt ze waar ze heen moeten. Het zal zelf nooit mails maken, het is vooral de tussenpersoon.

## Exim4 configureren
Bij een standaard Debian installatie komt exim4 al geinstalleerd, mits je dit aanvinkt tijdens de installatie. Om hem te gebruiken voor volantica.nl moeten we hem nog herconfigureren. Hiervoor draaien we het commando `dpkg-reconfigure exim4-config` voor een GUI. Alles mag default worden gelaten, behalve:
* General type of mail configuration: mail sent by smarthost; received via SMTP or fetchmail. Dit moet omdat ziggo blijkbaar alle uitgaande connecties op poort 25 (SMTP) blokkeert. Mits je het via hun doet dan relayen ze wel je mail. Om dus hun SMTP server als relay te gebruiken: 
* IP address or host name of the outgoing smarthost: smtp.ziggo.nl
* System mail name: volantica.nl

* Split configuration into small files: Yes. Deze laatste optie is nodig voor Mailman

Als je je configuratie hebt gewijzigd, doen we het volgende om de configuratie in te laten gaan:
* `sudo update-exim4.conf` (een uitvoerbaar commando) om een config file te maken die exim snapt
* `sudo service exim4 restart` om exim opnieuw op te starten


