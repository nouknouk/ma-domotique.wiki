# téléinformation

![module teleinfo USB GCE electronics](img/module_teleinfo_usb.jpg)

Afin de connaître la consommation EDF de l'ensemble de la maison, j'utilise un module dit de 'téléinformation'. C'est un tout petit boitier (techniquement une simple interface série vers USB) qu'on branche d'un côté sur le compteur EDF et de l'autre sur une prise USB d'un ordinateur.

On peut le fabriquer soit même pour une poignée d'euros (le prix de quelques composants de base), ou en acheter un 'tout fait', par exemple [chez GCE Electronics](http://gce-electronics.com/fr/usb/655-module-teleinfo-usb.html), pour 20€ à 30€. C'est cette seconde option que j'ai retenu.

Le branchement côté compteur se fait via deux fils type cable téléphonique. Dans mon cas j'ai utilisé un cable ethernet que j'avais déjà tiré juste à côté, dont deux brins servaient pour apporter la ligne téléphonique jusqu'à l'armoire réseau (tu temps de l'ADSL). 
La communication se fait sans problème chez moi, avec une longueur de (bon) câble ethernet de 8 mètres environ ; faites attention néanmoins à la qualité de votre cable, d'autres ont déjà eu des soucis dans le passé.

![branchement module téléinfo sur compteur EDF](img/branchement_teleinfo.jpg)

Côté branchement USB, le périphérique est vu par l'ordinateur comme un simple port série sur lequel le compteur envoie en permanence différentes informations. Avec un simple logiciel de type terminal, on peut lire les informations ainsi récupérées:

- ACDO : identifiant du compteur
- OPTARIF : option tarifaire (en gros, quel est l’abonnement)
- ISOUSC : intensité maximale définie par l’abonnement
- BASE : compteur Wh si abonnement basique (compteur bleu)
- HCHC : compteur Wh pendant les heures creuses si abonnement heures pleines/creuses
- HCHP : compteur Wh pendant les heures pleines si abonnement heures pleines/creuses
- EJP HN : compteur Wh pendant les heures pleines si abonnement EJP (Effacement des Jours de Pointe)
- EJP HPM : compteur Wh pendant les heures de pointe mobile si abonnement EJP
- BBR HC JB : compteur Wh pendant les heures creuses bleus si abonnement tempo
- BBR HP JB : compteur Wh pendant les heures pleines bleus si abonnement tempo
- BBR HC JW : compteur Wh pendant les heures creuses blancs si abonnement tempo
- BBR HP JW : compteur Wh pendant les heures pleines blancs si abonnement tempo
- BBR HC JR : compteur Wh pendant les heures creuses rouges si abonnement tempo
- BBR HP JR : compteur Wh pendant les heures pleines rouges si abonnement tempo
- PEJB : préavis EJP si abonnement EJP
- DEMAIN : couleur du lendemain si abonnement tempo
- PTEC : période tarifaire en cours
- IINST : intensité instantanée en Ampères arrondie à l’entier près
- ADPS : avertissement en cas de dépassement de puissance souscrite
- IMAX : intensité maximale mesurée historique (votre record de consommation quoi!) en Ampères
- PAPP : puissance apparente en Watts
- HHPHC : groupe horaire si abonnement heures pleines/creuses ou tempo
- MOTDETAT : mot d’auto-contrôle du compteur
 
