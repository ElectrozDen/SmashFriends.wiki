# Diagramme de flux de données

![](https://github.com/ElectrozDen/SmashFriends/blob/master/assets/dataflow.png)

***DTW**: Dynamic time warping (Déformation temporelle dynamique) 

### Systèmes externes

* **Player** : Il joue le rôle d'un utilisateur qui veut jouer à des mini-jeux avec ses amis.

* **User** : Il envoie une suite de données (capturées avec un téléphone) pour entraîner l'algorithme sur des captures de mouvements.

### Processus

* **1.1** : Ce processus reçoit le nom du joueur qui veut créer une partie. Il créer un identifiant de salon et l'associe au nom dans une base de données. Il renvoie au joueur l'identifiant du salon afin de le partager à ses amis.

* **1.2**: Ce processus permet à un joueur de rejoindre un salon déjà créé. Il reçoit le nom du joueur et le rajoute dans un salon.

* **1.3**: Il reçoit le type de jeu à lancer et cherchera dans la base de données les différents noms de joueurs se trouvant dans le salon envoyé aussi. Il transmet le type de jeu et les noms au processus du jeu.

* **1.4**: Ce processus fait jouer les joueurs. Durant la partie, il recevra plusieurs longs flux de données (stream) des différents joueurs. Il reçoit constamment des joueurs les valeurs des capteurs accéléromètres et gyroscope qui déterminent le mouvement réalisé par le joueur. Il envoie ces valeurs au processus **1.5** pour vérifier si le mouvement est correctement exécute. Pendant la partie, il envoie des événements aux joueurs (application mobile) pour indiquer l'état de la partie. Une fois le jeu terminé, il se charge d'envoi aux joueurs et de stocker les différentes statistiques, comme le gagnant, combien de mouvements correctes, etc.

* **1.5**: Il reçoit de la part du jeu, un flux de valeurs x,y,z de accéléromètre et du gyroscope ainsi que le mouvement à reconnaître. Il va alors récupérer les tables déjà entraînées associée au mouvement demandé et renvoyer si le mouvement est reconnu ou non.

* **2.1**: C'est un processus situé dans un système externe. Il a pour d’entraîner l'algorithme DTW sur de nouvelles valeurs et de mettre à jour les tables.

### Stockage

* **Rooms** : Les différents salons avec les noms des joueurs se situant dedans.
* **DTW tables**: Les différentes tables entraînés pour la reconnaissance de mouvement
* **Statistiques**: Les statistiques obtenues dans les mini-jeux.

## Diagramme de déploiement

![](https://github.com/ElectrozDen/SmashFriends/blob/master/assets/deploiement.png)

## Fonctionnement interne pour analyse du mouvement

![](https://github.com/ElectrozDen/SmashFriends/blob/master/assets/movement_intern.png)
