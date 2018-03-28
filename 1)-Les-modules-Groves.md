L’utilisation des modules Groves, nécessite l’utilisation du shield GrovePi+. Le shield dispose de 5 types de connexion :
* numérique sur les connecteurs repérés D2 à D8 (en rouge sur la photo)	
* analogique sur les connecteurs repérés A0, A1 et A2 (en jaune sur la photo) 
* série direct sur le connecteur repéré RPISER (en vert sur la photo)
* série supplémentaire sur le connecteur repéré SERIAL (en orange sur la photo)
* I2C sur les connecteurs repérés I2C-1, I2C-2 et I2C-3 (en bleu sur la photo)

![](http://ethernety.free.fr/extension4scratch/images/GrovePi+%20couleur%20code.png)

Pour utiliser le shield GrovePi+ dans le programme, il faut ajouter un bloc X0 pour établir la connexion avec le Raspberry Pi et un bloc X1 pour initialiser la carte GrovePi+.<br />
**_La carte GrovePi+ ne nécessite pas d’option._**

![](http://ethernety.free.fr/extension4scratch/images/X0%20Init.png)

Vous pouvez utiliser l’adresse « virtual » pour simuler le fonctionnement du service. Lors de l’exécution une fenêtre du navigateur s’ouvrira avec les différents éléments qui auront été déclarés.