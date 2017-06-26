Postorius is een Django app. Wij maken een Django project die de Postorius app gebruikt om mailinglijsten te wijzigen e.d..

## Postorius installeren
Om Postorius te installeren volgen we de stappen [hier](http://postorius.readthedocs.io/en/latest/setup.html). Het eerste commando installeert postorius als python package. Het commando daarna hebben we ook nodig, deze cloned namelijk een `example_project` die we gebruiken als basis voor ons project.

Om te testen of het gelukt is kunnen we de stappen [hier](http://postorius.readthedocs.io/en/latest/development.html) onderaan volgen. Als het goed is draait mailman nu op de server. Deze draait een API bloot op poort 8001. 

## WSGI installeren
Onze webserver is Apache. Deze moet de Python scripts die de sites serveren kunnen lezen en begrijpen, daarvoor gebruiken we WSGI (Web Server Gateway Interface). Dit is een framework dat apache laat praten met verschillende talen waaronder Python. Het installeren gaat als volgt:
* Check eerst of WSGI niet al geinstalleerd is met `sudo a2enmod wsgi`. WSGI is een soort plugin voor apache, die moet wel geenabled zijn. Als je de error `ERROR: Module mod-wsgi does not exist!` krijgt, dan:
* Voer de volgende commando's uit:
```
sudo apt-get install libapache2-mod-wsgi
sudo a2enmod wsgi
sudo service apache2 restart
```

## Project aanmaken

