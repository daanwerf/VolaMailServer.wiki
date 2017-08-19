Als MLM (mailing list manager) willen we Mailman 3 gebruiken (list.org, documentatie op http://mailman.readthedocs.io/en/latest/README.html)

## Installeren
Installatie manual [hier](http://mailman.readthedocs.io/en/latest/src/mailman/docs/install.html) mist een vrij belangrijke stap bij het installeren: nadat je de repo hebt gecloned, moet je setup.py uitvoeren. Dit moet met python3. Indien je de error `ImportError: No module named 'setuptools'` krijgt, mis je wat python3 extensies die mailman nodig heeft. [Hier](https://packaging.python.org/tutorials/installing-packages/) zijn instructies om setuptools te installeren - als pip niet geinstalleerd is, volg deze [instructies](https://packaging.python.org/guides/installing-using-linux-tools/#installing-pip-setuptools-wheel-with-linux-package-managers).

Als setup.py werkt (test dmv `python3 setup.py --help`), kun je mailman bouwen en installeren. Dit doe je met:
`sudo python3 setup.py build` en vervolgens `sudo python3 setup.py install`. Dit duurt eventjes - als dit voltooid is zou je met `mailman info` kunnen checken of hij succesvol is geinstalleerd.

## Instantie van mailman opzetten
Er kunnen verschillende mailman instanties op één server draaien. Het commando `mailman` zet een instantie op in het huidige working directory, **deze maakt dus allemaal mappen aan**. Een logische plek voor een mailman instantie is bijvoorbeeld `/var/lib/mailman`. Navigeer daarheen, en run `mailman info` om de instantie op te zetten. Run hem nogmaals om te zien waar de config van mailman staat. Als je klaar bent met opzetten doe je `mailman start` om de service te laten draaien.

## Mailman & Exim
Om Mailman te kunnen laten praten met Exim moeten we wat configs aanpassen, zie [hier](https://mailman.readthedocs.io/en/latest/src/mailman/docs/mta.html). Zowel de mailman config als de exim4 config moeten worden aangepast. De guide vertelt hoe het moet met een split-file config van exim, dus zorg dat exim zo is geconfigureerd (zie ook de wikipagina over Exim).

## Mailman CLI
Bepaalde functies moet je importeren, anders gaat de hele tutorial mis. Zie [hier](http://mailman.readthedocs.io/en/latest/src/mailman/docs/install.html)

## Lijsten maken/bewerken
Belangrijk is dat als je `mailman` runt, je working directory correct moet zijn! Navigeer eerst naar `/var/lib/mailman`. `mailman help` geeft een lijst met mogelijke commando's, handige zijn bijvoorbeeld:
* `mailman lists` print een lijst met alle mailinglijsten
* `mailman members -h` print mogelijke commando's om lijsten te beheren; zo is het mogelijk om te printen wie er in de lijst zit en om mensen toe te voegen