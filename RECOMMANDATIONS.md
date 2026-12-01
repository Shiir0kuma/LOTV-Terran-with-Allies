# Terran LOTV Allies : recommandations

Analyse du 2026-12-01 : le mod, `paiur01`, `paiur02` et `paiur03`.

**Mise à jour :** `paiur03_modif` est devenu `paiur03`, et l'ancienne carte `paiur03` a été supprimée.

Modifications faites ensuite, **pas encore testées en jeu** :
- **Mod :** l'APM de l'IA est à 5000. Le revenu du joueur a été réglé à **350 minerais / 125 gaz en `Add`**. `Triggers` et `Lib422022CB.galaxy` sont identiques dans le projet et dans le dossier du jeu.
- **Init du mod :** dans les 3 cartes, les réglages d'initialisation des IA et le ravitaillement fixé pour elles ont été retirés. Ils ne remplacent donc plus ceux d'`InitPlayer`. Les triggers de ressources infinies modifient toujours les minerais et le gaz, volontairement.
- **Bank de Kuro :** chaque carte a un trigger `Kuro Bank Upgrades`, qui lit la bank de P1 au début. Les récompenses d'upgrades gagnées sur paiur01 et paiur02 vont aussi à Kuro tout de suite.
- **Ressources des IA :** toutes les IA ont des minerais et du gaz renouvelés en continu.

Tout vient de la lecture des fichiers et de calculs. Le reste est à faire ou à décider. La difficulté générale sera revue plus tard.

## 1. Priorités

| # | Où | À faire |
|---|---|---|
| 1 | Les 3 cartes | Tester le revenu, l'APM, le ravitaillement de l'IA et les upgrades de Kuro |
| 2 | paiur02 | Ajouter un Baneling Nest à P2, ou retirer les Banelings de ses vagues |
| 3 | paiur01 | Vérifier si le joueur contrôle l'Hercules de P11 |
| 4 | paiur03 | Faire les tests de la section 6 |
| 5 | paiur01, paiur02 | Avant la sortie : retirer les commandes de debug et compléter les textes français |

## 2. Revenu du joueur, sans changer le coût des unités

**Réglage actuel : 350 minerais / 125 gaz par minute, en `Add`.** C'est ce réglage qu'il faut tester. L'estimation de 400 / 150 ci-dessous reste une référence ; dans ses tableaux, « Ancien réglage » et « Avec 500 » désignent l'ancien réglage.

### Estimation de départ

| | Ancien réglage, par minute | Conseillé, par minute |
|---|---|---|
| Minerais | `Add 500` | **`Add 400`** |
| Gaz | `SetTo 500` | **`Add 150`** |

Le revenu se règle dans le trigger `PassiveIncome` du mod. Il se lance toutes les 60 s de temps de jeu. Le réglage s'applique à toutes les cartes.

**[Fait] Le gaz est passé en `Add`.** Avec l'ancien `SetTo 500`, le gaz ne s'accumulait pas et tout ce qui dépassait 500 était perdu. Maintenant, le joueur peut économiser son gaz. Les niveaux de recherche coûtent au maximum 300 de gaz pièce.

### Pourquoi ce réglage

**L'Hercules produit 2 unités à la fois.** Sa file `que8` a `QueueCount = 2` et `QueueSize = 8`. C'est la seule file déclarée dans l'entrée `HerculesLander` du mod, qui contient aussi la recherche. Une recherche devrait donc occuper une des 2 lignes ; à confirmer en jeu. Cela remplace l'hypothèse « une unité à la fois » du rapport précédent.

Le tableau compare le revenu au coût de 2 lignes qui produisent sans arrêt. Les pourcentages concernent **les minerais seulement** :

| Exemple d'armée | Maximum dépensé par minute | Avec 500 | Avec 400 |
|---|---|---|---|
| Marines seuls | 600 / 0 | 83 % | 67 % |
| 3 Marines, 1 Medic (unités de paiur02) | 675 / 150 | 74 % | 59 % |
| 4 Marines, 1 Medic, 2 Marauders, 1 Firebat (unités de paiur03) | 726 / 158 | 69 % | 55 % |
| 4 Marines, 1 Medic, 2 Marauders, 1 Goliath, 1 Siege Tank, 1 Banshee | 569 / 231 | 88 % | 70 % |
| 1 Siege Tank, 1 Viking, 1 Banshee, 1 Thor, 1 Battlecruiser | 502 / 349 | 100 % | 80 % |

Ces armées sont des exemples que j'ai choisis. Une autre composition change le résultat, surtout pour le gaz.

- **Minerais :** 500 n'est pas excessif, mais permet de produire presque sans arrêt des unités chères. Avec 400, il faut choisir entre unités, recherches et Shiro, et les pertes coûtent plus cher. C'est 20 % de moins, soit 8 Marines par minute au lieu de 10.
- **Gaz :** sur 20 minutes, prenons toutes les recherches d'infanterie (armes et armure : 1050/1050) et un Shiro (500/500). Avec 400 minerais/min, il reste 6450 minerais pour les unités. Les armées de paiur02 et paiur03 demandent alors **148 à 149 gaz par minute** au total, d'où 150.
- **Selon la durée :** pour ces mêmes achats, il faudrait 168 à 169 gaz/min sur 15 minutes et 127 à 129 sur 30 minutes. 150 est donc un compromis. Ce budget ne compte ni les ressources de départ, ni le délai de 60 s avant le premier versement, ni les ressources ramassées. En comptant seulement 19 versements sur 20 minutes, il faut 151 à 152 gaz par versement, hors ressources de départ ; 150 reste proche.
- **Après ces achats :** il reste en moyenne environ 320 minerais/min pour les unités, soit 44 à 48 % de la production maximale avec les armées de paiur02 et paiur03.

### Comparaison avec les alliés de paiur03

Voici le coût des vagues divisé par la durée de leur cycle. Les défenses, les bâtiments et les autres pertes ne sont pas comptés. Pour les Daelaam, j'ai utilisé les coûts standards : Zealot 100/0, Dragoon 125/50, Immortal 250/100.

| Vagues | Minerais / gaz par minute |
|---|---|
| Kuro au départ | 117 / 0 |
| Daelaam au départ | 258 / 50 |
| Daelaam avec leur avant-poste | 650 / 167 |
| Kuro avec ses 3 bâtiments et ses 2 avant-postes | 1083 / 354 |
| **Joueur, réglage conseillé** | **400 / 150** |

Le joueur compte beaucoup au début. Ensuite, les vagues de Kuro peuvent dépasser son revenu, ce qui récompense la prise des bâtiments et des avant-postes.

### Pour les prochaines missions

Garder **400 minerais** et augmenter le gaz avec les unités débloquées :

| Unités disponibles | Minerais / gaz par minute |
|---|---|
| Infanterie (paiur01 à paiur03) | **400 / 150** |
| Véhicules et premiers vaisseaux | 400 / 200 |
| Armée lourde (Thor, Battlecruiser) | 400 / 300 |

Les deux dernières lignes sont calculées sur 20 minutes, avec les mêmes achats et les exemples d'armées ci-dessus. Pour faire toutes les recherches (3300/3300), il faudra plus de gaz ou moins d'unités.

### Ajuster après un test

Partir du réglage actuel, 350 / 125. Pendant une partie, noter les ressources non dépensées à 5, 10 et 15 minutes. Les seuils ci-dessous sont des repères à ajuster :

- **Plus de 800 minerais en réserve, sans économiser exprès :** essayer 300.
- **Hercules souvent arrêté et armée impossible à remplacer, même sans trop de recherches :** essayer 400.
- **Plus de 400 gaz inutilisé :** essayer 100. **Gaz toujours à 0 avec beaucoup de minerais :** essayer 150.
- Changer une seule ressource à la fois.

### Cas particuliers

- **paiur01 :** je n'ai trouvé aucune action de script qui donne au joueur l'Hercules placé pour P11, alors que le document de design prévoit que le joueur en reçoive un. Si le joueur ne le contrôle pas, le revenu ne lui sert pas à produire avec cet Hercules. Toutes les 240 s, `PlayerReinforcement` vise aussi à ramener l'armée à 25 Marines, 6 Medics et 10 Marauders avec des renforts gratuits pris chez P11. Un remplacement complet vaut 2700/550, soit jusqu'à 675/138 par minute. Si le joueur contrôle l'Hercules, ces renforts s'ajoutent au revenu et peuvent fausser l'équilibrage.
- **paiur02 :** le joueur reçoit l'Hercules au lancement de la base de Kuro. Comme `PassiveIncome` n'a pas de condition, le revenu peut s'accumuler avant. Le script gère des ressources à ramasser, mais mon scan n'en a trouvé aucune placée sur la carte.
- **paiur03 :** 2 `NaturalMinerals` sont placés sur la carte. Je n'ai pas vérifié combien ils donnent.
- **Ressources de départ :** 100/0 sur paiur01, 100/50 sur paiur02 et 250/100 sur paiur03. Garder ces valeurs pour le premier test.

### Sources et limites

- **Temps de production, recherches et Shiro :** fichiers du mod.
- **`que8` :** [AbilData de Swarm](https://raw.githubusercontent.com/SC2Mapster/SC2GameData/master/mods/swarm.sc2mod/base.sc2data/GameData/AbilData.xml), dans [SC2GameData](https://github.com/SC2Mapster/SC2GameData). Ce dépôt n'est plus mis à jour. Je n'ai trouvé aucune autre définition dans le mod ni dans les `AbilData` consultés (Core, Liberty, Void, campagnes Liberty, Swarm et Void, et VoidStory).
- **Coût des autres unités :** données Liberty de SC2GameData. Parmi les 10 unités des exemples, aucune n'est modifiée dans le `UnitData` de VoidStory consulté. Comparer quand même quelques coûts avec ceux affichés en jeu.
- **Ravitaillement :** non compté dans ces calculs. S'il bloque le joueur, il produira moins que prévu.

## 3. Mod

### APM de l'IA
- **[Fait, non testé]** `AISetAPM(joueur, 5000)` est dans `InitPlayer`, pour les joueurs 2 à 15.
- Le jeu utilise `D:\StarCraft II\Mods\LOTVTerran_Allies.SC2Mod`. Après une modification du mod dans le projet, y copier les fichiers modifiés.
- **[À tester]** L'IA réagit-elle bien avec cet APM ? Son démarrage pourrait remettre l'ancienne valeur.
- **[À tester]** Les triggers du mod se lancent-ils ? Les scripts des cartes n'appellent pas sa librairie, mais le moteur la lance peut-être tout seul. Vérifier que le revenu arrive après 60 s. Cela montre que la librairie tourne, pas que l'APM fonctionne.

### Hercules et joueur
- **[À décider]** `Hercules` a 1000 PV, 500 boucliers et 0 de ravitaillement. `HerculesLander`, celui des cartes, n'a pas ces bonus : les données Liberty indiquent 500 PV et 6 de ravitaillement utilisé. Si les bonus lui étaient destinés, les mettre aussi sur `HerculesLander`.
- **[À tester]** Le joueur P1 est-il bloqué par le ravitaillement ? `InitPlayer` ne règle pas le sien et je n'ai trouvé aucun bâtiment de ravitaillement placé pour lui. paiur02 ajoute 8 à trois endroits.

### Progression
- **[À prévoir]** Seuls Marine (paiur01), Medic (paiur02), Marauder et Firebat (paiur03) sont débloqués. Il faudra ajouter les unités des missions suivantes.
- **[À décider]** Les améliorations de bunker et de tourelle de paiur03 doivent-elles rester pour les missions suivantes ? Si oui, il faut les écrire dans la bank `TerranLOTVAllies` et les relire dans `Unlock Upgrades`. Pour l'instant, paiur03 n'écrit rien dans la bank.

## 4. paiur01

- **[À vérifier en premier]** Le contrôle de l'Hercules de P11 par le joueur (voir section 2).
- **[À corriger avant la sortie]** Taper `killzerg` dans le chat tue les unités de P12 dans une région. Les commandes `S2` et `Stage2` ont aussi encore leurs événements de chat ; leurs conditions n'ont pas été vérifiées.
- **[Bâtiments ajoutés, à tester]** P2 a maintenant un Fleet Beacon pour son `Carrier`, et P5 un Infestation Pit pour ses `SwarmHostMP`. Vérifier que les IA produisent ces unités.
- **[À corriger]** Objectif des ruches : le script le termine bien à 3 (`HiveMax = 3`). Le « /4 » noté dans le TODO vient sans doute des données de la campagne, car la carte ne les modifie pas. Vérifier le nombre requis de l'objectif `PAiur01Bonus01`.
- **[À tester]** Dans les boucles de P2 et P5, rien ne laisse un temps réservé à la reconstruction entre deux vagues. Vérifier que l'IA reconstruit ses pertes, surtout quand les vagues grossissent.
- **[À revoir]** Je n'ai pas vu de contrôle de fin de partie dans les 4 triggers de vagues.
- **[Textes]** Il manque 16 textes en français. Leur affichage en jeu n'a pas été testé.
- **[Nettoyage, plus tard]** 13 triggers semblent inutilisés, et certains ont été coupés volontairement. Les vérifier un par un avant de les supprimer.
- **[TODO existant]** Ajouter les dialogues, dont l'introduction des avant-postes par Selendis à Hive 01. Régler les bullies du dernier avant-poste Daelaam.

## 5. paiur02

- **[Fait, à tester]** `Init 02 Players` ne met plus le ravitaillement à 200 ni les ressources de départ des IA à 10000. Vérifier surtout que Kuro continue à produire après avoir reçu sa base.
- **[À corriger]** Les vagues de P2 demandent 6 Banelings (puis 2 de plus avec un autre trigger), mais P2 n'a toujours pas de Baneling Nest. Ajouter le bâtiment ou retirer l'unité.
- **[À corriger avant la sortie]** Retirer les commandes `S2`/`Stage2` et `S3`/`Stage3`. Leurs conditions n'ont pas été vérifiées.
- **[À revoir]** Je n'ai pas vu de contrôle de fin de partie dans les 4 boucles de vagues.
- **[Textes]** Il manque 7 textes en français.
- **[Nettoyage, plus tard]** Des triggers semblent inutilisés, notamment `GroupDarkProtoss` et `FirstAttackQ`. Les vérifier avant de les supprimer.
- **[Ne pas changer]** La défaite et l'objectif liés à Zeratul sont désactivés volontairement.

## 6. paiur03

### Vagues ennemies (nerf et décalage faits, à tester)

| Ennemi | Petites vagues | Première vague complète | Ensuite |
|---|---|---|---|
| P2 | 3:10, 6:35 | 10:00 | Toutes les 6 min |
| P3 | 3:55, 7:35 | 12:00 | Toutes les 6 min, dont 1 raid de Mutalisks toutes les 3 vagues (le premier à 18:00) |
| P8 | 5:20, 8:45 | 14:00 | Toutes les 6 min |

Ce sont les heures de **départ**, comptées à partir du lancement des vagues (`Start Waves`). Les vagues complètes partent à 2 min d'écart. Dans la simulation, elles arrivent à au moins 87 s d'écart, même si les trajets sont 50 % plus longs que la ligne droite.

**À respecter :** P2, P3 et P8 doivent garder le **même cycle de 360 s**. Si un seul change, les vagues finiront par se rejoindre. Les tailles se règlent dans `Update Wave Strength`.

### Trajets des alliés et buff des Daelaam (faits, à tester)

| Allié | 1 | 2 | 3 |
|---|---|---|---|
| Kuro | Avant-poste est | Avant-poste du centre, en passant par l'est | Alterne : est (cellule 3), puis centre (base Zerg) |
| Daelaam | Avant-poste ouest | Avant-poste du centre | Reste à l'ouest (`West02`, vers la cellule 4) |

- Le trajet est choisi quand la vague est commandée. Pour un avant-poste, elle vise la position d'un ennemi encore en vie, choisi au hasard.
- **Vagues des Daelaam :** 4 Zealots et 3 Dragoons au départ, puis 7 Zealots, 4 Dragoons et 3 Immortals avec leur avant-poste. Ils ont aussi les upgrades d'attaque, d'armure et de boucliers au sol de niveau 1.
- **À décider :** quand la cellule 3 est libérée, Kuro continue d'aller à l'est une fois sur deux. On peut lui faire viser la base de P8.

### À tester
1. Les Daelaam construisent les Gateways prévus et tiennent face à P2 (10:00), puis P3 (12:00, par l'ouest).
2. Kuro résiste à P8 (première vague complète à 14:00). Les vagues ennemies arrivent bien séparément.
3. Les 3 bâtiments de Kuro atterrissent, débloquent leurs unités et peuvent construire leurs add-ons. L'IA ne bâtit pas sur leurs points d'atterrissage.
4. P3 utilise les bâtiments tech ajoutés dans le coin et produit ses variantes HotS.
5. Les vagues passent le pont ouest et les plateformes centrales.
6. Les alliés passent bien par les 3 ponts : est-centre, base alliée-centre et ouest. Ils attaquent tous les ennemis des avant-postes, y compris les bâtiments.
7. Les alliés peuvent maintenant libérer des cellules sans le joueur. Pour prendre l'avant-poste est, il faut détruire le mécanisme qui bloque la cellule 2. Vérifier que cela ne rend pas la mission trop facile.

### À décider ou corriger
- **[À décider]** `TeachWarpGatesQ` et `IntroduceUnpoweredWarpGatesQ` sont encore lancés alors que les Daelaam gardent leurs Gateways. La capacité Deploy Pylon (`GPTier1Power1`) est aussi encore activée. Les garder ou les retirer.
- **[À décider]** P2 et P8 ne peuvent pas remplacer leurs `Carrier` placés sans Fleet Beacon. Ce n'est utile à corriger que si ces Carriers doivent revenir. Leurs vagues utilisent `CarrierAiur`, qui n'en a pas besoin.
- **[Texte, peu important]** Il manque 1 texte français, utilisé seulement dans un message de debug de `Victory`.
- **[Option pour plus tard]** Limiter certains bunkers de Kuro à 4 Marines choisis.

### Ne pas changer
- **Gateways Daelaam :** les garder et **ne pas** donner `SOAWarpTech` à P7. Cette amélioration transforme ses Gateways en WarpGates et bloque la construction de nouvelles Gateways.
- **Ravitaillement de l'IA :** c'est maintenant `InitPlayer`, dans le mod, qui le règle. Les valeurs fixées dans la carte ont été retirées, y compris celles de `AI Give Resources`.
- **Voix de l'objectif bonus :** elles restent ; seul le titre a été changé.

## 7. Réglages communs aux cartes

### Ressources des IA

| Carte | IA incluses | Fonctionnement toutes les 10 s |
|---|---|---|
| paiur01 | P2 à P12 | Ajoute 2000 à chaque ressource qui est sous 1500 |
| paiur02 | P2 à P10 | Remet chaque ressource à 10000 |
| paiur03 | P2 à P8 | Remet chaque ressource à 10000 |

Sur paiur02 et paiur03, le trigger s'arrête pendant les cinématiques et une fois la partie terminée. Sur paiur03, P4 possède les bâtiments abandonnés et P5 les cellules. Vérifier que P4 ne produit rien avant que Kuro récupère ses bâtiments.

### Upgrades de Kuro

- **Au début :** Stimpack, ShieldWall, StabilizerMedPacks et AdvancedMedicTraining sont lus dans la bank de P1. Kuro est P9 sur paiur01 et paiur02, et P6 sur paiur03.
- **Si un upgrade est ajouté à la bank :** l'ajouter dans `Unlock Upgrades` (mod) **et** dans `Kuro Bank Upgrades` (chaque carte).
- **Upgrades concernés :** seulement ceux de la bank. Les recherches faites dans l'Hercules ne sont pas données à Kuro.

## 8. Points vérifiés sur les 3 cartes

- Le scan n'a trouvé aucune référence cassée vers une unité, un point, une région, une caméra ou un décor.
- Il n'a trouvé aucun nom de point en double ni aucun texte anglais manquant.
- Les trois cartes utilisent les mêmes dépendances, et la bank `TerranLOTVAllies` est déclarée sur chacune.
- Ce scan ne remplace pas un test en jeu. Sa recherche de triggers inutilisés peut se tromper.
