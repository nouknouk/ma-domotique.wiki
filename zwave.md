Le Zwave présente plusieurs avantages à mes yeux, qui ont fini par l'emporter comparé à d'autres solutions, et est devenu le protocole utilisé __principalement__ dans mon installation (mais pas le seul)

#### un protocole ouvert et multi-marques

Quand on déploie une solution domotique, on investit sur un temps long: on espère que la solution choisie fonctionnera sans broncher pour les 10 - 20 années à venir, et qu'on continuera de trouver des équipements compatibles le plus longtemps possible.

Si on décide de s'équiper avec une solution spécifique à une marque / un équipementier, on devient dépendant de cette société:

- rien ne me dit que dans 1 an, 5 ans, 10 ans, cette société n'aura pas fait faillite, ou qu'elle aura décidé de ne plus supporter cette technologie pour une raison quelconque (politique, stratégique, économique, faillite, ...)

- si la marque décide tout à coup de doubler les prix de sa solution, je ne pourrai pas faire autrement que de continuer à acheter mes équipements chez elle, au prix fort

Tout comme la WiFi Alliance, la ZWave Alliance est un consortium. Elle est composée de plus de 300 sociétés qui s'accordent sur l'évolution du protocole et la standardisation des équipements mis à disposition sur le marché.

#### des communications directes entre équipements

Deux équipements doivent pouvoir communiquer directement ensembles, cela évite d'avoir un élement centralisateur dans son système domotique qui devient alors critique, car son dysfonctionnement entraîne l'indisponibilité de l'ensemble du système.
Par exemple: si j'ai un volet commandé par un bouton, je veux que quoi qu'il arrive ces équipements continuent de fonctionner ensembles, même si ma 'box domotique' est tombée en rade entre temps.

Plusieurs protocoles ont cette possibilité technique (typiquement le Zigbee et le ZWave) ; mais seul le ZWave et sa normalisation de tous les équipements mis sur le marché garantit que deux équipements - même de marques différentes - seront interopérables et pourront dialoguer en direct.

#### le choix, la diversité

Le protocole adopté doit proposer une palette aussi large que possible d'équipements compatibles. Avoir plusieurs références de boutons, actionneurs, capteurs, etc... est un réel atout afin de pouvoir faire son choix en fonction de ses besoins.

Le fait que ZWave soit multi-marque permet d'avoir une gamme d'équipements plus étoffée que si une seule marque proposait des équipements compatibles.

#### des ressources open-source disponibles

Le meilleur moyen de garantir la pérénité d'une solution technologique est d'avoir des briques open-source disponibles pour celle-ci ; cela garantit qu'on aura toujours une solution pour continuer à utiliser notre installation existante et l'intégrer dans une installation plus large.

En outre, en tant que professionnel de l'IT, je sais que je peux développer moi-même des choses taillées sur mesure en fonction de mes besoins.

Des ressources open-source sont disponibles pour communiquer en zwave ; en premier lieu la [librairie openzwave](https://github.com/OpenZWave) .

#### le compromis: le prix

ZWave offre de nombreux avantages, mais il a un défaut majeur: tout cela a un prix.

Là où certains équipements domotiques existent pour une poignée d'euros, le moindre équipement zwave démarre à 30€, avec une bonne moyenne à 50€. Si votre budget est contraint, cela peut peser lourd dans la balance.

Ceci étant dit, il faut aussi mettre le prix en rapport avec le contexte: 

- quand on investit dans une maison qui coûte plusieurs centaines de milliers d'euros, économiser quelques centaines d'euros sur un matériel qu'on espère pérenne pour une décénie (minimum) fait peu de sens.

- dans le même esprit, il paraît 'normal' de dépenser 1000€ ou 1500€ pour un simple système d'alarme. La même somme représente de quoi équiper plus que décemment un logement avec une trentaine de modules zwave.

#### mon protocole 'principal':

Le protocole ZWave est devenu mon protocole 'principal' dans ma maison: c'est lui qui est utilisé pour tous les périphériques domotique 'critiques' de la maison, ceux qui doivent fonctionner tout le temps quoi qu'il advienne (et même si ma box domotique tombe en rade).

A ce jour j'ai grosso modo 80 modules domotiques contrôlés par une clef ZWave USB de Aeotec Gen5.

![liste périphériques zwave](img/liste_periph_zwave.png)

Attention à ce que vous achetez: __certains équipements__ sont disponibles en import direct de Chine : si c'est un gros avantage pour avoir des tarifs bas, __ça ne garantit pas de certification vis à vis des normes de sécurité françaises et européennes__. Il faut donc faire très attention à ce qu'on achète, et en particulier les modules amenés à fonctionner avec du courant fort (220 volts).
