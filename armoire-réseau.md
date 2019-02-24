# principe:

C'est le point de départ de l'installation: il faut un endroit où sont __centralisés les équipements réseaux et multimédias 'techniques' de la maison__: box internet, switch, serveurs, etc... Le top est d'avoir une armoire réseau dédiée pour héberger tout ce petit monde.

# choisir l'emplacement

L'emplacement est crucial et dépend fortement de la topologie de votre maison ; les critères principaux:
* avoir une alimentation électrique
* avoir la possibiltié de tirer une ligne jusqu'au point d'arrivée de la ligne téléphone / fibre.
* avoir la possibilité de tirer des cables vers le tableau électrique de la maison, car:
    * c'est bien souvent de là que partent la plupart des gaines qui permettront d'accèder aux pièces de la maison
    * on pourra installer un module de téléinformation sur le compteur électrique pour faire un relevé temps-réel de la consommation
* un endroit pas trop excentré si on planifie l'utilisation d'un réseau domotique sans fil (zwave, zigbee, ...) pour les problématiques de portées.
* si possible le mettre dans un endroit pas trop sujet aux hautes températures en été.
* si possible le mettre dans un endroit loin des espaces de vie pour que le bruit généré par les équipements ne soit pas un problème.

Personnellement, l'armoire réseau a trouvé sa place dans la buanderie. une grosse gaine technique qui passe dans le vide-sanitaire me permet de rejoindre le tableau électrique, la ligne fibre, et différents points de la maison pour cabler en ethernet.

# le matériel

## la boite et la base:

* l'armoire 19 pouces 9 unités (aka. 9U) SOHORack RackMatic [106€ chez amazon](https://www.amazon.fr/gp/product/B00O95JW3I) ; on peut faire sans pour moins cher (genre avec un hack de meuble ikea), mais ça fait plus propre (et j'avais envie de monter au moins une fois dans ma vie une vraie armoire).

* un patch panel DeLOCK 43277 (pour monter les prises RJ45 dans l'armoire) ; [16.81€ chez Amazon](https://www.amazon.fr/gp/product/B00O290QH2)

* une multiprise rackable Ibiza LC806 ; [24€ chez Amazon](https://www.amazon.fr/gp/product/B007CDH5K6)

* des prises RJ45 femelle Keystone CAT 6a ; [envion 7€ l'unité chez Amazon](https://www.amazon.fr/gp/product/B014I1ZHPO)

* une étagère rackable Digitus ; [20 euros chez amazon](https://www.amazon.fr/gp/product/B002BALYP2)

* du câble réseau en CAT 7 ; [67€ les 100 mètres chez Amazon](https://www.amazon.fr/gp/product/B01L4664N0) (déjà plus de 150m tirés chez moi).

## les équipements:

* la box internet: une Freebox Révolution + fibre.

* un onduleur UPS BX950U-FR, 950VA ; [115€ sur amazon](https://www.amazon.fr/gp/product/B00T91RIWO)

* un switch 16 ports Gigabit ; [79.99€ sur amazon](https://www.amazon.fr/gp/product/B00DBRPKS6/)

* le serveur domotique, un mini-PC Z83II ; [80.10€ chez Gearbest](https://www.gearbest.com/tv-box-mini-pc/pp_562952.html)

* le serveur NAS / à tout faire: un mini-PC Shuttle XH61V que j'avais déjà avant, qui tourne sous Debian

* un vieil écran 19" de récup bien pratique quand on veut réinstaller quelque chose sans devoir déplacer un écran à côté de l'armoire ... ou l'inverse (gratuit ou <10€ sur leboncoin)


## la box internet (Freebox Révolution)

Chez moi, je roule avec Free. Chacun a évidemment ses préférences et tous les fournisseurs ne sont pas forcément disponibles à un endroit ou à un autre ; c'est particulièrement vrai pour les connexions fibre, ou dans certaines zones seul un seul fournisseur la propose.

Un point en faveur de Free néanmoins: c'est le seul fournisseur à ma connaissance qui permet d'avoir une adresse IP fixe ; c'est particulièrement utile quand on veut pouvoir accéder à distance à sa maison (et c'est un peu la base de la domotique).
Si on n'a pas d'IP fixe, on a évidemment d'autres solutions paliatives (cf. les 'DNS dynamiques') mais c'est moins pratique et moins robuste à mon goût.

## l'onduleur (APC UPS BX950U-FR)

Il dispose d'une batterie et permet de garantir le fonctionnement de l'installation même en cas de coupure de courant. En particulier:

* le serveur domotique qui pourra prendre des décisions si la coupure s'éternise

* les autres équipements alimentés par les câbles réseau, en particulier:

    * les caméras
    * la borne WiFi de la maison
    * le système de sirènes pour l'alarme.
    * la box internet, pour pouvoir envoyer une notification quand une coupure survient

* cet onduleur dispose d'une prise USB pour le brancher sur un ordinateur ; cela permet de récupérer l'état de la charge de la batterie, la consommation de courant, le durée pendant laquelle la batterie pourrait prendre le relais, quand une coupure de courant survient, etc... bref ça permet de le 'domotiser'

* la capacité est extrimée en Volts.Ampère (VA) ; celui-là fait 900VA. Avec un cos-phi de 0.5, ça donne environ 450 Watts effectifs ; c'est plus que suffisant, voir même trop largement dimensionné. A titre de comparaison la conso normale de la baie dépasse rarement les 100 Watts.

* je l'avais eu beaucoup moins cher à l'époque (dans les 80€) en profitant d'une promotion ; on peut en trouver des moins puissants pour moins cher (ex: le 700VA) et largement suffisants.

## le switch (TP-Link TL-SG1016DE)

    * 16 ports, parce qu'on a (très) vite fait d'avoir un besoin supérieur à ce qu'on avait prévu au départ.

    * administrable: permet de créer des VLANs, soit des sous-réseaux parfaitements étanches les des autres pour garantir la sécurité des équipements critiques de la domotique. Ainsi les équipements critiques (caméra, serveur domotique, etc...) peuvent se situer sur un sous réseau en totale autarcie

    * celui-ci n'est pas PoE (aka. power over ethernet): j'ai bien certains périphériques qui sont alimentés via les câbles réseau (caméras, borne WiFi), mais je le fais par une méthode plus simple, plus souple et beaucoup moins coûteuse en réutilisant une partie des fils des cables pour y injecter l'alimentation.

## le serveur domotique (Z83II):

C'est un mini-serveur à base de processur Intel Atom z8350. Il:
* gère tout le(s) logiciel(s) de domotique
* gère les 5 caméras, leur détection de mouvement (via le logiciel [motion](https://doc.ubuntu-fr.org/motion))
* est bien fourni: 2Go de RAM, 32Go de disque SSD, WiFi, Bluetooth, Ethernet gigabit, USB3, etc...
* une licence Windows 10 est fournie, mais chez moi, ça tourne sous linux (debian)

Sur le net, on voit très très souvent des solutions domotiques architecturées autour d'un raspberry pi. C'était mon cas au tout début et j'en suis très largement revenu ; j'en viens à déconseiller cette option désormais car:

* l'attrait principal d'un raspberry, c'est son prix affiché (35€) ; mais on oublie un peu trop vite tous les coûts cachés qui s'additionnent ensuite très, très rapidement: une carte SD, une alimentation digne de ce nom (3 amprères), on en viendra rapidement à ajouter un disque SSD ; on devra alors opter pour un hub USB auto-alimenté, etc... Dans les faits, les 80€ qu'on dépensera pour un mini-pc Atom seront bien vite dépassés avec un raspberry.

* un Atom, c'est un CPU Intel, avec une architecture x86 ; c'est plus compatible que n'importe quelle autre architecture pour installer n'importe quel logiciel/firmware un tant soit peu exotique, comparé à de l'ARM

* un raspberry qui tourne sur une carte SD, c'est la __certitude absolue__ que votre carte SD va finir par cramer et votre système domotique tomber en rade dans 12 à 18 mois maximum. Une carte SD n'est pas du tout prévue pour servir de disque dur, les écritures incessantes dessus vont la tuer très rapidement.

* le raspberry est limité en ce qui concerne l'alimentation des périphérique USB qui sont branchés dessus ; j'en ai fait l'expérience en perdant des journées entières à le comprendre, lorsque ma clef USB zwave semblait fonctionner mais avait de gros problèmes de portées ; en fait c'était le raspberry qui était incapable de lui fournir assez de jus, malgré une alimentation du raspberry 'officielle' et dimensionnée comme il fallait.

## le cable réseau:

Bobine 100 m Gigabit cuivre, sans halogène Câble Ethernet Cat 7 1000 MHz ; [63€ les 100 mètres chez Amazon](https://www.amazon.fr/gp/product/B01L4664N0)

En un mot comme en 100: prenez du bon câble. Les facteurs importants sont:
* la section des fils qui le composent, notés an AWG (plus l'AWG est petit plus le fil est gros, donc mieux c'est)
* le type blindage 

Certains câbles supportent de hautes fréquences, permettant d'y faire passer le signal TNT (<= 900Mhz), voir satellite (<=3GHz) ; le miens est éligible TNT à priori, je n'ai pas eu (encore) l'occasion de tester.

Et les mètres défilent vite ; j'en suis à 150 mètres de cable tirés dans la maison.

# photos

### L'armoire réseau installée dans la buanderie
On voit sur le côté l'écran d'appoint qui sert pour une réinstallation ou en case de souci tel que je n'arriverais pas à accéder à une machine depuis le réseau.

![vue générale de l'armoire réseau](reseau/armoire_reseau_vue_generale.jpg)

### Le départ des cables ethernet 
Ils partent de l'armoire réseau (haut de la photo) vers le vide sanitaire (mur)
On aperçoit également une gaine supplémentaire installée pour la jarretière fibre.

![depart cables ethernet](reseau/depart_cables_vers_vide_sanitaire.jpg)

### Le tableau électrique. 

On aperçoit notamment:
* l'arrivée des cables réseaux de la buanderie et qui repartent vers les gaines alimentant différentees pièces de la maison)
* un cable splitté en deux: 
    * deux brins vont au port du compteur électrique pour le relevé temps réel de la consommation EDF
    * deux autres brins sont connectés à la prise téléphonique (DTI) (utile au temps révolu de l'ADSL).
* la jarretière optique qui se connecte au point de terminaison optique installé par l'opérateur.

![le tableau électrique](reseau/cables_tableau_electrique.jpg)
