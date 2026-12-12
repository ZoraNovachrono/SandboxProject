# Game Design Document — Medieval Contract Builder (v2)

*Date : 11 décembre 2026 · Auteur : Quentin*

## Ce qui change par rapport à la v1

La v2 fixe les règles de notation et de stabilité et ramène le périmètre à un niveau unique, le château, avec trois contrats.

- **Notation par critères** : une étoile par critère rempli, au lieu d'un score en points (section 6).
- **Stabilité par matériau** : chaque matériau a un poids et une capacité de support différents (section 6).
- **Niveau unique** : le château sert de décor à tous les contrats ; la sélection de niveau devient une sélection de contrat (section 5).
- **Choix des pièces** : `Tab` ouvre directement le menu de construction quand le mode construction est actif (section 4).
- **Doc technique alignée** : le prix des packs est calculé, l'état orange n'existe plus et le Game Over arrive à la livraison (section 8).
- **Menus** : le menu principal et la sélection de contrat entrent dans le périmètre (section 2).

---

## 1. Vision, pitch et piliers de design

- **Pitch** : un jeu de construction médiévale et de gestion économique en vue à la première personne. Le joueur achète des packs de ressources chez un marchand, bâtit une structure sur une plateforme en pierre au cœur d'un château, respecte les contraintes d'un contrat et obtient jusqu'à 3 étoiles selon la qualité de la livraison et l'or économisé.
- **Cadre** : projet de 4e année, 9 semaines, en solo, sous Unreal Engine 5.7 (Blueprints, UMG, Chaos Physics). Inspirations : *ARK* et *Valheim* (snapping et charge), *Hydroneer* (achat et logistique), *PowerWash Simulator* (contrats, relance, 3 étoiles), *Medieval Dynasty* et *Enshrouded* (univers médiéval).
- **Public et plateforme** : joueurs PC au clavier et à la souris, amateurs de jeux de construction et de puzzles. Une sortie Steam n'est envisagée que si le jeu est terminé.
- **Format** : contrats de 10 à 20 minutes, pensés pour l'expérimentation et la rejouabilité afin de viser l'or maximal et les 3 étoiles.

### Piliers

- **Optimisation et remodulation** : acheter malin plutôt que farmer, et pouvoir ajuster ou démonter sa structure sans punition absurde.
- **Lisibilité immédiate** : voir en un coup d'œil ce qui est demandé, l'or restant, et si une pièce est posable (vert) ou bloquée (rouge).
- **Contrainte concrète** : composer avec l'espace de la plateforme, les connexions par `SnapPoint`, le poids des matériaux et les exigences du client.

---

## 2. Périmètre, définition de « terminé » et planning

Le jeu est terminé quand un joueur peut lancer le menu principal, entrer dans le niveau du château, acheter chez le marchand et livrer au moins un contrat. Tout le reste est une cible ou une extension.

| Priorité | Contenu |
| :--- | :--- |
| **Minimum (terminé)** | Menu principal, niveau du château, marchand et boutique, plateforme de construction, un contrat jouable (le tutoriel du cabanon), validation et notation, Game Over et relance, menu pause |
| **Cible** | Trois contrats progressifs, stabilité par matériau avec casse en chaîne, sélection de contrat, sauvegarde `USaveGame`, UI du livre complet |
| **Si le temps le permet** | Échelles en plus des escaliers, audio complet, guide pas à pas du tutoriel |
| **Pas cette fois** | Marché de troc (ressource contre ressource), récolte manuelle (`BP_Tree` et `BP_Rock` restent dans le projet en référence), Steam |

### Planning sur 9 semaines

1. **Semaines 1 à 2 — Économie, marchand et menus** : `UnitPrice` dans `Data_Inventory`, prix des packs calculés, `WBP_Shop` (3 slots sans doublons, auto-reroll, reroll plafonné), menu principal (en cours), menu pause avec priorité `Échap`.
2. **Semaines 3 à 4 — Plateforme, aperçu et stabilité** : plateforme en pierre, aperçu vert et rouge, rotation à la molette, démontage à 100 %, stabilité par matériau, casse en chaîne à 50 % arrondi au supérieur, drop au sol si l'inventaire est plein.
3. **Semaines 5 à 6 — Contrats, validation et sauvegarde** : `WBP_ContractHUD`, livre (`Tab`) avec marque-pages, `WBP_ConfirmDelivery`, validation par `SnapPoint` et zone, étoiles, sélection de contrat, `USaveGame`. Le cabanon de jardin sert de premier contrat de test.
4. **Semaines 7 à 8 — Contrats forge et laboratoire, équilibrage** : création et playtest des deux contrats restants, calibrage des budgets, prix, stabilité et seuils, escaliers.
5. **Semaine 9 — Finitions et soutenance** : stabilisation UE 5.7 et Chaos, finitions UI et audio, préparation de la démo.

Les assets nouveaux (PNJ, accessoires, décors des contrats) doivent être prêts avant la semaine 5 ; la liste est en section 7.

---

## 3. Boucle de gameplay

Le joueur enchaîne cinq étapes par contrat, et peut remodeler sa structure librement jusqu'à la livraison, même à 0 Or.

1. **Briefing** : un client du château confie un bâtiment avec un budget d'or de départ, des contraintes obligatoires, des bonus optionnels et une citation d'ambiance.
2. **Achat de ressources (`BP_Merchant`, `WBP_Shop`)** : le prix d'un pack est la somme des `UnitPrice × Quantité` de ses matériaux. Acheter une offre renouvelle automatiquement les 3 slots. Un reroll manuel les renouvelle aussi, à un coût croissant plafonné au prix du pack le moins cher de `DT_MerchantTrades`. Deux offres identiques n'apparaissent pas ensemble, et les offres restent affichées tant qu'on n'achète ni ne relance.
3. **Construction sur la plateforme en pierre** : en mode construction, l'aperçu est vert si le placement est valide (dans la zone, sans chevauchement, stabilité suffisante) et rouge sinon. La pose consomme les ressources de l'inventaire ; si l'inventaire est plein (`MaxStack`), le surplus tombe au sol (`BP_GrabItem`).
4. **Démontage et casse** : maintenir le clic droit démonte une pièce et rembourse 100 % de ses matériaux. Retirer un support retire ses points de stabilité ; les pièces qui n'en ont plus assez cassent en chaîne (`BP_FracturedBuild`) et rendent 50 % de leurs matériaux, arrondis au supérieur pour favoriser le joueur.
5. **Livraison** : le joueur parle au client, clique sur « Livrer le contrat » et confirme. Les ressources non utilisées sont perdues. Si toutes les demandes principales sont validées, le contrat rapporte au moins 1 étoile ; sinon c'est 0 étoile et un Game Over, avec retour à la sélection de contrat pour recommencer.

---

## 4. Contrôles, menus et UI

Le jeu se joue au clavier et à la souris, en vue à la première personne (`BP_FirstPersonCharacter`). Les touches `ZQSD` sont celles d'un clavier AZERTY ; une table de remappage sera nécessaire si le jeu sort sur Steam.

| Entrée | Action |
| :--- | :--- |
| `Z, Q, S, D` | Se déplacer |
| `Espace` | Sauter |
| `A` | Activer ou désactiver le mode construction |
| `Tab` | Ouvrir le livre (inventaire et cahier des charges) ; en mode construction, ouvrir le menu de construction pour choisir la pièce |
| `Molette` | Faire pivoter la pièce en aperçu |
| `Clic gauche` | Poser la pièce si l'aperçu est vert |
| `Clic droit maintenu` | Démonter la pièce visée (`WBP_DestroyProgress`) |
| `E` | Ramasser, parler au marchand ou au client, interagir |
| `Échap` ou `X` | Fermer le menu ou le shop ouvert ; sans menu ouvert, ouvrir le menu pause |

### Menus et widgets

- **Menu principal (`WBP_MainMenu`)** : jouer, sélection de contrat, quitter. En cours de développement.
- **Sélection de contrat (`WBP_ContractSelect`)** : liste des trois contrats avec meilleures étoiles et meilleur or restant.
- **Menu pause (`WBP_PauseMenu`)** : reprendre, relancer le contrat, sauvegarder, retour au menu principal.
- **Livre (`Tab`)** : un seul livre avec deux marque-pages : Inventaire (`WBP_InventoryGrid`) et Cahier des charges (`WBP_ContractBriefing`, avec le bouton « Livrer le contrat »). En mode construction, `Tab` ouvre à la place le menu de construction (`WBP_BuildMenu`), qui liste les pièces de `DT_BuildItems` ; les objectifs restent visibles dans le HUD.
- **HUD (`WBP_ContractHUD`)** : objectifs obligatoires, bonus et or restant.
- **Boutique (`WBP_Shop`)** : 3 slots, or en haut, auto-reroll à l'achat, reroll manuel plafonné.
- **Confirmation (`WBP_ConfirmDelivery`)** : confirmation de livraison avec alerte de Game Over si une demande principale est incomplète.

---

## 5. Niveau, plateforme de construction et contrats

Le jeu se déroule dans un seul niveau, la cour d'un château, qui sert de décor à tous les contrats. Le château est inspiré du chantier de Guédelon (tours rondes à toit conique, chemin de ronde, logis) et d'un manoir écossais en pierre ; il est assemblé à partir de 15 pièces réutilisables sur une grille de 2 m.

**Plateforme de construction** : `3 × 3` dalles de 4 m (`12 × 12 m`) au centre de la cour, avec une grille de 2 m comme le sol des pièces. La plateforme est fixe et identique pour tous les contrats ; hors plateforme, l'aperçu reste rouge. Le marchand et les clients se tiennent dans la cour, autour de la plateforme.

### Contrats proposés

Trois clients habitent la cour. Le premier contrat sert de tutoriel : il fait découvrir l'achat, le snapping, la stabilité et la livraison avec un budget généreux ; l'échec y est possible. Si le temps le permet, un guide l'accompagne : seuls les matériaux du cabanon sont achetables et l'aperçu reste rouge partout sauf à l'emplacement prévu. Les chiffres sont des propositions à calibrer en playtest (section 9).

| N° | Contrat | Client | Demandes principales | Bonus | Emprise indicative |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Cabanon de jardin (tutoriel) | Le jardinier | 4 murs, 1 toit, 1 porte, en bois et chaume | 1 fenêtre, 1 fleur murale | `4 × 4 m` |
| 2 | Forge | Le forgeron | 4 murs en pierre, 1 toit, 1 porte, 1 cheminée, 1 enclume | 1 torche murale | `6 × 4 m` |
| 3 | Boutique-laboratoire | La sorcière alchimiste | 4 murs, 1 toit, 1 porte, 2 murs fenêtrés, 1 table, un étage en bois sur murs en pierre | 1 étagère, 1 tableau | `6 × 6 m` |

**Citations d'ambiance possibles** :
- Le jardinier : « Mon cabanon doit tenir debout avant les premières gelées »
- Le forgeron : « Un feu qui tire bien, une enclume qui ne bouge pas »
- La sorcière : « Il me faut de la lumière, et un sol qui ne s'effondre pas sous mes fioles »

Les clients nobles de la v1 (roi, baron, reine, princesse) ne figurent pas dans ces trois contrats ; ils restent des idées à reprendre si le jeu dépasse trois contrats.

---

## 6. Systèmes : économie, construction, stabilité et notation

### Économie et marchand

- **Or** : stocké sur `BP_FirstPersonCharacter` et affiché en haut du livre et de la boutique.
- **Prix d'un pack** : somme des `UnitPrice × Quantité` de ses matériaux, lus dans `Data_Inventory`.
- **Reroll manuel** : coût = `min(5 × 2^n, prix du pack le moins cher de DT_MerchantTrades)`, où `n` est le nombre de rerolls manuels déjà faits dans le contrat. Un achat ne remet pas `n` à zéro.
- **Fin de contrat** : les ressources non utilisées sont perdues ; le marchand ne rachète rien.
- **Marchand de troc** : prévu hors périmètre minimum.

### Construction

- La pose consomme les ressources du `ResourceCost` de la pièce ; le démontage rend 100 %.
- Les objets décoratifs (tableau, fleur murale, étagère, torche murale) ne coûtent aucun point de stabilité mais bloquent l'aperçu en rouge en cas de chevauchement.
- Les escaliers posés au sol n'entrent pas dans le calcul de stabilité.

### Stabilité par matériau

Un matériau plus lourd supporte plus de pièces mais pèse plus sur celles qui le portent. Chaque pièce a donc deux valeurs : un **poids (`StabilityCost`)**, qui s'ajoute à la charge de toutes les pièces en dessous, et une **capacité (`SupportPoints`)**, le total de charge qu'elle peut porter. Un mur au sol a un **capital d'ancrage (`AnchorStabilityPoints`)** à la place de la capacité. À la pose, la pièce puise ses points sur la pièce voisine qui en a le plus de disponibles ; son poids est ensuite transmis le long de la chaîne jusqu'au sol, et chaque pièce traversée perd ce poids de ses points disponibles.

| Matériau | Poids (`StabilityCost`) | Capacité (`SupportPoints`) | Ancrage d'un mur au sol (`AnchorStabilityPoints`) |
| :--- | :--- | :--- | :--- |
| Paille / chaume | 1 | 2 | aucun (toit seulement) |
| Bois | 3 | 8 | 12 |
| Pierre | 5 | 15 | 20 |
| Fer | 6 | 22 | 28 |

*Exemple* : un mur de pierre posé au sol offre 20 points et chaque mur de pierre pèse 5. On peut donc empiler 4 murs au-dessus ; le 5e est refusé en rouge. Si une pièce de la chaîne n'a pas assez de points disponibles, la pose est bloquée en rouge. Retirer une pièce retire ses points ; celles qui n'en ont plus assez cassent en chaîne, les pièces déjà traitées étant marquées pour éviter toute boucle. Une pièce cassée rend `Ceil(Quantité × 0,5)` de ses matériaux : 1 donne 1, 2 donne 1, 3 donne 2.

### Notation et Game Over

Chaque contrat vaut jusqu'à 3 étoiles, une par critère rempli.

| Étoile | Critère |
| :--- | :--- |
| 1 | Toutes les demandes principales sont validées |
| 2 | Les bonus optionnels sont remplis (tous, sans exception) |
| 3 | L'or restant dépasse le seuil du contrat |

Si une demande principale manque au moment de confirmer la livraison, le résultat est 0 étoile et un Game Over. Le score en points (1 point par Or, seuils X, Y et Z) de la v1 est supprimé.

La validation vérifie la présence des pièces demandées et leurs connexions via `BPC_SnapPoint` dans la zone. Règle pratique : au moins 4 murs et 1 toit reliés, à ajuster par contrat.

### Sauvegarde (`USaveGame`)

Automatique à la fin d'un contrat et au retour au menu, manuelle depuis le menu pause. Elle garde les meilleures étoiles et le meilleur or restant par contrat, ainsi que l'état de la partie en cours (inventaire, structure posée, offres et coût de reroll, or, état du contrat). Relancer un contrat repart de zéro en conservant les meilleurs résultats.

---

## 7. Direction artistique, audio et assets

- **Direction artistique** : univers médiéval inspiré de *Medieval Dynasty* et d'*Enshrouded*, en pierre dorée, bois et toits de tuiles ou de chaume. Les pièces sont modélisées dans Blender (`Content/Fab/WoodHammer/Assets.blend`) puis importées sous `/Game/Assets/Building` et `/Game/Assets/Building_Stone`. L'aperçu de pose est vert (posable) ou rouge (bloqué), sans état intermédiaire.
- **Audio (à produire)** : ouverture et fermeture du livre et des menus, achat et reroll, rotation, snapping et pose, maintien et fin du démontage, fracture, validation du contrat et attribution des étoiles.

### Liste des assets

| Asset | Statut |
| :--- | :--- |
| Set bois : sol, murs, porte et fenêtre de 4 m, toits, faîtages, pignons, battant de porte | Fait et importé |
| Set pierre et paille : mêmes pièces, battant en bois renforcé de fer | Fait et importé |
| Kit du château (15 pièces : murs, porte, tours, logis, toits, escalier, dalle) | Modélisé dans Blender, à exporter vers Unreal |
| Dalle de la plateforme de construction | À repasser en pierre (elle est en sable dans le kit) |
| PNJ : marchand, jardinier, forgeron, sorcière alchimiste | À générer plus tard |
| Accessoires des contrats : enclume, cheminée, table | À générer plus tard |
| Décor sans coût de stabilité : tableau, fleur murale, étagère, torche murale | À générer plus tard |
| Icônes et meshes des ressources Fer et Paille | À générer plus tard |
| Pièces constructibles en fer | À définir |
| Interface du livre, marque-pages, icônes d'étoiles | À créer |
| Sons de la liste ci-dessus | À produire ou à intégrer |

---

## 8. Architecture technique

La logique principale reste centralisée dans `BP_FirstPersonCharacter`, et les données sont dans des DataTables (`Data_Inventory`, `DT_BuildItems`, `DT_MerchantTrades`, `DT_Contracts`). Les éléments marqués « proposé » n'existent pas encore dans le projet.

### Blueprints et widgets

| Élément | Type | Rôle |
| :--- | :--- | :--- |
| `BP_FirstPersonCharacter` | Character | Caméra, trace d'interaction (`BPI_Interactable`), inventaire (`S_InventorySlot[]`), or, mode construction, aperçu et snapping, stabilité, casse en chaîne, sauvegarde |
| `BPI_Interactable` | Interface | Interaction commune : marchand, clients, objets |
| `BP_Merchant` et `WBP_Shop` | Character et widget | Boutique à 3 slots sans doublons, offres conservées, auto-reroll, reroll plafonné |
| `BP_Client` *(proposé)* | Character | Client du contrat (jardinier, forgeron, sorcière) : briefing, livraison |
| `BP_BuildBase` et `BP_BuildPreview` | Actors | Pièces modulaires avec `BPC_SnapPoint` ; aperçu vert ou rouge |
| `BP_FracturedBuild` et `BP_GrabItem` | Actors | Fracture Chaos et objets physiques au sol |
| `WBP_MainMenu` et `WBP_ContractSelect` *(proposés)* | Widgets | Menu principal et choix du contrat |
| `WBP_PauseMenu` | Widget | Relance, sauvegarde, retour au menu principal |
| `WBP_ContractHUD`, `WBP_ContractBriefing`, `WBP_ConfirmDelivery` | Widgets | Résumé en jeu, cahier des charges, confirmation de livraison |
| `WBP_InventoryGrid`, `WBP_BuildMenu`, `WBP_DestroyProgress` | Widgets | Inventaire, menu de construction (`Tab` en mode construction), jauge de démontage |
| `USaveGame` *(proposé)* | Classe de sauvegarde | Meilleures étoiles et or restant par contrat, état de la partie en cours |

### Structures et DataTables

| Structure | Champs clés |
| :--- | :--- |
| `S_ItemData` et `Data_Inventory` | `Name`, `Icon`, `Description`, `MaxStack`, `SpawnObject`, `UnitPrice` |
| `S_InventorySlot` | `ItemRow`, `Quantity` |
| `F_BuildItem` et `DT_BuildItems` | `Name`, `Icon`, `BuildingClass`, `FracturedGeometry`, `ResourceCost`, `StabilityCost`, `SupportPoints` *(proposé)*, `AnchorStabilityPoints` |
| `F_MerchantTrade` et `DT_MerchantTrades` | `Label`, `Items` (le prix est calculé, il n'y a plus de champ `Price`) |
| `F_Contract` et `DT_Contracts` *(proposés)* | `Client`, `Citation`, `Budget`, `DemandesPrincipales`, `Bonus`, `SeuilOr` |

---

## 9. Équilibrage provisoire

Toutes les valeurs ci-dessous sont des points de départ cohérents entre eux, à recalibrer après les premiers tests. Un contrat bien joué laisse une marge de 15 à 20 Or au-dessus du seuil : il faut acheter sans gaspiller pour obtenir la 3e étoile.

### Prix unitaires et packs

| Matériau | Prix unitaire |
| :--- | :--- |
| Bois | 10 Or |
| Paille / chaume | 10 Or |
| Pierre | 15 Or |
| Fer | 25 Or |

| Pack | Contenu | Prix (somme) |
| :--- | :--- | :--- |
| Lot de bois | Bois × 2 | 20 Or |
| Pack charpentier | Bois × 2, Paille × 1 | 30 Or |
| Lot de chaume | Paille × 3 | 30 Or |
| Pack maçon | Pierre × 2, Bois × 1 | 40 Or |
| Pack forge | Pierre × 1, Fer × 1 | 40 Or |
| Lot de pierre | Pierre × 3 | 45 Or |

Le pack le moins cher coûte 20 Or : le reroll manuel coûte donc 5, 10, puis 20 Or et reste à 20 Or ensuite.

### Coût des pièces (en unités de matériau)

| Pièce | Coût |
| :--- | :--- |
| Sol 2 × 2 m, mur de 2 m, demi-pignon, pan de toit, faîtage | 1 unité |
| Mur porte ou fenêtre de 4 m | 2 unités |
| Cheminée | 3 Pierre |
| Enclume | 2 Fer |
| Table | 2 Bois |
| Décoration (tableau, fleur, étagère, torche) | 1 Bois, 0 point de stabilité |

### Budgets et seuils des trois contrats

| Contrat | Budget | Coût de référence (demandes principales) | Coût avec bonus | Or restant avec bonus | Seuil d'or (étoile 3) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1. Cabanon | 300 Or | 180 Or | 190 Or | 110 Or | 90 Or |
| 2. Forge | 500 Or | 395 Or | 405 Or | 95 Or | 80 Or |
| 3. Laboratoire | 600 Or | 470 Or | 490 Or | 110 Or | 90 Or |

*Détail du coût de référence* :
- **Cabanon** = 6 murs et 1 porte en bois (80) + 4 demi-pignons (40) + 6 pièces de toit en chaume (60).
- **Forge** = 8 murs et 1 porte en pierre (150) + 4 demi-pignons (60) + 9 pièces de toit (90) + cheminée (45) + enclume (50).
- **Laboratoire** = 6 murs, 1 porte et 2 murs fenêtrés en pierre (180) + 6 demi-pignons (90) + 9 pièces de toit (90) + table (20) + étage en bois de 9 sols (90).

### Stabilité

Valeurs de la section 6 : poids de 1 à 6 par pièce, capacité de 2 à 22, ancrage de 12 à 28 pour un mur au sol. La décoration pose 0 point.

---

## 10. Décisions, risques et points ouverts

### Décisions actées

- **Vert (posable) et rouge (bloqué) seulement** : l'état orange est supprimé.
- **Prix des packs calculés depuis `Data_Inventory`** : offres persistantes jusqu'à un achat ou un reroll manuel.
- **Stabilité par points**, avec poids et capacité selon le matériau ; le poids est transmis jusqu'au sol et la casse se propage en chaîne au retrait d'un support.
- **Casse** : remboursement de 50 % arrondi au supérieur, pour favoriser le joueur ; démontage manuel : 100 %.
- **Étoiles** : 1 pour les demandes principales, 2 pour tous les bonus, 3 pour l'or restant au-dessus du seuil.
- **Game Over uniquement à la confirmation de la livraison** si une demande principale manque.
- **Un seul niveau, le château**, pour tous les contrats ; le cabanon de jardin sert de tutoriel, avec échec possible et guide optionnel ; la plateforme en pierre est fixe et identique pour tous les contrats.
- **`Tab`** ouvre le livre (inventaire et cahier des charges), ou le menu de construction en mode construction ; `Échap` prioritaire pour fermer un menu ; menu pause dès le début.
- **Ressources non utilisées perdues** à la fin du contrat.
- **Sauvegarde automatique et manuelle** ; relance d'un contrat à zéro en gardant les meilleurs résultats.

### Risques et parades

| Risque | Parade |
| :--- | :--- |
| 9 semaines en solo pour le jeu, les menus, les assets et l'audio | Verrouiller le minimum (un contrat jouable) avant la cible, et repousser audio et échelles |
| Casse en chaîne qui boucle ou fait tout tomber | Marquer les pièces déjà traitées et tester sur de petites structures d'abord |
| Sauvegarde de la structure posée (sérialiser chaque pièce) | Commencer par sauvegarder meilleures étoiles et or ; ajouter la partie en cours ensuite |
| Équilibrage des prix, poids et seuils | Valeurs de départ en section 9, ajustées après chaque playtest |
| Assets nouveaux à produire avant la semaine 5 | Liste en section 7 ; commencer par le cabanon (tutoriel) |
| Clavier AZERTY seulement | Table de remappage si une sortie Steam se confirme |

### Points ouverts

Aucun point ouvert pour l'instant.
