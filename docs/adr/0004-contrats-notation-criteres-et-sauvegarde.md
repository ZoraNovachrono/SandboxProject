# ADR-0004 : Contrats du château, notation par critères (3 étoiles), Game Over & `USaveGame`

- **Statut** : Accepté (v2)
- **Date** : 2026-12-12
- **Référence GDD** : Sections 2, 3, 4, 5, 6, 8, 9, 10

## Contexte

La v1 évoquait un score en points basé sur l'or restant et plusieurs niveaux par commanditaire noble. La v2 resserre le scope sur un niveau unique (cour du château) et une notation lisible inspirée de *PowerWash Simulator*.

## Décision

1. **Trois contrats dans le même niveau** (`DT_Contracts` / `F_Contract`) :
   - Contrat 1 (tutoriel) : *Cabanon de jardin* — Le jardinier (`300 Or`, seuil `90 Or`).
   - Contrat 2 : *Forge* — Le forgeron (`500 Or`, seuil `80 Or`).
   - Contrat 3 : *Boutique-laboratoire* — La sorcière alchimiste (`600 Or`, seuil `90 Or`).
2. **Notation binaire par critères (0 à 3 étoiles)** :
   - ★1 : Toutes les demandes principales sont validées (présence dans la zone + connexions `BPC_SnapPoint` cohérentes).
   - ★2 : Tous les bonus optionnels sont remplis sans exception.
   - ★3 : L'or restant dépasse le seuil du contrat (`SeuilOr`).
3. **Game Over différé à la livraison** : le joueur peut remodeler sa structure librement même à `0 Or`. Le Game Over n'est déclenché qu'au moment où il confirme « Livrer le contrat » (`WBP_ConfirmDelivery`) alors qu'une demande principale manque (0 étoile, retour à `WBP_ContractSelect`).
4. **Livre (`Tab`) & priorités d'entrée** :
   - Hors mode construction : `Tab` ouvre le livre à deux marque-pages (`WBP_InventoryGrid` + `WBP_ContractBriefing`).
   - En mode construction (`A`) : `Tab` ouvre `WBP_BuildMenu`.
   - `Échap` (ou `X`) ferme le menu/shop actif en priorité ; si aucun menu n'est ouvert, ouvre `WBP_PauseMenu`.
5. **Sauvegarde (`USaveGame`)** : automatique en fin de contrat et au retour au menu, manuelle depuis `WBP_PauseMenu`. Conserve meilleures étoiles/meilleur or par contrat et l'état de la partie en cours (inventaire, structure posée, offres & coût de reroll, or, contrat). Relancer un contrat remet la partie à zéro tout en gardant les records.

## Conséquences

- Implémenter en deux paliers pour réduire le risque (section 10 du GDD) : d'abord la sauvegarde des records par contrat (étoiles + meilleur or), puis la sérialisation complète de l'état de la partie en cours (pièces posées + offres de boutique).
