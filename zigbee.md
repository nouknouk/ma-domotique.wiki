Le Zigbee est un protocole qui existe depuis longtemps, et monte en puissance ces derniers temps.
J'utilise différents appareils communiquant avec ce protocole au moyen d'une clef USB Zigate.

Les prix extrêmement compétitifs de certains modules (xiaomi notamment) le rendent particulièrement attractif, même s'il est un peu en retrait en ce qui concerne l'ouverture du protocole et l'interopérabilité.

Chez moi, j'utilise ce protocole comme protocole 'secondaire' dans mon installation ; il n'équipe aucun élément critique de la maison (pour ça, c'est le [zwave](zwave) chez moi) mais permet d'ajouter des petits capteurs annexes et bien utiles pour une poignée d'euros seulement.

J'ai développé un(e ébauche de) driver pour la clef USB zigate avec le langage nodeJS ; il est disponible sur GitHub: [node-zigate](https://github.com/nouknouk/node-zigate)

#### avantages (pour moi):

- __Le prix__: depuis que la marque chinoise Xiaomi s'est mise à la domotique, on trouve des modules [pour moins de dix euros](https://www.aliexpress.com/wholesale?SearchText=xiaomi+aquara+zigbee)

#### désavantages (pour moi):

- même si en théorie le protocole se veut interopérable, il n'y a aucun contrainte pour les fabriquants. Il est donc la plupart du temps utilisé 'à leur sauce'. Et évidemment les fabriquants, n'ont comme souci principal de l'interopérabilité de leurs équipements avec des équipements de marques concurrentes, ce qui pose certains soucis qund il s'agit de faire communiquer tout ce petit monde entre eux.

#### mon protocole 'secondaire':

Le zigbee n'était __pas une option pour ma domotique 'critique'__, car le manque d'interopérabilité entre les modules de différentes marques faisait que des interactions même basiques doivent forcément passer par la box domotique. Cette dernière devient alors un élément central et critique du système: si la box tombe, les équipements n'arrivent plus à communiquer ensemble. C'est pourquoi j'ai préféré le zwave pour les équipements critiques.

De plus, __certains équipements__ à bas coûts sont disponible en import direct de Chine: si c'est un gros avantage pour avoir des tarifs bas, __ça ne garantit pas de certification vis à vis des normes de sécurité françaises et européennes__. Il faut donc faire très attention à ce qu'on achète, et en particulier les modules amenés à fonctionner avec du courant fort (220 volts). Personellement, je me refuse à prendre un risque quelconque et je ne retiens donc que les modules sur pile ; on peut aussi sélectionner des équipements de marques européennes (Ikea, Philips Hue, Osram).

Ceci étant dit, le zigbee, associé à une clef USB Zigate open-source est __une alternative de choix pour de petits modules sans fil pour une poignée d'euros__. Un capteur de température & humidité xiaomi se trouve à 8€, un bouton simple, idem. Etc...

J'ai donc une bonne dizaines de petits modules annexes qui sont en zigbee ; (essentiellement des boutons poussoirs et capteurs de température & humidité xiaomi).
