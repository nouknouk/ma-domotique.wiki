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

- **AWG 20**: diamètre: 0,8120mm ; résistance: 34,5 ohm.km
- **AWG 21**: diamètre: 0,7230mm ; résistance: 44,0 ohm.km
- **AWG 22**: diamètre: 0,6440mm ; résistance: 54,8 ohm.km
- **AWG 23**: diamètre: 0,5730mm ; résistance: 70,1 ohm.km
- **AWG 24**: diamètre: 0,5110mm ; résistance: 89,2 ohm.km
- **AWG 25**: diamètre: 0,4550mm ; résistance: 111,0 ohm.km
- **AWG 26**: diamètre: 0,4050mm ; résistance: 146,0 ohm.km

Le diamètre est d'autant plus important si vous envisagez d'utiliser les cables pour faire transiter non seulement des données sur le réseau, mais en profiter aussi pour alimenter certains objects (point d'accès wifi, caméra, ...)
A ce titre, prendre de l'AWG 23 me semble être un minimum.

## quel cable réseau choisir ?

Personellement, j'ai opté pour du câble catégorie 7, S/FTP en AWG 23, 1000MHz [63€ les 100 mètres chez Amazon](https://www.amazon.fr/gp/product/B01L4664N0).

Et les mètres défilent vite ; j'en suis à 150 mètres de cable tirés dans la maison.
