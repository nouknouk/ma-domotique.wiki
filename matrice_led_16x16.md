#une matrice de 16x16 LEDs multicolores, pour afficher des infos

Un petit projet DIY a été l'occasion d'initier mon jeune fils aux joies du bricolage et de l'électronique: nous avons fabriqué un afficheur LED en utilisant des bandeaux de LEDs multicolores, où chaque LED peut prendre une couleur indépendamment des autres.

### le matériel

- un bandeau de LED WS2812b de 5 mètres, 60 LEDs par mètre, soit 300 LEDs en tout. J'ai une préférence pour la marque BTF Lightning qui semble de meilleure qualité (un achat précédent d'une autre marque s'étant révélé catastrophique). [23€ chez aliexpress](https://www.aliexpress.com/item/1m-4m-5m-WS2812B-Smart-led-pixel-strip-Black-White-PCB-30-60-144-leds-m/2036819167.html?ws_ab_test=searchweb0_0,searchweb201602_8_10065_10068_319_10892_317_10696_10084_453_454_10083_10618_10304_10307_10820_10821_537_10302_536_10902_10843_10059_10884_10887_321_322_10103,searchweb201603_57,ppcSwitch_0&algo_expid=fca16c59-148b-41d6-8c97-f26950c1f69a-0&algo_pvid=fca16c59-148b-41d6-8c97-f26950c1f69a)

- un micro module ESP-32 (avec alimentation 5V via microUSB) pour contrôler le bandeau, et communiquer avec le reste de la domotique en WiFi. L'ESP-32 est une sorte de 'super arduino' avec du WiFi et bluetooth en plus. [4€ sur aliexpress](https://www.aliexpress.com/item/ESP32-ESP-32-ESP32S-ESP-32S-CP2102-Wireless-WiFi-Bluetooth-Development-Board-Micro-USB-Dual-Core/32928267626.html?ws_ab_test=searchweb0_0,searchweb201602_8_10065_10068_319_10892_317_10696_10084_453_454_10083_10618_10304_10307_10820_10821_537_10302_536_10902_10843_10059_10884_10887_321_322_10103,searchweb201603_57,ppcSwitch_0&algo_expid=d21bc122-5fb3-4619-bbf1-9ec004a2401e-0&algo_pvid=d21bc122-5fb3-4619-bbf1-9ec004a2401e)

- une alimentation 5 volts qui alimentera à la fois l'ESP-32 et le bandeau de LED ; le bandeau est très gourmand en énergie (et le rend bien en luminosité) ; veillez donc à choisir une alimentation suffisamment costaude. J'ai pris une 5V 10 ampères ([12€ sur aliexpress](https://www.aliexpress.com/item/LED-Power-Supply-Adapter-DC5V-DC12V-DC24V-1A-2A-3A-5A-7A-8A-10A-For-5V/32962071722.html)) car je sais que je ne voudrai jamais utiliser la pleine puissance des LEDs, mais c'est un peu faiblard en regard des specs du bandeau.

- l'ESP32 travaille avec des tensions de 3.3V pour les données ; par contre le bandeau travaille en 5V ; il faut donc un petit composant pour passer du 3.3V au 5V. Le composant en question est une petite puce répondant au doux nom de SN74HCT245N ; elle dispose de 8 entrées sorties ; on n'en utilisera qu'une seule. [3€ sur aliexpress](https://www.aliexpress.com/item/5PCS-SN74HCT245N-DIP20-SN74HCT245-DIP-74HCT245-74HCT245N-new-and-original-IC-free-shipping/32537892034.html)

- des connecteurs 'tout faits' à 4 fils (4 pins) pour reliers les bandeaux ensembles ; [3.70€ la dizaine sur aliexpress](https://www.aliexpress.com/item/10pcs-2pin-3pin-4pinl-double-Connector-Cable-For-Single-Color-3528-5050-WS2811-WS2812B-5050-RGB/32736932143.html) ; il en faut une vingtaine.

- un petit condensateur pour lisser l'alimentation

- une résistance pour la sortie 'données' vers le bandeau (qui injecte les ordres pour chaque LED).

- du plexiglas translucide pour faire la boite autour de notre matrice de LEDs ; de l'ordre de 20€ chez votre magasin de bricolage local.

### la réalisation

on commence par fabriquer la boite, à base de plexiglas translucide blanc et (dans mon cas) quattre équerres imprimées en 3D pour soutenir les bords (eux aussi en panneaux de plexiglas)

![boite en plexi](img/matrice_led_1.jpg)


pour les premiers tests, nous avons utilisé un arduino: sa tension de fonctionnement en 5V, identique à celle du bandeau simplifiant la montage. Mais à terme, nous utiliserons un ESP-32 pour sa capacité à communiquer en WiFi.

![boite en plexi](img/matrice_led_2.jpg)

Nous avons ensuite découpé le bandeau en 16 bouts de 16 LEDs et nous les avons solidarisés sur une plaque de récupération (en l'occurrence le fond d'un meuble ikea). Les bouts de bandeaux sont reliés entre eux au moyen des prises ad-hoc.

![boite en plexi](img/matrice_led_4.jpg)

Le second montage est fait avec l'ESP-32

![boite en plexi](img/matrice_led_3.jpg)


Reste à finir l'écriture du code pour l'ESP32 et d'intégrer tout ça dans la boite finie.

... to be continued...
