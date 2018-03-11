L'intérêt qu'on apporte à un jeu est lié principalement aux possibilités des joueurs à interagir, à jouer.Ici , bien sûr , les joueurs seront des IA. L'intérêt est donc de proposer un jeu riche en possibilité et en stratégie pour les programmeurs d'IA .
Tout commence par les boules de couleurs différentes avec différents points:
-bleu = 61% de chance +1 point
-vert = 15% de chance 2 points 
-jaune = 4% de chance 3 points
-rouge = 20% de chance -1 point 

L'IA potentiellement fixer ses priorités. Par exemple,récupérer les boules bleu en priorité aux détriment des autres malgré les boules rouges sur le chemin. Il pourra également décider d'éviter les boules rouges malgré les détours.

Ensuite , vient les objets. Certain sont aléatoires , d'autre sont fixes . Certain sont des bonus, d'autres des malus.
C'est dans l'aléatoire que se trouvent les objets les plus impactant mais aussi c'est ici que sera regroupés tous les malus, demandant ainsi aux joueurs un autre choix concernant la prise de risque.
Parmi l'aléatoire nous avons:
-	Réducteur de points (-10 point tout le monde sauf joueur)
-	Malus (-10 points )
-	Téléporteur (zone aléatoire)
-	Paralyser (bloque 2-3 tours les autres joueurs)
-	malédiction(les points autour du joueur disparaissent pendant 2-3 tours)
-	Boost (jouer deux fois au lieu d'une fois,2 tours après prise)
-	Aimant(3) 
-	Double point (3 tours);

Il sera également possible de privilégier la prise d'objet fixe avec la certitude d'avoir un objet favorable de son choix.
Parmi les objets fixes nous avons: 
-	Bombe qui s'active lorsque le joueur le décide (1-2 case(s) autour)
-	Boost (joue deux fois au lieu d'un 2-3 tour)
-	Saut (saute un mur , deux utilisations)
-	Aimant (attire les boules rayon 1 case 2 tours)
-       Bouclier ( utilisable 2 fois)

Il faut savoir que la plupart des objets sont utilisés intantanéments  mis à part la bombe et le saut(utilisé lorsque le joueur décide de franchir un mur) .

Afin de permettre aux IA d'approfondir leurs stratégies, nous avons décider de leur fournir l'état de la carte, l'état des autres joueurs et les scores.De cette manière les IA pourront se fixer des choix selon les conditions du moment.

