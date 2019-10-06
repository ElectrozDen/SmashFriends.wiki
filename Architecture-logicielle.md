# Diagramme de flux de données

![](https://github.com/ElectrozDen/SmashFriends/blob/master/assets/dataflow.png)

***DTW**: Dynamic time warping (Déformation temporelle dynamique) 

### Systèmes externes

* **Player** : Il joue le rôle d'un utilisateur qui veut jouer à des mini-jeux avec ses amis.

* **User** : Il envoie une suite de données (capturées avec un téléphone) pour entraîner l'algorithme sur des captures de mouvements.

### Processus

* **1.1** : Ce processus reçoit le nom du joueur qui veut créer une partie. Il créer un identifiant de salon et l'associe au nom dans une base de données. Il renvoie au joueur l'identifiant du salon afin de le partager à ses amis.

* **1.2**: Ce processus permet à un joueur de rejoindre un salon déjà créer. Il reçoit le nom du joueur et le rajoute dans un salon.

* **1.3**: Il reçoit le type de jeu à lancer avec les différents noms de joueurs se trouvant dans le salon envoyé aussi.

