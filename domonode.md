# domonode

`domonode` est le nom d'un logiciel que je développe activement pour les besoins de ma domotique.

Qui dit domotique, dit "box domotique", c'est à dire une sorte de mini-serveur qui:

- centralise les informations domotiques, aggrège les information, les stocke / historise

- propose une interface pour configurer sa domotique

- contient des 'scénarios', déclenchés manuellement ou automatiquement qui vont automatiser le comportement de la maison, et donc la rendre "intelligente".

Au commencement de mon installation, j'ai opté pour le logiciel open-source [Jeedom](https://www.jeedom.com/site/fr/) qui est une référence dans le domaine (et que je ne peux que vous conseiller)

Mais je suis un geek pathologique, donc à un moment m'est venu l'envie de faire mon propre logiciel pour contrôler ma domotique, quelque chose qui serait adapté parfaitement à mes besoins et qui adresserait [les 'limites' que j'ai trouvées à Jeedom](https://www.jeedom.com/forum/viewtopic.php?f=50&t=26945&p=472480#p472480).

J'ai appelé ce logiciel perso `domonode`, et (un jour) il sera [publié sous licence open-source sur github](https://github.com/nouknouk/domonode)

Le logiciel se veut extrêmement générique: c'est une sorte de framework très basique qui expose des __entités__ via des __plugins__. Au final, domonode pourrait donc se résumer à un arbre d'entités.

#### les plugins:

Au démarrage de domonode, le programme charge des __plugins__ ; un plugin sert:

- soit à __ajouter des fonctionnalités__ dans domonode. par exemple le plugin `trigger` permet de programmer le lancement d'entités `commande` quand quelque chose se produit (ex: telle entité `valeur` a dépassé tel chiffre)

- soit à __exposer de nouvelles entités__ dans cet arbre. Par exemple le plugin `teleinfo` va exposer plusieurs valeurs récupérées de mon compteur électrique: consommation instantanée, cumulée, etc...

Exemple de plugins déjà écrits:

![list of plugins](https://raw.githubusercontent.com/nouknouk/domonode/master/screenshots/screenshot_plugins.png)


#### les entités:

Sont:
- des objets qui ont un type (`valeur`, `commande` (=action), ou `lien` vers une autre entité) 
- chaque entité peut avoir des attributs qui lui sont rattachés.
- chaque entité peut avoir d'autres entités qui sont ses enfants.

Quelques exemples d'entités:

Des catégories d'équipements exposés par Jeedom, qui sont à leur tour exposées dans domonode via un plugin passerelle:

![jeedom plugin equipments](https://raw.githubusercontent.com/nouknouk/domonode/master/screenshots/screenshot_jeedom_equipments.png)


Quelques valeurs exposées par le plugin `apcups` qui s'occupe de gérer l'onduleur de ma baie informatique:

![apc ups](https://raw.githubusercontent.com/nouknouk/domonode/master/screenshots/screenshot_apc_ups.png)


Le détail d'une entité `valeur`, ici la charge CPU d'un serveur:

![details of a value](https://raw.githubusercontent.com/nouknouk/domonode/master/screenshots/screenshot_value_cpu_load.png)


Une entité de type `script` qui permet d'écrire une commande avec un peu de code javascript:

![script code editor](https://raw.githubusercontent.com/nouknouk/domonode/master/screenshots/screenshot_script_code.png)