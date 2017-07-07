Er bestaan meerdere protocollen om te verifieren dat mails inderdaad van en voor de goede persoon zijn. Deze worden gebruikt voor oa spam filtering, dus het is handig als deze bij ons goed geconfigureerd staan. 

## SPF
SPF staat voor Sender Policy Framework. Als een mailprovider een mail ontvangt, staat hierin een zenderdomein en een zender IP. De mailprovider doet vervolgens een DNS request naar het domein, om te vragen of het okee is als dit IP namens het domein een mail verstuurd. 

Het enige wat hiervoor moet worden ingesteld is deze DNS request. Dit moet bij transip, waar we ons domein hebben gekocht. Het gaat om een TXT request naar volantica.nl, die er op dit moment zo uit ziet:
`v=spf1 a mx ip4:83.84.37.52 a:smtpq1.tb.mail.iss.as9143.net a:smtpq2.tb.mail.iss.as9143.net a:smtpq3.tb.mail.iss.as9143.net a:smtpq4.tb.mail.iss.as9143.net a:smtpq5.tb.mail.iss.as9143.net a:smtpq6.tb.mail.iss.as9143.net ~all`
In woorden betekent dit het volgende: 
* We gebruiken spf versie 1
* De IP's die een `a` of een `mx` request op dit domein opleveren zijn gemachtigd om mail te versturen
* Het IP 83.84.37.52 is gemachtigd mail te versturen
* De volgende 6 domeinen zijn gemachtigd mail te versturen: `smtpq*.tb.mail.iss.as9143.net`. Dit zijn de IP's die smtp.ziggo.nl gebruikt om te versturen. Aangezien wij deze gebruiken als relay, moet die gerechtigd zijn namens ons te verzenden.

Zie verder [hier](https://debian-administration.org/article/719/Avoiding_mail-spoofing_with_SPF). Er kan **48 uur** overheen gaan voordat SPF werkt.

## DKIM
Deze is lastiger op te zetten. [Dit](https://debian-administration.org/article/718/DKIM-signing_outgoing_mail_with_exim4) is een goeie tutorial, met [deze](https://blog.wturrell.co.uk/cant-get-exim4-to-dkim-sign-outgoing-mail/) en [deze](https://warlord0blog.wordpress.com/2016/10/13/exim4-dkim-smarthost/) sidenote.

Vervelende is alleen dat DKIM voor mailinglijsten niet volledig werkt - google accepteert het met 'neutral'. Elk bericht gestuurd naar onze mailinglijsten is verpakt met DKIM - dat betekent dat de contents van het bericht daarmee vaststaan. Echter wijzigt Mailman het onderwerp, en voegt bijvoorbeeld een footer toe. Nu is de DKIM van de persoon die het originele bericht verstuurde kapot. Daarna voegt Exim weer een DKIM verpakking toe, maar het onderliggende pakket wordt ook gecheckt en die is in dit geval stuk. Meer uitleg [hier](https://wiki.list.org/DEV/DKIM) - blijkbaar is het verwijderen van de DKIM headers van originele berichten ook verkeerd.

## DMARC
DMARC is een protocol wat aan het domein van het 'From'-adres vraagt of de domeinen die het bericht hebben verzonden daar toestemming voor hebben. Aangezien mailinglijsten berichten 'forwarden' zal dit niet werken voor ons. Het bericht wat je ontvangt is namelijk 'From:auteur@*mail.com' maar gestuurd vanaf het domein volantica.nl. Blijkbaar heeft yahoo hierbij nu een reject ingesteld, in welk geval mensen automatisch zullen worden gekicked van de lijst omdat alle andere subscribers het bericht niet accepteren. Lees meer [hier](https://wiki.list.org/DEV/DMARC)

## TLS
TLS is een protocol voor beveiligde verbindingen tussen MTA's. Dit betekent dat de inhoud van je mail ge-encrypt wordt verzonden. De verzender initieert deze beveiligde verbinding, en exim ondersteunt standaard het ge-encrypt ontvangen. Ge-encrypt verzenden opzetten staat [hier](http://pkg-exim4.alioth.debian.org/README/README.Debian.html#TLS) uitgelegd, met [hier](https://www.marcus-povey.co.uk/2015/04/16/configuring-starttls-in-exim/) een test (uiteindelijke werkende commando was `swaks -tlso -f root@volantica.nl -t <email> -s smtp.ziggo.nl`).

TLS werkt op de server voor het verzenden, echter wordt onze mail gerelayed door `smtp.ziggo.nl`. Deze versturen hun mail wel geencrypt maar ontvangen het alleen ge-encrypt als je inlogt. Om dit te fixen met exim heb ik de stappen [hier](https://askubuntu.com/questions/167043/how-do-i-configure-exim4-to-send-mail-through-a-password-protected-ssl-smtp-mail) gevolgt. Dat werkte bijna, het probleem zat hem in dat de 'fully qualified hostname' van `smtp.ziggo.nl` eigenlijk `smtp.mail.gtm.iss.as9143.net` was, dus zo moet hij in `/etc/exim4/passwd.client`. Voor debuggen: zie [hier](http://martin-denizet.com/exim4-not-sending-authentication-to-a-remote-smarthost-smtp/)
