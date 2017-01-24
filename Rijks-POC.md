# HTTPS

![](http://i.imgur.com/3Y3BOAB.png)

Zoals te zien is aan het groene slotje naast de url is het met gelukt om het verkeer tussen client en server te versleutelen. Ik heb hiervoor gebruik gemaakt van een certificaat van [Let's Encrypt](https://letsencrypt.org). Let's Encrypt is een _Certificate Authority_ die een manier biedt om programmaticaal certificaten aan te vragen en meteen te kunnen gebruiken. Een enorm bijkomend voordeel is dat ze deze service gratis aanbieden. Let's Encrypt biedt een software client die het nog makkelijker maakt om zo'n certificate aan te vragen; `letsencrypt`.

> Ik draai de app op een Ubuntu 16.04 server met daarover Nginx om een reverse proxy op de port van de Express app te zetten.

Ik heb Nginx zo geconfigureerd dat hij standaard alle requests die binnenkomen via HTTP (op port 80) worden ge-redirect naar de beveiligde SSL verbinding op 443.

## Diffie-Hellman key exchange
Naast alleen het toevoegen van een certificaat kun je je encryptie te verbeteren door je Diffie-Hellman Group te versterken. Met deze groep wordt de eerste communicatie tussen client en server gecheckt en versleuteld, wat man-in-the-middle-attacks doet voorkomen. Een goeie korte uitleg over het basis principe is te vinden op, [jawel, Wikipedia](https://en.wikipedia.org/wiki/Diffie–Hellman_key_exchange#General_overview).

## HTTP Strict Transport Security (HSTS)
HSTS is een opt-in beveilingsmaatregel waarmee een webserver aan een browser kan laten weten alleen de beveiligde verbinding te vertrouwen. Zodra een browser die deze functie ondersteund deze melding krijgt (via een response header), zal de browser voorkomen dat er communicatie plaatsvindt over HTTP en zal standaard alle requests over HTTPS blijven sturen. Een aantal voorbeelden waarbij dit de beveiliging helpt:

* HSTS verandert alle HTTP requests naar HTTPS requests (net als Nginx, maar dan client-side al)
* HSTS verandert automatisch alle urls naar externe bronnen naar HTTPS
* HSTS voorkomt dat tussenpersonen het certificaat kunnen overschrijven

## Resultaat

![](http://i.imgur.com/HzqIUtK.png)