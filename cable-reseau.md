## qu'est-ce qu'un cable réseau

C'est ni plus ni moins qu'une gaine souple renfermant 8 fils, qu'on regroupé généralement par deux ; on parle donc de "4 paires" de fils. L'exemple le plus courant est le cable d'arrivée du téléphone qu'on retrouve dans chaque maison.

![schema contenu cable ethernet](reseau/cable_ethernet.png)

## les blindages, les catégories ?

Un blindage permet au cable de ne pas subir d'interférences électromagnétiques venant de l'extérieur, qui pourrait perturber la bonne transmission des données. Si les cables téléphoniques de l'époque n'étaient pas blindés, les câbles d'aujourd'hui doivent offrir une qualité de transmission des informations d'une grand fiabilité pour pouvoir atteindre des débits jusqu'à 10Gbits/s.
A cet effet, il existe différents tpyes de blindage, et chacun leur dénomination (parfois un peu floue).

![schema contenu cable ethernet](reseau/cable_blindages.png)

Par ordre croissant de qualité de blindage, on a:

* UTP (ou U / UTP) Aucun blindage. C'est l'équivalent du bon vieux câble téléphonique **déconseillé**
* FTP (ou F / UTP) Blindage de la gaine par une feuille d'aluminium, sans blindage individuel de chaque paire; c'est **le plus répandu** mais ses capacités restent limitées à des transfers de 1Gb/s (soit 120Mo / sec) ; on parle de _cat 5_ ou _cat 5e_ ; il ne sera pas éligible au 10Gb/s.
* STP (ou U / FTP) Chaque paire de fil est blindée par une feuille d'aluminium, mais pas de blindage global de la gaine.
* SFTP (ou S / FTP, ou SSTP) chaque paire de fil est blindée par une feuille d'aluminium, et la gaine est blindée par une tresse de filaments. **On rentre dans les câbles éligibles dit de cat 7 et éligibles au 10Gb/s** (soit 1.2Go / sec) ; c'est l'avenir.

* FFTP (ou F / FTP): chaque paire de fil est blindée par une feuille d'aluminium, et la gaine aussi est blindée par une feuille d'aluminium ; c'est le top.


## quelle section des fils ?

La section des fils dans un cable réseau est le plus souvent exprimée au moyen de l'unité AWG suivi d'un nombre, par exemple `AWG 24`. Cette unité est un peu particulière, car plus le nombre est petit, plus le cable est gros, et donc mieux c'est.

- **AWG 20**: diamètre: 0,8120mm ; résistance: 34,5 ohm/km
- **AWG 21**: diamètre: 0,7230mm ; résistance: 44,0 ohm/km
- **AWG 22**: diamètre: 0,6440mm ; résistance: 54,8 ohm/km
- **AWG 23**: diamètre: 0,5730mm ; résistance: 70,1 ohm/km
- **AWG 24**: diamètre: 0,5110mm ; résistance: 89,2 ohm/km
- **AWG 25**: diamètre: 0,4550mm ; résistance: 111,0 ohm/km
- **AWG 26**: diamètre: 0,4050mm ; résistance: 146,0 ohm/km

Le diamètre est d'autant plus important si vous envisagez d'utiliser les cables pour faire transiter non seulement des données sur le réseau, mais en profiter aussi pour alimenter certains objects (point d'accès wifi, caméra, ...)
A ce titre, prendre de l'AWG 23 me semble être un minimum.

## quel cable réseau choisir ?

Personellement, j'ai opté pour du câble catégorie 7, S/FTP en AWG 23, 1000MHz [63€ les 100 mètres chez Amazon](https://www.amazon.fr/gp/product/B01L4664N0).

Et les mètres défilent vite ; j'en suis à 150 mètres de cable tirés dans la maison.


![touret_cable_ethernet](reseau/touret_cable_ethernet.png)

## utiliser un seul cable pour deux fonctions:

Un cable est donc composé de 4 paires de fils. Cest 4 paires sont requises quand on veut une connexion réseau d'1Gb/sec (soit environ 125 méga octets par seconde, un octet étant composé de 8 bits), voir 10GB/sec.
**Si on se restreint à une connectivité de 100Mb/s (soit 12 Mo/sec), 2 paires sont suffisantes sur les 4.**

Pour connecter un ordinateur ou un point d'accès WiFi au réseau, avoir 1Gb/s ou plus est nécessaire pour être confortable. Mais ce n'est pas le cas de certains périphériques, comme par exemple pour les caméras, voir d'une box TV qui se satisferont pleinement de quelques (dizaines de) Mb/s.
Quand on est en rénovation et qu'on est limité par la place disponible dans les gaines pour tirer des câbles réseau, il devient alors intéressant d'utiliser les 4 paires d'un cable non plus pour une seule prise réseau, mais pour:
- une prise réseau 100Mb/s (2 paires) + une seconde prise réseau 100Mb/s (2 autres paires)
- une prise réseau 100Mb/s (2 paires) + une ou deux paires pour faire transiter du courant pour alimenter un périphérique.

## un seul cable pour 2 x données

Comme dit précédemment, on peut séparer les 4 paires d'un câble ethernet pour deux prises réseau (2 x 2 paires), en acceptant que chacune d'elle sera limitée à un débit de 100Mb/s (environ 12Mo/s).

C'est particulièrement pratique quand vous désirez installer plusieurs prises réseau à un endroit mais que vous n'avez qu'une gaine disponible pour faire passer un unique cable.

Il existe des adaptateurs simple et très bon marchés pour faire ce genre de 'split' ; on en trouve pour une poingée d'euros chez Amazon ou Aliexpress, et sous différentes formes:

![schema contenu cable ethernet](reseau/ethernet_splitter_1.png) ![schema contenu cable ethernet](reseau/ethernet_splitter_2.png)

## un seul cable pour données + courant

Le fait d'injecter du courant en plus de données dans un câble réseau est communément appelé du "Power over Ethernet", abrégé en PoE.

Il existe deux grandes façons d'injecter du courant en plus des données dans un câble:
- le PoE dit 'passif', qui utilise une partie des fils pour les données (2 paires), une autre partie pour le courant (souvent les 2 autres paires)

    * avantage: peu couteux, on peut le faire avec de simples câbles adapateurs
    * désavantage: limite les données à 100Mb/s ; chute de tension.

- le PoE dit 'actif' qui utilise l'ensemble des fils à la fois pour le courant et les données, mixés ensembles

    * avantage: on peut garder un débit à 1Gb/s
    * désavantage: cela se fait avec des équipements PoE dédiés, plus chers.

### le PoE passif 

C'est l'usage idéal quand on veut par exemple brancher une caméra au réseau, et:
- qu'on n'a pas de courant à proximité
- et/ou qu'on veut alimenter la caméra depuis l'armoire réseau qui -elle- est équipée d'un onduleur pour résister aux coupures de courant.

Il existe des adaptateurs tout faits et peu chers pour -d'un côté- injecter le courant et les données dans un seul câble et -à l'autre bout- re-séparer les données du courant. Le principe: 2 paires (les fils 1,2,4 et 6) sont utilisés pour les données (à 100Mb/s) et les deux autres paires servent à l'alimentation (par exemple les fils 4 et 5 pour le 'plus' et les fils 7 et 8 pour le 'moins'). Cette méthode est souvent appelée PoE (pour 'Power over Ethernet') passif

![schema contenu cable ethernet](reseau/poe_passif_splitter_1.png)

Un petit tour sur Aliexpress permet d'acheter ce genre d'adaptateur [pour environ 2€ la paire](https://www.aliexpress.com/wholesale?catId=0&initiative_id=SB_20190713053602&SearchText=ethernet+splitter).

### Attention à la chute de tension

La finesse des fils d'un cable réseau et donc leur résistance fera que la tensions (en volts) qu'on injecte d'un côté sera atténuée, et peut s'avérer insuffisante à l'autre bout. Ce phénomène s'appelle la 'chute de tension'.

La méthode de calcul est la suivante: `U = R * I`, avec:
- U = chute de tension en volts
- R = résistance du câble, en fonction de sa longueur
- I = intensité (en Ampères) consommée par le phériphérique

Exemple concret:
- longueur du câble: 30 mètres
- alimentation via une seule paire de fils (un fil pour le moins, un fil pour le plus)
- diamètre des fils: AWG 23, ce qui donne une résistance de 70,1 ohm/km (cf. paragraphe précédent).
- alimentation d'une caméra: 12 volts, 1.5 ampères.

Avec 30 mètres de cable AWG23, on a donc une résistance de 70.1 * 0.030 = 2.1 volt pour chaque ampère consommé par la caméra. La chute de tension totale sera donc de 2.1 * 1.5 = 3.15 volts. Donc **si vous injectez du 12 Volts en entrée vous ne récupérerez que 8.85 volts au niveau de la caméra, ce qui sera probablement en dehors de sa plage de tolérance, et elle ne fonctionnera pas**. Vous devrez alors:

- soit utiliser un cable avec des fils de plus forte section (AWG 22, ...)
- soit utiliser non pas une seule paire de fils, mais deux (cas des adaptateurs ci-dessus)
- soit injecter 15 volts au lieu de 12 volts en entrée pour récupérer 12 volts en sortie.

### le PoE actif

Elle répond à la norme 802.3, et existe en plusieurs déclinaisons:
- le 802.3af, dit PoE
- le 802.3a**t**, dit PoE **plus**

Vous trouverez dans le commerce:
- des switch réseau capable d'injecter du courant directement dans les prises réseau
- des périphériques réseau capables de s'alimenter via PoE: caméras, points d'accès WiFi, etc...

Je n'ai pas utilisé cette techno dans mon cas, essentiellement pour une question de complexité, de souplesse et de coût. Je vous renvoie vers wikipédia pour plus dinformations: [power over ethernet](https://fr.wikipedia.org/wiki/Alimentation_%C3%A9lectrique_par_c%C3%A2ble_Ethernet)

## installer le cable et mettre des prises

Une fois le cable tiré dans la gaine, il faut lui fixer des prises à chaque extrémité.
Un conseil: ne mettez que des prises femelles à chaque bout de votre cable ; c'est la règle. Quand vous avez besoin d'une prise mâle, vous utilisez un câble (on dit une jarretière) mâle - mâle.

### l'équipement nécessaire:

- des prises (femelles donc): je vous conseille les Keystone de la marque Digitus ; elles ont un format standard qui permet d'avoir un panneau alignant toutes ses prise dans l'armoire réseau. Ca coûte de 5 à 10 euros la prise.

![digitus_keystone](reseau/digitus_keystone.png)

- un testeur de cable réseau: c'est un appareil tout simple qui se sépare en deux parties: on branche la première d'un côté du cable, le seconde à l'autre bout et le testeur va envoyer un peu de courant sur chaque fil les uns après les autres ; si le courant passe, la lumière correspondante s'allume. C'est un outil ***indispensable** quand on cable des prises pour s'assurer qu'on na pas fait d'erreur de cablage et que les connexions sont dénuées de tout faux contact. Ca coûte [dans les 8 euros sur Amazon ](https://www.amazon.fr/Incutex-Testeur-c%C3%A2ble-r%C3%A9seau-t%C3%A9l%C3%A9phonique/dp/B009FXPB3O/ref=sr_1_16?__mk_fr_FR=%C3%85M%C3%85%C5%BD%C3%95%C3%91&keywords=testeur+rj45&qid=1563027702&s=gateway&sr=8-16).

![digitus_keystone](reseau/testeur_rj45.png)
