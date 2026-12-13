# Terra Nova

Jeu de colonisation entre amis, en ligne. Le launcher l'installe et le met à jour.

## 1.2.0-rc1 (13 décembre 2026)

Version d'essai. Toute la table doit avoir la même version.

### Nouveautés

- Cinq nouvelles cartes : Caldeira, Quatre caps, Croissant, Isthme et Estuaire.
- Nouvelle interface de partie : quatre coins autour d'une île bien plus grande. H masque l'interface.
- Échanges sans fenêtre : les offres et les réponses sortent de la carte de chaque joueur.
- Nouvelle salle d'attente, avec l'île de la partie au fond. Les invités voient tous les réglages.
- « Prêt » pour chaque joueur : la partie part dès que tous le sont, sinon après un décompte.
- Partie publique ou privée, au choix dans la salle d'attente.
- Vol après les Pillards : le choix se fait sur l'île, par une bannière sur chaque victime.

### Améliorations

- Chaque île tirée au hasard porte un nom.
- L'île du menu principal change de forme à chaque lancement.
- Les bots et les civilisations d'une partie locale se règlent dans la salle d'attente.
- Banque : le bouton affiche et prélève le coût exact.
- Défausse, Abondance et Monopole se choisissent au-dessus de la main, plateau visible.
- Nouveaux menus et nouvelles options, lisibles jusqu'à 150 %.

## 1.1.1 (13 décembre 2026)

### Améliorations

- L'île est affichée plus grand, et se recadre quand des cartes Savoir arrivent en main.

### Corrections

- Rejouer la même île ne redonne plus les mêmes dés ni la même pioche.
- Partie reprise : un joueur qui perd la connexion en salle d'attente garde son siège.
- Le Marché et la fin de partie tiennent dans l'écran avec une interface à 125 % ou 150 %.
- Banque : une ressource qui te manque reste en rouge au survol et une fois choisie.
- Un raid ferme le Marché avant la défausse.

## 1.1.0 (12 décembre 2026)

### Nouveautés

- Les Merveilles se construisent, une carte Savoir par tour : 1 Prestige visible de tous. En main, elles ne valent rien.
- Fin de partie en réseau : le host ramène toute la table à la salle d'attente, avec le même code et les mêmes sièges.
- Le décor des tuiles montre leur abondance : un mouton, un tas de briques, un filon ou une parcelle de blé par point, deux arbres en forêt.
- L'île se choisit par un nombre ou un texte, avec un bouton pour la tirer au hasard. Aussi en partie locale.

### Améliorations

- Textes nets à toutes les résolutions.
- Rendu du plateau en Vulkan, avec repli sur OpenGL.
- Le numéro de la tuile reste visible sous les Pillards.
- Merveilles construites affichées sur la carte de chaque joueur.
- Rendement des emplacements masqué par défaut.
- Le menu principal n'est plus limité à 30 images par seconde.

### Corrections

- Les noms ne sont plus coupés sur les cartes des joueurs.
- Bords lissés sur les pastilles de couleur, les jetons et les dés.

## 1.0.1 (10 décembre 2026)

### Nouveautés

- Âge de chaque joueur affiché en chiffre romain sur sa carte.
- Les moutons broutent dans les pâturages.

### Améliorations

- Interface plus nette en 1920x1080.
- Textes plus courts et plus directs.
- Onglets espacés et alignés (options, fin de partie).
- Dos de carte net pendant la pioche.

### Corrections

- Un clic sur le bouton profil ouvert le ferme sans le rouvrir.

## 1.0.0 (10 décembre 2026)

### Nouveautés

- Huit couleurs de joueur au choix.
- Menu de partie sur Échap.
- Dernières constructions et cases productrices mises en évidence.
- Animation de pioche des cartes Savoir.
- Moutons sur les pâturages.

### Améliorations

- Les bots attendent la fin des animations.
- Dés plus lents.
- Main en rouge au-delà de 7 cartes.
- Écran de fin : meilleur score de chaque colonne marqué.
- Infobulles moins larges.

### Corrections

- Le marché se vide après un échange.
- Les parties terminées ne restent plus dans les sauvegardes.
- Marge manquante dans les onglets de l'écran de fin.

## 1.0.0-rc2 (8 décembre 2026)

- Le jeu s'installe et se met à jour avec le launcher, plus besoin de décompresser un zip.
- Les profils, réglages et sauvegardes sont maintenant dans `%APPDATA%\.terranova\data`. Ceux de l'ancienne version sont récupérés au premier lancement.
- Le téléchargement est plus léger.

## 1.0.0-rc1 (7 décembre 2026)

Première version complète.

- Parties à 3 ou 4 en ligne (avec un code ou dans la liste des parties publiques), en réseau local ou contre des bots.
- Si tu perds la connexion, tu peux revenir dans la partie. Les parties se sauvegardent et se reprennent plus tard.
- Plateau en 3D, avec quatre civilisations qui changent d'âge à mesure qu'elles gagnent du Prestige.
- Un marché pour échanger, le Codex et le Conseiller pour apprendre les règles.
- Réglages du son et de l'image, mode daltonien, vitesse des animations.
- Discord affiche la partie en cours.
