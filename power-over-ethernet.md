# un seul cable pour données + courant

Le fait d'injecter du courant en plus de données dans un câble réseau est communément appelé du "Power over Ethernet", abrégé en PoE.

Il existe deux grandes façons d'injecter du courant en plus des données dans un câble:
- le PoE dit 'passif', qui utilise une partie des fils pour les données (2 paires), une autre partie pour le courant (souvent les 2 autres paires)

    * avantage: peu couteux, on peut le faire avec de simples câbles adapateurs
    * désavantage: limite les données à 100Mb/s ; chute de tension.

- le PoE dit 'actif' qui utilise l'ensemble des fils à la fois pour le courant et les données, mixés ensembles

    * avantage: on peut garder un débit à 1Gb/s
    * désavantage: cela se fait avec des équipements PoE dédiés, plus chers.

## le PoE passif 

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

## le PoE actif

Elle répond à la norme 802.3, et existe en plusieurs déclinaisons:
- le 802.3af, dit PoE
- le 802.3a**t**, dit PoE **plus**

Vous trouverez dans le commerce:
- des switch réseau capable d'injecter du courant directement dans les prises réseau
- des périphériques réseau capables de s'alimenter via PoE: caméras, points d'accès WiFi, etc...

Je n'ai pas utilisé cette techno dans mon cas, essentiellement pour une question de complexité, de souplesse et de coût. Je vous renvoie vers wikipédia pour plus dinformations: [power over ethernet](https://fr.wikipedia.org/wiki/Alimentation_%C3%A9lectrique_par_c%C3%A2ble_Ethernet)
