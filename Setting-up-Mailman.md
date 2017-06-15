Als MLM (mailing list manager) willen we Mailman 3 gebruiken (list.org, documentatie op http://mailman.readthedocs.io/en/latest/README.html)

## Installeren
Installatie manual [hier](http://mailman.readthedocs.io/en/latest/src/mailman/docs/install.html) mist een vrij belangrijke stap bij het installeren: nadat je de repo hebt gecloned, moet je setup.py uitvoeren. Dit moet met python3. Indien je de error `ImportError: No module named 'setuptools'` krijgt, mis je wat python3 extensies die mailman nodig heeft. [Hier](https://packaging.python.org/tutorials/installing-packages/) zijn instructies om setuptools te installeren - als pip niet geinstalleerd is, volg deze [instructies](https://packaging.python.org/guides/installing-using-linux-tools/#installing-pip-setuptools-wheel-with-linux-package-managers).

Als setup.py werkt (test dmv `python3 setup.py --help`), kun je mailman bouwen en installeren. Dit doe je met:
`sudo python3 setup.py build` en vervolgens `sudo python3 setup.py install`. Dit duurt eventjes - als dit voltooid is zou je met `mailman info` kunnen checken of hij succesvol is geinstalleerd.
