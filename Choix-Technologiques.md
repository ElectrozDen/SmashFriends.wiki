## Application Mobile

### React-Native

* Technologie basé sur les web components. 

* Il permet de développer et déployer simultanément l'application pour les plateformes iOS et Android avec une base de code unique.

* Il permet d'accéder facilement et directement aux capteurs d’accéléromètre et gyroscope.

* La programmation se fait sur du javascript. Ce qui permet d'utiliser de grandes bibliothèques pour la collecte ou l'affichage de données.

* Utilisation de composants natifs et rendu natif. Ce qui permet une grande performance sur les données tout en développant rapidement et moins cher.

### Expo

 C'est un ensemble d'outils gratuit et open source développé autour de React Native qui permet de gagner du temps dans le développement d'applicaton iOS et Android.

Expo permet d’avoir une solution d’émulation vraiment très rapide et qui permet également de partager rapidement celle-ci à d’autres personnes, il suffit d’installer l’application Expo sur son téléphone pour tester l'applications en temps réel. C’est un vrai plaisir d’utiliser ce mode d’émulation et le gain de temps est considérable.


Expo sera utilisé pendant le développement et la phase de test auprès d'utilisateurs afin de gagner du temps mais il sera possible de déployer l'application React native sans Expo si nous souhaitons la mettre sur le Play store par exemple.


## Serveur

### NodeJS

Afin de permettre au joueur de jouer avec d'autres personnes, un serveur doit pouvoir transmettre les données à tous les joueurs. La phase d'apprentissage sera effectuée sur ordinateur pour des raisons de performance.

* Utilise du js comme react native, le serveur et l'application pourrons échanger des objets js sans problème

* Beaucoup de modules npm permettant d'accélérer le prototypage (le module socket.io notamment pour la partie multijoueur)

## Stockage

Nous n'avons pas besoin de base de données pour cette application. Seul un fichier issu de la phase de machine learning sera embarqué avec l'application.