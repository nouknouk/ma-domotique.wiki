# alarmduino: les sirènes domotisées

Pour compléter les éléments de sécurité de la maison (capteurs de mouvement, d'ouverture des fenêtres en zwave, caméras IP), je voulais ajouter une sirène extérieure qui puisse être intégrée dans le reste de l'écosystème domotique.

Quand on regarde le prix des sirènes toutes faites, on monte très rapidement à 100€ ou 200€ l'unité. C'est pourquoi je me suis orienté vers une solution DIY.

J'ai opté pour des sirènes extrêmement basiques, à un prix défiant toute concurrence: [16€ l'untié, sur amazon](https://www.amazon.fr/SIRENE-ALARME-PUISSANTE-6-12V-1300mA/dp/B00974Q70M). Vu le prix, j'en ai pris deux: une pour l'avant de la maison, l'autre pour l'arrière.

Il s'avère qu'elles sont très très puissantes.

![sirene en vente sur amazon](https://images-na.ssl-images-amazon.com/images/I/31j7JEFWGAL.jpg)

Elles n'embarquent absolument aucune électronique et proposent juste deux fils pour leur alimentation (9 volts). Il a donc fallu les domotiser asservir avec une solution DIY.

Les besoins et choix:

- ma hantise était que mon 'bricolage' dysfonctionne un jour où je serais en vacances et que la sirène se mette à hurler en permanence en mon absence, sans possibilité de l'arrêter.

Il me fallait donc un système dédié pour gérer les sirènes qui soit:

- __le plus simple possible__, afin de minimiser tout risque de plantage. Exit donc une solution à base de 'vrai ordi' qui contraôlerait un relais (par exemple un raspberry pi). J'ai opté pour un montage à base d'Arduino.

- __indépendant__: on donne un ordre d'allumage au système, il s'éteindra tout seul au bout de x secondes, et ce quoi qu'il arrive.

- __redondant__: l'alimentation étant gérée par un relais, j'ai choisi de le doubler afin d'être sûr que même si un relais dynsfonctionne et reste 'collé' en position fermée, l'autre évitera une catastrophe auditive: les deux relais étant montés en série, il faut qu'ils soient tous les deux en position fermée pour que le courant passe.

- __testable__: avec un bout de code simple, je peux faire une séquence qui allume alternativement un relais puis l'autre ; cela permet de tester régulièrement si un relais dysfonctionne.

- __bien alimenté__: pour parer à toute situation, il fallait que la sirène puisse fonctionner même en cas de coupure de courant ; la solution toute trouvée était donc d'alimenter les sirènes à partir de l'armoire réseau qui dispose de son onduleur ; j'ai donc utilisé deux brins d'un cable ethernet déjà tiré (pour les caméras IP) pour apporter alimentation des sirènes jusque sous les toits, là où elles sont placées.
