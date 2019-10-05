# principe:

C'est le point de départ de l'installation: il faut un endroit où sont __centralisés les équipements réseaux et multimédias 'techniques' de la maison__: box internet, switch, serveurs, etc... Le top est d'avoir une armoire réseau dédiée pour héberger tout ce petit monde.

![vue générale de l'armoire réseau](reseau/armoire_reseau_vue_generale.jpg)

# choisir l'emplacement

L'emplacement est crucial et dépend fortement de la topologie de votre maison ; les critères principaux:
* avoir une alimentation électrique
* pouvoir tirer une ligne jusqu'au point d'arrivée de la ligne téléphone / fibre.
* pouvoir tirer des cables vers le tableau électrique de la maison, car:
    * c'est bien souvent de là que partent la plupart des gaines qui permettront d'accèder aux pièces de la maison
    * on pourra installer un module de téléinformation sur le compteur électrique pour faire un relevé temps-réel de la consommation
* un endroit pas trop excentré si on planifie l'utilisation d'un réseau domotique sans fil (zwave, zigbee, ...) pour les problématiques de portées.
* protégé des hautes températures en été.
* loin des espaces de vie pour que le bruit généré par les équipements ne soit pas un problème.

Personnellement, l'armoire réseau a trouvé sa place dans la buanderie. une grosse gaine technique passe dans le vide-sanitaire et rejoint: le tableau électrique, la ligne fibre, plus différents points de la maison cablés en ethernet.

# le matériel

## la boite et la base:

* l'armoire est une 19 pouces 9 unités (aka. 9U) SOHORack RackMatic [106€ chez amazon](https://www.amazon.fr/gp/product/B00O95JW3I) ; on peut faire sans pour moins cher (genre avec un hack de meuble ikea), mais c'est plus propre, plus solide ... et j'avais envie de monter au moins une fois dans ma vie une vraie armoire réseau.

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

## l'arrivée fibre

Le boitier d'arrivée de la fibre optique de la maison se situe près du tableau électrique. J'ai tiré une gaine dédiée à la fibre entre le boitier fibre et l'emplacement de l'armoire réseau (gaine de 20mm minimum, pour que les prises optiques, déjà serties, puissent passer dedans quand on tire la fibre).

Entre ce boitier et la box internet située dans l'armoire réseau, j'ai donc installé une fibre (on appelle ça une 'jarretière' de 10 mètres ; 

![jarretière fibre](reseau/point_optique.jpg)
- en 1: l'arrivée de la fibre depuis la rue
- en 2: le départ de la jarretière vers l'armoire réseau

Il existe différents types de prises ; dans mon cas (abonnement Free Fibre, déploiement de la zone faite par Orange), le cable est du type [SC/PC SC/APC simplex monomode 9/125](https://www.amazon.fr/gp/product/B00PX10ESO/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1), environ 20€ chez Amazon.

![jarretière fibre](reseau/jarretiere_fibre.png)


## l'onduleur (APC UPS BX950U-FR)

![onduleur](img/onduleur_apc_950va.png)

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

![switch_tp_link](img/switch_tp_link.jpg)

 * 16 ports, parce qu'on a (très) vite fait d'avoir un besoin supérieur à ce qu'on avait prévu au départ.

 * administrable: permet de créer des VLANs, soit des sous-réseaux parfaitements étanches les des autres pour garantir la sécurité des équipements critiques de la domotique. Ainsi les équipements critiques (caméra, serveur domotique, etc...) peuvent se situer sur un sous réseau en totale autarcie

 * ce switch n'est pas PoE (aka. power over ethernet): j'ai bien certains périphériques qui sont alimentés via les câbles réseau (caméras, borne WiFi), mais je le fais par une méthode plus simple, plus souple et beaucoup moins coûteuse en réutilisant une partie des fils des cables pour y injecter l'alimentation.

## le serveur domotique (Z83II):

![serveur domotique z83ii](img/z83ii.jpg)

C'est un mini-serveur à base de processur Intel Atom z8350. Il:
* gère tout le(s) logiciel(s) de domotique
* gère les 5 caméras, leur détection de mouvement (via le logiciel [motion](https://doc.ubuntu-fr.org/motion))
* est bien fourni: 2Go de RAM, 32Go de disque SSD, WiFi, Bluetooth, Ethernet gigabit, USB3, etc...
* une licence Windows 10 est fournie, mais chez moi, ça tourne sous linux (debian). What else ?

Plus d'infos [ici](serveur_domotique)

## le cable réseau:

![touret cable ethernet](reseau/touret_cable_ethernet.png)

Il servira à connecter l'ensemble de vos équipements informatiques de la maison.
En un mot comme en 100: prenez du bon câble. 

Le câble réseau peut également servir à alimenter les périphériques que vous voulez connecter. D'une part cela permet d'alimenter des périphériques où il n'y a pas de courant disponible à proximité (par exemple une caméra installé sous le toit) ; d'autre part si l'alimentation est faite depuis votre armoire réseau et que celle-ci dispose d'un onduler, cela permet d'avoir des périphériques qui continuent de fonctionner même en cas de coupure de courant.

Plus d'informations sont disponible sur la page: [câble réseau](cable-reseau)

## le point d'accès WiFi:

![xiaomi mi router 3](reseau/mi_router_3.png)

Les box internet proposées par les fournisseurs d'accès proposent désormais toutes une fonctionnalité de point d'acès WiFi. Mais dans le cadre d'une installation de la box dans une armoire réseau, cette fonctionnalité ne suffit plus. En effet:
- l'armoire réseau sera installée idéalement dans un endroit en dehors des pièces de vie, pour éviter les nuisances sonores et pour être là où partent les câbles réseaux (et autre) qui partent vers les différentes pièces de la maison. Cette situation excentrée ne sera pas idéale en terme de portée du signal WiFi.
- une armoire réseau est une boite métallique ; selon le principe de la Cage de Faraday, enfermer sa box dedans c'est s'assurer que les ondes auront beaucoup de mal à sortir de ladite boite, et donc la portée du réseau sera plus que médiocre.

La solution est donc d'avoir un point d'accès WiFi séparé, en remplacement du WiFi proposé par la box.

J'ai opté pour un routeur WiFi [Xiaomi Mi router 3](https://www.amazon.fr/Xiaomi-xirouter3-Routeur-128-Go-couleur/dp/B074GYTSKB/ref=sr_1_4?__mk_fr_FR=%C3%85M%C3%85%C5%BD%C3%95%C3%91&keywords=xiaomi+mi+router&qid=1563100066&s=gateway&sr=8-4), mais de nombreuses marques proposent différents modèles en fonction des besoins.

Ce routeur est installé chez moi dans l'entrée de la maison, et l'ancienne prise murale pour le téléphone a été remplacée par un (en fait deux) câble réseau + prise RJ45 qui retourne(nt) vers l'armoire réseau. 
Cerise sur le gâteau: non seulement la routeur est connecté à l'armoire via le câble réseau, mais son alimentation également ; cela m'assure que même en cas de coupure de courant, l'onduleur de l'armoire réseau prendra le relais, et le réseau WiFi restera opérationnel.

# photos

### L'armoire réseau installée dans la buanderie

Dans mon caas, je voulais installer l'armoire sur un mur où passaient déjà le réseau de tuyaux du chauffage central.
Il a donc fallu fabriquer un support sur mesure en métal pour "décoller" l'armoire d'une quinzaine de cm du mur.

![plan 3d support armoire réseau](img/plan_support_armoire_3d.png)

Son intégration sur le mur:

![plan 3d support armoire réseau](img/plan_support_armoire_dans_environnement.jpg)

Le résultat une fois installé:

![vue générale de l'armoire réseau](img/armoire_vue_generale.jpg)

En détail:
![vue générale de l'armoire réseau](reseau/armoire_reseau_vue_generale.jpg)

On voit sur le côté l'écran d'appoint qui sert pour une réinstallation ou en cas de souci tel que je n'arriverais pas à accéder à une machine depuis le réseau.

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
