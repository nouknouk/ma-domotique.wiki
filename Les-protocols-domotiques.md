# les protocoles en domotique:

La liste des protocoles de communication est interminable: __tout le monde connaît le WiFi et le bluetooth__, des technos relativement généralistes et pensées d'abord pour les communications informatiques. 

Mais il y a également une __foultitude d'autres protocoles spécialisés: Zwave, Zigbee, Edisio, Enocean, RF 433MHz, Lora, Sigfox, KNX, X3D__. Il y a de quoi être perdu quand on démarre dans la domotique.

Et afin de "simplifier" encore un peu plus les choses, __certains fabriquants d'équipement utilisent un protocole existant qu'ils ont adapté "à leur sauce"__, plus ou (surtout) moins compatible avec le protocole d'origine, et qu'ils nomment avec leur propre terme.
- Les lampes Hue (Philips), par exemple, fonctionnent en réalité avec du Zigbee;  
- même chose avec la gamme Aquara (Xiaomi) ; 
- Somfy utilisait historiquement du RF 433Mhz (qu'ils appellent RTS) et sont passés plus récemment à "IO homecontrol", avec une fréquence et un protocole différent.

Au mieux, cette adaptation (qu'on qualifiera de 'propriétaire') permet à ces marques de proposer une valeur ajoutée au protocole d'origine ; au pire (et trop souvent) c'est le meilleur moyen d'enfermer l'utilisateur dans leur marque/écosystème en rendant leur protocole incompatible avec les protocoles concurrents:

> "vous avez acheté des volets avec une télécommande sans fil Somfy IO ?"
> 
> "Ah désolé ma bonne dame, pour automatiser leur ouverture, vous n'aurez pas d'autre choix 
> que d'acheter la centrale Somy IO valant plusieurs centaines d'euros. 
> Les autres solutions, concurrentes, moins chères et/ou plus adaptées à vos besoins ne seront pas compatibles."


Bref, autant de protocoles, tous (ou presques) incompatibles entre eux, c'est la __première source d'interrogation, de confusion et de découragement pour le néophyte__.

Ce qu'il faut retenir:

- il existe __quelques protocoles filaires__ (KNX, X3D), mais ils sont souvent assez onéreux et leur installation doit être pensée dès la construction du logement ; leur adoption est donc relativement confidentielle.

- les __protocoles sans fil__ qui sont dédiés à l'usage domotique sont plus nombreux. Ils ont pour la plupart de nombreux points communs: besoins en énergie faible (pour pouvoir fonctionner sur piles) ; capacité à augmenter leur portée pour dialoguer même à travers les murs et dalles béton, capacité (ou pas) à chiffrer leurs échanges, etc...
