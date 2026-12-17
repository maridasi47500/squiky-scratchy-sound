# scratchy sound
- choisir si tu veux jouer un morceau de son à geste ou geste (en utilisant la technique) à son
- choisir de rechercher le feedback ou feedforward
- voir si on peut ecrire le son centroid du violon avec le violon electrique (brillant ou mat) (brillant ou mat)
- ecrire la force du violon dans les fenetres de force
- grincer ou faire des sifflements ou ne pas grincer
- 20 secondes de mémoire
- des photos du geste pour chaque styles ou compositeur(ou image animees courtes)
- des compositeur et des styles
- apprendre le style par les images

côté neuro (modèle interne, EEG, prédiction)
-

Important: *modèle interne + EEG + prédiction + violon en train de jouer*, il y a très peu d'articles. Presque tout vient du piano, et on transpose.

Voilà ce qui existe vraiment, du plus violon au plus général.

1. Le seul vrai article EEG violon actif

*Blanco et al. (2025), NeuroImage*: _Error monitoring and correction in violin performance: An EEG study_

15 cordistes experts, mélodie de 4 notes au violon, EEG pendant qu'ils jouent. Parfois on décale le feedback auditif d'un demi-semiton en temps réel, sans qu'ils le sachent.

Résultat: note fausse, qu'elle soit leur erreur naturelle ou manipulée, donne une *f-ERN frontale puis une P300*. Plus la f-ERN est grande, plus la correction du doigt est rapide.

Et nouveauté par rapport au piano: deux systèmes.
- *Rapide, frontal médian*: corrige vite quand la certitude est haute
- *Lent, pariétal postérieur*: accumule les preuves quand c'est incertain, avant de corriger

Pourquoi c'est différent du piano: au piano, la hauteur est fixée par la touche, pas besoin de feedback pour corriger. Au violon, instrument sans frettes, tu dois corriger en continu, comme la voix.

Limite pour toi: ça teste la *hauteur*, pas le timbre d'archet. Il n'y a pas encore d'équivalent EEG pour "pression d'archet fausse, timbre écrasé".

2. EEG violon, mais débutants et apprentissage du timbre

*Blanco et Ramirez (2019), Frontiers in Psychology*: _Evaluation of a Sound Quality Visual Feedback System for Bow Learning Technique in Violin Beginners: An EEG Study_

18 débutants sans expérience, exercice d'archet, EEG pendant qu'ils apprennent à produire un son stable en hauteur, dynamique et timbre, avec ou sans feedback visuel de qualité sonore.

C'est le plus proche de ta question timbre + EEG, mais ce sont des débutants, donc modèle interne pas encore construit.

3. EEG violonistes, mais en écoute, pas en jeu

*Koelsch et al. (1999)*: violonistes professionnels vs non-musiciens, MMN. Déviation de 1% par rapport à l'accord de la gamme. Les violonistes détectent pré-attentivement, les autres non. Modèle interne auditif de la justesse.

*Goydke et al. (2004)*: sons de violon, déviants en timbre, hauteur ou émotion, tous produisent une MMN. Le cerveau prédit aussi le timbre, pas que la note.

*Proverbio et al. (2014), Scientific Reports*: 9 violonistes pros et 8 clarinettistes pros regardent des vidéos geste + son congruents ou incongruents. EEG, vMMN. Un violoniste reconnaît une note fausse rien qu'à la position de la main sur la touche. Modèle interne audio-visuo-moteur.

4. Les articles piano qui fondent le modèle, à citer quand même

*Maidhof et al. (2009)*: _Nobody is perfect_. Différence EEG déjà *100 ms avant* la fausse note, avant le feedback auditif. Mécanisme: contrôle prédictif qui compare le résultat prédit au but.

*Ruiz, Jabusch et Altenmüller (2009)*: pre-ERN 70 ms avant l'erreur, même sans son.

*Maidhof (2013)*: revue _Error monitoring in musicians_. Résume tout: composante EEG avant l'erreur, feedback auditif pas nécessaire pour détecter, modèles internes directs.

*Ruiz et al. (2011)*: bursts bêta et thêta avant l'erreur, dès 120 ms pour le bêta.

5. Pas EEG, mais très proche: MEG portable violon

*Gibson et al., Nottingham, Imaging Neuroscience*: OPM-MEG en casque, 22 novices, violon sans métal. Les ondes bêta signalent si le résultat correspond à la prédiction. Après une seule leçon, ceux dont le bêta change le plus progressent le plus.

Ce n'est pas de l'EEG, c'est de la MEG, mais c'est la même logique de prédiction en jeu réel.

*En résumé pour ton sujet*: modèle interne EEG prédiction est prouvé au piano pour la hauteur, prouvé au violon depuis 2025 pour la hauteur et la correction, mais *pas encore prouvé au violon pour le timbre et les paramètres d'archet*. C'est un trou dans la littérature.



*1. Feedforward vs feedback auditif, le cœur du sujet*

- *The role of auditory feedback in the motor learning of music*: les modèles internes développés pendant des années prédisent le résultat auditif des commandes motrices, et l'image du son prédit est comparée au résultat réel en temps réel. Résultat clé: les avancés jouent aussi bien en silencieux qu'avec son, les débutants s'effondrent sans feedback. Une fois la correspondance geste-son apprise, l'exécution repose davantage sur le feedforward, car le feedback acoustique est trop lent pour réguler le jeu expert.
- *Ruiz, Jabusch et Altenmüller (2009)*: _Nobody Is Perfect_. Chez des pianistes experts, le cerveau signale l'erreur *100 ms avant* la note, donc avant tout feedback auditif. Les modèles internes prédisent les conséquences sensorielles et comparent au but. Transposable au violon pour l'attaque et le timbre.
- *Blanco et al. (2025, NeuroImage)*: _Error monitoring and correction in violin performance_. 15 cordistes experts, hauteur manipulée en temps réel d'un demi-ton. Deux systèmes: un rapide frontal qui corrige quand la certitude est haute, un lent pariétal qui accumule les preuves en cas d'incertitude. 89edecf31fd9

*2. Anticipation du geste d'archet, spécifiquement violon*

- *Schoonderwaldt (2013)*: _Perception and production of complex bowing movements_. Les mouvements d'archet doivent être planifiés à l'avance pour anticiper les événements futurs, et en détaché rapide le mouvement anticipatoire et le mouvement principal fusionnent en trajectoire circulaire.
- *Schoonderwaldt et Demoucron (2012)*: explication acoustique de l'avance: une bonne attaque sur la nouvelle corde exige que la force d'archet soit construite *avant* que la corde soit mise en vibration. C'est exactement ton "arriver plus vite au timbre".
- *Schoonderwaldt, thèse KTH (2009)*: _Mechanics and Acoustics of Violin Bowing_. La force d'archet domine totalement le contrôle du centroïde spectral, donc de la brillance du timbre. 0e11c082c5ab

*3. Imagerie auditive anticipatoire, la technique entraînable*

- *Keller, Dalla Bella et Koch (2010)*: _Auditory imagery shapes movement timing and kinematics_. L'effet se voit dès le premier geste, avant le son: imaginer le son modifie déjà l'amplitude et la force du mouvement.
- *Bishop, Bailes et Dean (2014)*: _Performing musical dynamics_. Contrairement aux novices, les experts ne sont gênés ni par la suppression du feedback ni par la perturbation de l'imagerie, ils changent de stratégie de planification.
- *Lotze (2013)*: _Kinesthetic imagery of musical performance_, revue. L'imagerie kinesthésique est surtout une stratégie de professionnels, car le modèle interne doit d'abord être construit par la pratique réelle.
- *Novembre et Keller (2011)*: _A grammar of action generates predictions in skilled musicians_. Les prédictions motrices fonctionnent sans feedback auditif, au niveau du but du mouvement. dd8a811c0b669e0b

*4. Perturbation du feedback, pour tester la dépendance*

- *Pitch-shifted auditory feedback during violin performance (JASA, 2025)*: une perturbation courte au milieu de la note ne déclenche aucune compensation, seulement à l'attaque. En milieu de note, les violonistes s'appuient plus sur le somatosensoriel que sur l'auditif.
- *Klein et al. (2022)*: _Follow the sound of my violin_. En répétant avec un enregistrement, les pros passent progressivement des indices auditifs externes à un modèle interne appris.

côté timbre et arceht (Schelleng, Guettler, palette sonore)
-

- schelleng , guettler, paltte sonore


*2. Régime fragile Helmholtz, seuils de rupture*
- *Schelleng (1973)*: _The bowed string and the player_. Diagramme force / distance au chevalet: entre force min et max, Helmholtz stable, dehors ça casse.
- *Schoonderwaldt, Guettler et Askenfelt (2008)*: _An empirical investigation of bow-force limits in the Schelleng diagram_. Test expérimental des limites, avec écarts importants sur la force minimum.
- *Guettler (2002)*: _On the creation of the Helmholtz motion_. À l'attaque, ce n'est plus vitesse mais *force + accélération* qui comptent. L'espace jouable est un triangle, le diagramme de Guettler.
- *Guettler et Askenfelt (1997)*: attaque acceptable seulement si le transitoire pré-Helmholtz dure max 50 ms en périodes prolongées, 90 ms en glissements multiples, sur sol à vide.

*3. Timbre = surtout force d'archet, pas point de contact seul*
- *Schoonderwaldt (2009)*: _The violinist's sound palette_. La force d'archet domine totalement le contrôle du centroïde spectral, donc de la brillance. Aussi: aplatissement de hauteur et fréquences graves anormales quand on force.
- *Guettler, Schoonderwaldt et Askenfelt (2003)*: _Bow speed or bowing position, which influences spectrum the most?_ Contre l'idée reçue: c'est la vitesse, plus que la position, qui change l'enveloppe spectrale. Aller vers le chevalet ne rend brillant que parce qu'on doit augmenter la force.
- *Schoonderwaldt, Guettler et Askenfelt (2003)*: incliner l'archet réduit la largeur du crin et booste les harmoniques aigus de 3 à 6 dB au-dessus du partiel 20. Paramètre secondaire propre au violon.

*4. Paramètres couplés et adaptés à chaque corde*
- *Schoonderwaldt (2009)*: _The player and the bowed string_. 4 violonistes et altistes, détaché pp/mf/f sur les 4 cordes: variations coordonnées des 3 paramètres, adaptation aux propriétés physiques de la corde et de l'instrument, en respectant l'espace jouable.
- *Askenfelt (1989)*: _Measurement of bowing parameters II_. Distance archet-chevalet, dynamique et limites de force mesurées en jeu réel.

*5. Anticipation spécifique: changements de corde et de sens*
- *Schoonderwaldt et Demoucron (2012)*: les changements de corde précèdent les changements de sens, parce qu'une bonne attaque exige que la force soit construite avant que la corde vibre.
- *Rasamimanana et Bevilacqua (2010)*: _Effort-based analysis of bowing movements_. Preuve d'anticipation dans un contrôle continu, différent du piano ou de la batterie où l'anticipation porte sur des frappes discrètes.
- *Schoonderwaldt et Demoucron (2009)*: méthode de mesure complète, paramètres principaux plus secondaires: inclinaison, tilt, skewness de l'archet. Aucun autre instrument n'a autant de degrés de liberté dans une seule main.



| type app | yes  or no |
| --- | --- |
| visual | yes |
| auditory | yes |
| emotional | no |
| traditional or custom | yes |

# squiky-scratchy-sound
