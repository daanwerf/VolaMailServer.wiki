Postorius is een Django app. Wij maken een Django project die de Postorius app gebruikt om mailinglijsten te wijzigen e.d..

## Postorius installeren
Om Postorius te installeren volgen we de stappen [hier](http://postorius.readthedocs.io/en/latest/setup.html). Het eerste commando installeert postorius als python package. Het commando daarna hebben we ook nodig, deze cloned namelijk een `example_project` die we gebruiken als basis voor ons project.

Om te testen of het gelukt is kunnen we de stappen [hier](http://postorius.readthedocs.io/en/latest/development.html) onderaan volgen. Als het goed is draait mailman nu op de server. Deze draait een API, en stelt deze lokaal bloot op poort 8001. De default settings connecten op poort 9001, dus je moet `settings.py` nog even aanpassen. Het pakket 'mailmanclient' kan praten met deze API, en postorius is dus een visuele interface op mailmanclient. Het commando in de link lanceert alleen mailmanclient en geeft je vervolgens een CLI op deze API. Voor meer instructies voor mailmanclient, zie [hier](http://docs.mailman3.org/projects/mailmanclient/en/latest/src/mailmanclient/docs/using.html)

## WSGI installeren
Onze webserver is Apache. Deze moet de Python scripts die de sites serveren kunnen lezen en begrijpen, daarvoor gebruiken we WSGI (Web Server Gateway Interface). Dit is een framework dat apache laat praten met verschillende talen waaronder Python. Het installeren gaat als volgt:
* Check eerst of WSGI niet al geinstalleerd is met `sudo a2enmod wsgi`. WSGI is een soort plugin voor apache, die moet wel geenabled zijn. Als je de error `ERROR: Module mod-wsgi does not exist!` krijgt, dan:
* Voer de volgende commando's uit:
```
sudo apt-get install libapache2-mod-wsgi
sudo a2enmod wsgi
sudo service apache2 restart
```
* Bij de laatste stappen van de [deployment](http://postorius.readthedocs.io/en/latest/deployment.html#apache-with-mod-wsgi) kan je de volgende error krijgen: `CommandError: Can't find msgfmt. Make sure you have GNU gettext tools 0.15 or newer installed.`. Fix staat [hier](https://stackoverflow.com/a/25074840)

## Project aanmaken
Om te beginnen gebruikten we het example_project van postorius. De apache settings daarvoor zijn gebaseerd op [deze instructies](http://postorius.readthedocs.io/en/latest/deployment.html), waarbij de laatste commando's eerst moeten en de eerste van de twee commando's niet werkt. Uiteindelijke apache settings zijn ook nog aangepast op de settings die in de Django documentatie staan [hier](https://docs.djangoproject.com/en/1.11/howto/deployment/wsgi/modwsgi/) - de versie [hier](https://github.com/daanwerf/VolaMailServer/blob/525df5b2745c24ee5158991937a29d9b96a43271/configs/apache/https_vhost) werkte.