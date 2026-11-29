# Jeu de course 2D (CIMES)
Jeu de course de voitures en 2D pour deux joueurs sur un seul clavier,
inspiré de Mario Kart et de Trackmania. Python + pygame, architecture MVC (Modèle-Vue-Contrôleur)
# Gestion des commandes et du contrôleur du jeu
Cette partie du projet concerne la gestion des entrées clavier et le contrôle général du jeu de course développé avec Python et 
Pygame.
Elle repose sur deux fichiers principaux : "input_handler.py" et "game_controller.py", qui travaillent ensemble afin de permettre 
aux joueurs de contrôler leurs voitures et d'interagir avec les différents écrans du jeu.
Le fichier "input_handler.py" est chargé de récupérer les commandes clavier des deux joueurs. 
Pour cela, il utilise une variable appelée "PLAYER_MAPPINGS", qui associe chaque action à une ou plusieurs touches. 
Le joueur 1 utilise principalement les touches Z, Q, S et D (avec W et A comme alternatives), tandis que le joueur 2 utilise
les flèches directionnelles. La touche Espace et la touche Entrée sont également associées à l'utilisation d'un objet. 
La classe "InputHandler" contient la méthode "get_inputs()", qui récupère l'état du clavier grâce à "pygame.key.get_pressed()". 
Elle vérifie ensuite quelles touches sont maintenues et renvoie une liste de dictionnaires contenant les différentes actions 
sous forme de booléens (True ou False). Cela permet de savoir à tout moment si un joueur accélère, freine ou tourne.
Le fichier "game_controller.py" représente le contrôleur principal du jeu. Son rôle est de faire le lien entre les commandes 
des joueurs, le modèle du jeu et son affichage graphique. La classe "GameController" initialise la fenêtre Pygame, l'horloge, 
le modèle, la vue et le gestionnaire des entrées clavier. Elle contient également la méthode "run()", qui constitue la boucle 
principale du jeu. Cette boucle répète trois opérations : la gestion des événements avec "handle_events()", la mise à jour des 
données avec "update()" et l'affichage avec "render()". Elle fonctionne tant que la variable "running" est égale à "True".
Le contrôleur gère également les différents états du jeu grâce à la méthode "handle_keydown()". 
Selon l'état actuel, les touches permettent de naviguer dans le menu principal, d'afficher les commandes, de sélectionner 
un circuit, de jouer une course ou de gérer la fin de celle-ci. Chaque état possède une méthode spécifique afin de définir 
les actions possibles. Par exemple, dans le menu principal, la touche Entrée permet d'accéder à la sélection des circuits, 
la touche C permet d'afficher les commandes et Échap permet de quitter le jeu.
La méthode "start_race()" permet de démarrer une course en chargeant le circuit sélectionné et en passant le jeu dans 
l'état "RACING". Pendant la course, la méthode "update()" récupère les commandes des joueurs en faisant appel à 
"self.input_handler.get_inputs()". Elle associe ensuite chaque joueur à sa voiture grâce à la fonction "zip()", 
puis transmet les commandes à la méthode "apply_input()". Cette dernière vérifie les actions effectuées par chaque joueur 
et appelle les méthodes correspondantes sur sa voiture, comme "accelerate()", "brake()", "turn_left()" ou "turn_right()". 
Enfin, le modèle est actualisé avec "self.model.update(dt)" afin de prendre en compte les changements du jeu.

Pour terminer, la méthode "render()" demande à la classe "GameView" de dessiner les éléments du jeu à partir des informations 
contenues dans le modèle. La méthode "quit()" permet quant à elle d'arrêter la boucle principale en passant la variable "running"
à "False".

Ainsi, les deux fichiers ont des responsabilités complémentaires. "input_handler.py" s'occupe uniquement de détecter et
d'interpréter les commandes clavier, tandis que "game_controller.py" utilise ces informations pour contrôler les voitures 
et organiser le déroulement du jeu. Cette séparation des responsabilités permet d'obtenir une architecture plus claire, 
organisée et facile à maintenir.
