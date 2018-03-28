Sommaire
1)Les modules Groves	2
1.1)Le module Grove LED (Rouge, Vert, Bleu, …)	2
1.2)Le module Grove Button	3
1.3)Le module Grove chainable RGB LED	3
1.4)Le module Grove Buzzer	3
1.5)Le module Grove LED BAR	4
1.6)Le module Grove 4 Digit Display (en développement)	4
1.7)Le module Grove Relais	4
1.8)Le module Grove PIR Motion Sensor	5
1.9)Le module Grove DHT sensor	5
1.10)Le module Grove Ultrasonic Digital	5
1.11)Le module Grove Rotor Position	6
1.12)Le module Grove Light Sensor	6
1.13)Le module Grove Joystick	6
1.14)Le module Grove I2C step motor driver	7
1.15)Les modules Grove écran oLed 96x96 et 128x64	8
1.16)Le module Grove mini Track Ball	8
1.17)Le module Grove LCD RGB Backlight	9
1.18)Le module GPS	9
2)Le shield Adafruit Servo/PWM Pi Hat!	10
2.1)Démarrer un moteur	10
2.2)Stopper un moteur	10
2.3)Régler la fréquence de fonctionnement des moteurs	10
3)Le shield NéoLEDs	11
3.1)Les couleurs	11
3.2)Changer un point	11
3.3)Tracer une ligne	12
3.4)Tracer un rectangle	12
3.5) Écrire du texte	12
3.6)Ajouter une image (en développement)	12
3.7)Afficher l’image sur le panneau à LEDs	12
3.8)Remettre le panneau à LEDs à l’état initial (tout éteindre)	12

1) Les modules Groves
L’utilisation des modules Groves, nécessite l’utilisation du shield GrovePi+. Le shield dispose de 5 types de connexion :
numérique sur les connecteurs repérés D2 à D8 (en rouge sur la photo)	
analogique sur les connecteurs repérés A0, A1 et A2 (en jaune sur la photo) 
série direct sur le connecteur repéré RPISER (en vert sur la photo)
série supplémentaire sur le connecteur repéré SERIAL (en orange sur la photo)
I2C sur les connecteurs repérés I2C-1, I2C-2 et I2C-3 (en bleu sur la photo)
Pour utiliser le shield GrovePi+ dans le programme, il faut ajouter un bloc X0 pour établir la connexion avec le Raspberry Pi et un bloc X1 pour initialiser la carte GrovePi+.
La carte GrovePi+ ne nécessite pas d’option.

Vous pouvez utiliser l’adresse « virtual » pour simuler le fonctionnement du service. Lors de l’exécution une fenêtre du navigateur s’ouvrira avec les différents éléments qui auront été déclarés.
Digit


1.1) Le module Grove LED (Rouge, Vert, Bleu, …)
Le module Grove LED permet d’ajouter un voyant lumineux fonctionnant en mode allumé ou éteint. Il doit être connecté à une sortie numérique (D2 à D8).
Pour l’utiliser il faut initialiser le shield GrovePi+*X1 puis déclarer la sortie comme étant connectée à un module Grove LED en ajoutant un bloc G1.1*N1 .

Vous pouvez alors la manipuler en utilisant un bloc G1.1.1 en plaçant la LED à off (éteinte) ou on (allumée).


N1 : Par défaut, dans le simulateur la diode est rouge. Vous pouvez changer sa couleur, en indiquant son code comme argument entre les parenthèses.
Le code peut-être calculé à l’aide du bloc M9.1
Digit


1.2) Le module Grove Button
Le module Grove Switch permet d’ajouter un capteur de type ouvert/fermé. Il doit être connecté à une sortie numérique (D2 à D8).
Pour l’utiliser il faut initialiser le shield GrovePi+*X1 puis déclarer la sortie comme étant connectée à un module Grove Button en ajoutant un bloc G1.1 .

Vous pouvez alors utiliser un départ de bloc G9.2, pour créer une routine qui sera exécutée à chaque fois que le bouton sera appuyé si le niveau est haut ou relâché si le niveau est bas,

ou vous pouvez aussi tester son état avec le bloc G9.3 qui répondra vrai si le bouton est appuyé, sinon il répondra faux.

Digit


1.3) Le module Grove chainable RGB LED 
Les modules Grove chainable RGB LED permettent d’ajouter des LEDs paramétrables RGB en utilisant qu’une seule sortie digitale. Le premier module doit être connecté à la sortie, le second sur le premier et ainsi de suite.
Pour les utiliser, il faut initialiser le shield GrovePi+*X1 puis déclarer la sortie comme étant connectée à un module Grove Chainable RGB LED en ajoutant un bloc G1.1 . Il faut indiquer en paramètre le nombre de modules chaînés.

Vous pouvez alors les manipuler en utilisant un bloc G1.1.2 pour affecter à chaque DEL une couleur. Vous pouvez utiliser le bloc M9.1 pour calculer la couleur en donnant les trois composantes : rouge, verte et bleu.

Digit


1.4) Le module Grove Buzzer
Le module Grove Buzzer permet d’ajouter un buzzer pour pouvoir générer une tonalité.
Pour les utiliser, il faut initialiser le shield GrovePi+*X1 puis déclarer la sortie comme étant connectée à un module Grove Buzzer en ajoutant un bloc G1.1 .

Vous pouvez alors le manipuler en utilisant un bloc G1.1.1 pour activer le buzzer avec on et en le stopper avec off. Attention, le bruit du buzzer est très désagréable.

Digit


1.5) Le module Grove LED BAR
Le module Grove LED BAR, permet d’ajouter une barre de 10 diodes (une rouge, une orange et huit vertes) à la manière d’une jauge. Les 10 diodes peuvent être allumées indépendamment les unes des autres.
Pour les utiliser, il faut initialiser le shield GrovePi+*X1 puis déclarer la sortie comme étant connectée à un module Grove LED Bar en ajoutant un bloc G1.1 .
Vous pouvez alors les manipuler en utilisant un bloc G1.1.3 pour allumer ou éteindre chaque diode de la barre.

Vous pouvez également choisir une des quatre actions avec le bloc G1.1.4 : Tout effacer, placer la rouge en premier ou en dernier ou encore tout afficher.

Digit


1.6) Le module Grove 4 Digit Display (en développement)
Le module Grove 4 Digit Display permet d’ajouter un afficheur 7 segments de deux fois deux chiffres séparé par deux points. Chaque Digit peut être manipulé séparément afin d’afficher le symbole souhaité.
Pour l’utiliser, il faut initialiser le shield GrovePi+*X1 puis déclarer la sortie comme étant connectée à un module Grove 4 Digit Display en ajoutant un bloc G1.1 .

Vous pouvez alors afficher une valeur à l’aide du bloc G1.1.5. Chaque digit peut prendre un nombre de 0 à 9 ou une lettre de A à F. Si le caractère : est spécifié, les deux points intermédiaires seront allumés, si le caractère . est spécifié, seul le point du bas est allumé et si le caractère ‘ est spécifié, seul le point du haut est allumé. Sinon, ils seront tous les deux éteints.

Digit


1.7) Le module Grove Relais
Le module Grove Relais permet d’ajouter un relais de puissance fonctionnant en mode allumé ou éteint. Il permet d’allumer ou d’éteindre des appareils nécessitant de la puissance électrique.
Pour l’utiliser il faut initialiser le shield GrovePi+*X1 puis déclarer la sortie comme étant connectée à un module Grove Relais en ajoutant un bloc G1.1 .

Vous pouvez alors la manipuler en utilisant un bloc G1.1.1 en fermant le relais avec on (allumé) ou en l’ouvrant avec off (éteinte).

Digit


1.8) Le module Grove PIR Motion Sensor
Le module Grove PIR Motion Sensor permet d’ajouter un détecteur de mouvement de type PIR. Lorsqu’il détecte un mouvement il transmet un signal haut, suivi d’un signal bas décalé d’une seconde.
Pour l’utiliser, il faut initialiser le shield GrovePi+*X1 puis déclarer la sortie comme étant connectée à un module Grove PIR Motion Sensor en ajoutant un bloc G1.1 .

Vous pouvez alors utiliser un départ de bloc G9.2, pour créer une routine qui sera exécutée à chaque fois que le détecteur perçoit un mouvement sur un niveau haut,

ou vous pouvez aussi tester son état avec le bloc G9.3 qui répondra vrai si le détecteur perçois un mouvement.

Digit


1.9) Le module Grove DHT sensor
Le module Grove DHT sensor permet d’ajouter un capteur de température et d’humidité.
Pour l’utiliser, il faut initialiser le shield GrovePi+*X1 puis déclarer la sortie comme étant connectée à un module Grove DHT sensor en ajoutant un bloc G1.1 .

Vous pouvez alors récupérer la température en °C et le taux d’humidité en % avec le bloc G9.5.2

Digit


1.10) Le module Grove Ultrasonic Digital
Le module Grove Ultrasonic Digital permet d’ajouter un capteur de proximité par ultrason. La distance mesurable varie de 1cm à 30cm avec une précision de 1cm.
Pour l’utiliser, il faut initialiser le shield GrovePi+*X1 puis déclarer la sortie comme étant connectée à un module Grove Ultrasonic Digital en ajoutant un bloc G1.1 .

Vous pouvez alors récupérer la distance qu’il mesure avec le bloc G9.5.1. Par défaut elle est donnée en CM mais vous pouvez la demander en pouce.

Analog


1.11) Le module Grove Rotor Position
Le module Grove Rotor Position permet d’ajouter un capteur de mesure angulaire d’une rotation. Attention, il ne permet pas de faire un tour complet.
Pour l’utiliser, il faut initialiser le shield GrovePi+*X1 puis déclarer la sortie comme étant connectée à un module Grove Rotor Position en ajoutant un bloc G1.2 .

Vous pouvez ensuite récupérer sa valeur comprise entre 0 et 100, avec le bloc G9.4 .

Analog


1.12) Le module Grove Light Sensor
Le module Grove Light Sensor permet d’ajouter un capteur de mesure de luminosité. Plus la quantité de lumière est importante, plus il renverra un petite valeur.
Pour l’utiliser, il faut initialiser le shield GrovePi+*X1 puis déclarer la sortie comme étant connectée à un module Grove Light Sensor en ajoutant un bloc G1.2 .

Vous pouvez ensuite récupérer sa valeur comprise entre 0 et 100, avec le bloc G9.4 .

Analog


1.13) Le module Grove Joystick
Le module Grove Joystick permet d’ajouter un joystick sur l’un des ports analogique. Attention, il occupe toutefois deux ports. Si vous le connectez sur le port A0, il ne sera plus possible de connecter un autre module sur le port A1, si vous connectez le module sur le port A1, il ne sera plus possible de connecter un autre module sur le port A2, mais si vous le connectez sur le port A2, il ne perturbera pas d’autre port (le port A3 n’étant accessible que depuis le port A2).
Pour l’utiliser, il faut initialiser le shield GrovePi+*X1 puis déclarer la sortie comme étant connectée à un module Grove Joystick en ajoutant un bloc G1.2 .

Vous pouvez ensuite récupérer la position du stick en X et en Y avec le bloc G9.5.3 . En théorie chaque valeur peut varier de 0 à 100 et la position au repos devrait être 50, mais dans la réalité elle varie plutôt entre 20 et 80 et la position au repos est comprise entre 47 et 53.


I2C





















1.14) Le module Grove I2C step motor driver
Le module Grove I2C step motor driver permet d’ajouter la commande d’un moteur pas-à-pas. Il peut aussi être utiliser pour commander deux moteurs à courant continue.
Pour l’utiliser il faut initialiser le shield GrovePi+*X1 puis déclarer un module Grove step motor driver en ajoutant un bloc G1.3 . Il faut passer en option l’adresse paramétrée du module, cela permet d’en piloter plusieurs.

Il faut ensuite paramétrer le type de fonctionnement du moteur avec le bloc G5.1 . Il existe 3 modes pour les moteurs pas à pas : le mode simple, le mode demi-pas et le mode maximum de couple. Pour plus d’information référez vous à l’Annexe I. Pour chaque bloc qui suit, il faudra rappelé l’adresse du module.
Vous pouvez ensuite utiliser le bloc G5.2 pour faire avancer le moteur d’un nombre de pas définit. Si le nombre de pas est négatif, le moteur avancera du nombre de pas en sens inverse. Une fois le nombre de pas atteint, le moteur s’arrêtera.

Vous pouvez stopper le moteur avant qu’il ai atteint le nombre de pas grâce au bloc G5.3.

Pour commander deux moteurs à courant continue avec ce module, il faut modifier le paramètre du type de fonctionnement avec le blob G5.1 en choisissant le mode Deux moteurs.
Vous pouvez ensuite démarrer l’un des deux moteurs avec le bloc G5.4. La vitesse doit être comprise entre -255 et 255, les nombre négatif le faisant tourner en sens inverse.

Vous pouvez ensuite le stopper en utilisant le bloc G5.5.

I2C


1.15) Les modules Grove écran oLed 96x96 et 128x64
Les modules Grove oLed display 96x96 et Grove oLed display 128x64 permettent d’ajouter un petit écran afin d’afficher des messages courts.
Pour l’utiliser il faut initialiser le shield GrovePi+*X1 puis déclarer un module Grove oLed 96x96 ou Grove oLed 128x64 en ajoutant un bloc G1.3 . Ils ne sont pas paramétrables, vous ne pouvez donc pas en déclarer plus d’un par carte.

ou

Vous pouvez alors utiliser le bloc G3.4 pour écrire du texte à la position courante,

Vous pouvez utiliser le bloc G3.5 pour déplacer le curseur (la position en haut à gauche est la position 0,0, la lettre suivante 1,0 et la ligne suivante 0,1).

écrire un espace équivaut à effacer le caractère à la position courante
Vous pouvez utiliser le bloc G3.6 pour effacer l’écran et replacer le curseur à en haut à gauche.

Vous pouvez régler le contraste avec le bloc G3.7 (valeur en pourcentage).

Pour bien comprendre le fonctionnement des écrans oLed, reportez vous à la documentation en Annexe I.
I2C


1.16) Le module Grove mini Track Ball
Le module Grove miniTrackBall permet d’ajouter un track ball sur un port I2C. Comme il n’est pas paramétrable, il ne peut y en avoir qu’un seul par carte GrovePi+.
Pour l’utiliser il faut initialiser le shield GrovePi+*X1 puis déclarer un module Grove miniTrackBall en ajoutant un bloc G1.3 .

Vous pouvez ensuite récupérer sous forme de valeur binaire, l’information de monter, descendre, droite et gauche, ainsi que d’appui sur le bouton, à l’aide du bloc G9.5 .
 
 

I2C


1.17) Le module Grove LCD RGB Backlight
Le module Grove LCD RGB Backlight permet d’ajouter un écran LCD de 2 lignes rétro-éclairé avec le choix de la couleur. Il doit être connecté à une sortie I2C. Pour plus d’informations référez vous à l’Annexe I.
Pour l’utiliser il faut initialiser le shield GrovePi+*X1 puis déclarer le module Grove LCD RGB Backlight en ajoutant un bloc G1.3 . Il n’est pas paramétrable, il ne peut donc y avoir qu’un seul module Grove LCD.

Vous pouvez alors utiliser les trois blocs suivants :
le bloc G3.1 qui permet de modifier les deux lignes de texte de l’afficheur,

le bloc G3.2 qui permet fixer l’intensité et la couleur du rétro-éclairage,

vous pouvez utiliser le bloc M9.1 pour calculer la couleur du rétro-éclairage en donnant les trois composantes : rouge, verte et bleue.

Le bloc G3.3 qui permet de choisir l’une des actions suivantes : [1] effacer l’écran, [2] faire clignoter ou [3] disparaître le curseur, faire [5] clignoter ou [6] interrompre le clignotement du rétro-éclairage.
RPISER


1.18) Le module GPS
Le module Grove GPS permet de recevoir les informations des satellite GPS puis de calculer sa position géographique. Pour comprendre son fonctionnement référez vous à la documentation en Annexe I.
Pour l’utiliser il faut initialiser le shield GrovePi+*X1 puis déclarer le module Grove-GPS en ajoutant le bloc G1.3 . Il n’est pas paramétrable, il ne peut donc y en avoir qu’un par carte.

Vous pouvez alors lire les informations de géo-localisation à l’aide du bloc G.9.5. Vous pourrez connaître la latitude et la longitude, mais il est important de connaître le nombre de satellites pour garantir l’exactitude des coordonnées. Si le nombre de satellites est inférieur à trois, les informations ne seront pas fiable.
 


2) Le shield Adafruit Servo/PWM Pi Hat!
Le shield Adafruit Servo/PWM Pi Hat! permet de piloter 16 servomoteurs à partir d’un Raspberry Pi et d’une alimentation externe de 5v à 6v. Il fonctionne grâce au canal I2C du Raspberry Pi et l’adresse est paramétrable. Par défaut l’adresse du shield et 0x40*1 soit 64, mais en soudant le piste de A0 à A5, vous pouvez modifier cette adresse et ainsi multiplier le nombre de moteurs ou utiliser un autre équipement I2C qui exigerait d’avoir le port 0x40 de disponible.

Pour utiliser le shield Adafruit Servo/PWM Pi Hat! dans le programme, il faut ajouter un bloc X0 pour établir la connexion avec le Raspberry Pi et un bloc X1 pour initialiser la carte PWM/Servo Hat. En option il faut préciser le port I2C du shield.
La carte Adafruit Servo/PWM Pi Hat! communique par défaut sur le port 64.

2.1) Démarrer un moteur
Vous pouvez maintenant démarrer un moteur connecté au shield avec le bloc A6.1. Il faudra préciser l’adresse I2C du shield, le numéro du moteur sur le shield et la puissance souhaité. Si un nombre positif le fera tourner dans un sens, un nombre négatif devrait le faire tourner d’une puissance équivalente en sens inverse. Si cela ne fonctionne pas comme souhaité, il se peut que se soit un mauvais réglage de la fréquence de pilotage, référer vous au chapitre 2.3.

2.2) Stopper un moteur
Vous pouvez stopper un moteur avec le bloc A6.1 en indiquant une puissance nulle (0), ou vous pouvez utiliser le bloc A6.2. Il faudra préciser l’adresse I2C du shield et le numéro du moteur sur le shield.

2.3) Régler la fréquence de fonctionnement des moteurs
Il peut être nécessaire de modifier la fréquence de gestion des moteurs. Pour cela vous devez utiliser le bloc A6.3 en précisant l’adresse I2C du shield et la fréquence désiré. Il faut ce référer à la documentation de vos moteurs pour choisir la bonne fréquence et procéder à des tests.

3) Le shield NéoLEDs

Le module néo-leds permet de piloter deux bandeaux néo-leds de type ws2812b. Ces LEDs sont de petits modules indépendants qui sont paramétrables sur un canal de communication série qui fonctionne en mode chaîné. Lorsque une nouvelle série d’informations arrive, un module récupère le premier tronçon de données pour lui, puis transmet les autres au suivant. Pour plus de détails sur le fonctionnement des matrices de néo-LEDs, référez vous à la documentation en Annexe II. Les néo-LEDs peuvent être utilisées telles quelles en un simple bandeau ou être utilisées sous la forme d’une matrice. Il faut d’abord déclarer la carte pilote avec le bloc commande X1.

Ensuite vous pouvez déclarer jusqu’à deux matrices avec le bloc M1.4 (il est conseillé d’en utiliser qu’une seule par carte, pour ne pas causer trop de ralentissement). Co représente le nombre de colonnes et Li le nombre de lignes. Dans le cas d’un bandeau de LEDs, il est conseillé de mettre Li à 1 et Co au nombre de LEDs du bandeau.

A partir de maintenant vous pouvez dessiner sur la matrice, à l’aide des fonctions M4.x . Les bandeaux/matrices de LEDs sont bufferisés, c’est à dire que la manipulation des diodes ce fait dans un premier temps en mémoire et ne sera effective qu’à partir du moment où vous utiliserez le bloc M4.8, Afficher les LEDs. Pour plus d’informations, référez vous à la documentation en Annexe II.

3.1) Les couleurs
Le paramètre couleur est un nombre qui peut être calculé au moyen du bloc M9.1 en donnant la quantité de rouge de vert et de bleu souhaitée. Chaque quantité peut varier de 0 à 255.
 

3.2) Changer un point
M4.1 permet de ne changer l’état que d’une diode (un point).


3.3) Tracer une ligne
M4.2 permet de changer l’état des diodes allant d’un point à un autre, afin de tracer un segment de droite.


3.4) Tracer un rectangle
M4.3 permet de dessiner un rectangle en traçant 2 segments verticaux et 2 segments horizontaux.

M4.4 permet de dessiner ce même rectangle en le remplissant.


3.5)  Écrire du texte
M4.5 permet d’écrire un texte à une position donnée. Chaque lettre occupe un rectangle de 5x5 LEDs. Référez-vous à l’annexe II pour comprendre les caractères disponibles.


3.6) Ajouter une image (en développement)
M4.6 et M4.7 permettent d’ajouter des images à une position donnée. L’image doit être générée par le site « ledPicture.ethernety.net » et copiée sous la forme d’un code alpha-numérique séparé de /. M4.6 affiche l’image en remplaçant toutes les diodes, alors que M.4.7 ne remplacera pas les diodes si dans l’image il y a la couleur 0 (diode éteinte).

3.7) Afficher l’image sur le panneau à LEDs
M4.8 permet de rendre effective l’image construite en mémoire, en la basculant sur le bandeau ou la matrice de LEDs. Pour mieux comprendre référez vous à la documentation en Annexe II.


3.8) Remettre le panneau à LEDs à l’état initial (tout éteindre)
M4.9 permet de remettre le panneau à LEDs à l’état initial en éteignant toutes les diodes et en effaçant l’image en mémoire. Cette instruction n’est pas nécessaire si vous venez de le déclarer avec le bloc M1.4 .
