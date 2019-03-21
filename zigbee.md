Le Zigbee est un protocole qui existe depuis longtemps, et monte en puissance ces derniers temps.
J'utilise différents appareils communiquant avec ce protocole au moyen d'une clef USB Zigate.

Les prix extrêmement compétitifs de certains modules (xiaomi notamment) le rendent particulièrement attractif, même s'il est un peu en retrait en ce qui concerne l'ouverture du protocole et l'interopérabilité.

Chez moi, j'utilise ce protocole comme protocole 'secondaire' dans mon installation ; il n'équipe aucun élément critique de la maison (pour ça, c'est le [zwave](zwave) chez moi) mais permet d'ajouter des petits capteurs annexes et bien utiles pour une poignée d'euros seulement.

J'ai développé un(e ébauche de) driver pour la clef USB zigate avec le langage nodeJS ; il est disponible sur GitHub: [node-zigate](https://github.com/nouknouk/node-zigate)

#### avantages (pour moi):

- __Le prix__: depuis que la marque chinoise Xiaomi s'est mise à la domotique, on trouve des modules [pour moins de dix euros](https://www.aliexpress.com/wholesale?SearchText=xiaomi+aquara+zigbee)

#### désavantages (pour moi):

- même si en théorie le protocole se veut interopérable, il n'y a aucun contrainte pour les fabriquants. Il est donc la plupart du temps utilisé 'à leur sauce'. Et évidemment les fabriquants, n'ont comme souci principal de l'interopérabilité de leurs équipements avec des équipements de marques concurrentes, ce qui pose certains soucis qund il s'agit de faire communiquer tout ce petit monde entre eux.
