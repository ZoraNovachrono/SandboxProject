# ADR-0003 : Plateforme dédiée, aperçu binaire Vert/Rouge et stabilité par points

- **Statut** : Accepté (v2)
- **Date** : 2026-12-12
- **Référence GDD** : Sections 3, 5, 6, 7, 8, 9, 10

## Contexte

Le jeu impose des contraintes physiques et spatiales inspirées d'*ARK* et *Valheim*, mais doit rester immédiatement lisible (pilier « Lisibilité immédiate ») et éviter toute punition frustrante lors de l'expérimentation.

## Décision

1. **Zone de construction fixe** : plateforme en pierre de `3 × 3` dalles de 4 m (`12 × 12 m`) au centre de la cour du château, alignée sur une grille de 2 m. Hors plateforme ou en chevauchement, la pose est refusée.
2. **Aperçu binaire Vert / Rouge uniquement** : `BP_BuildPreview` utilise exclusivement `M_Ghost_Preview_Green` (posable) et `M_Ghost_Preview_Red` (bloqué : hors zone, chevauchement ou stabilité insuffisante). **L'état orange/intermédiaire est supprimé.**
3. **Coûts et remboursements** :
   - La pose consomme `ResourceCost` (`DT_BuildItems`).
   - Le démontage manuel (clic droit maintenu + `WBP_DestroyProgress`) rembourse **100 %** des matériaux.
   - La casse structurelle en chaîne (`BP_FracturedBuild`) rembourse `Ceil(Quantité × 0,5)` par matériau (favorise le joueur sur les coûts impairs).
4. **Modèle de stabilité par points** :
   - Chaque pièce possède `StabilityCost` (poids) et `SupportPoints` (capacité) ou `AnchorStabilityPoints` (mur posé au sol).
   - Paramètres par matériau : Paille/Chaume (`1 / 2 / -`), Bois (`3 / 8 / 12`), Pierre (`5 / 15 / 20`), Fer (`6 / 22 / 28`).
   - Les décorations coûtent `0` stabilité (vérifient uniquement le chevauchement) ; les escaliers au sol n'entrent pas dans le calcul.
   - À la pose, la pièce puise sur la pièce voisine offrant le plus de points disponibles et propage son poids jusqu'au sol. Au retrait d'un support, les pièces devenues insuffisantes cassent en chaîne en marquant les nœuds déjà traités (`Visited` set) pour éviter toute boucle infinie.

## Conséquences

- Les collisions et l'orientation des `BPC_SnapPoint` doivent rester propres sur une grille de 2 m (et rotation à la molette).
- Le graphe de support doit stocker ses liens parents/voisins (ou recalculer proprement avec ensemble `Visited`) pour garantir l'absence de boucle lors de la casse en chaîne.
