# ADR-0001 : Architecture générale UE 5.7 Blueprints & hub `BP_FirstPersonCharacter`

- **Statut** : Accepté
- **Date** : 2026-12-12
- **Référence GDD** : Sections 1, 2, 5, 8

## Contexte

Le projet est développé en solo sur 9 semaines sous Unreal Engine 5.7 (Blueprints, UMG, Chaos Physics), sans module C++ dédié. L'itération rapide et la séparation données/logique sont prioritaires.

## Décision

1. **Tout en Blueprints + DataTables** : la logique reste 100 % Blueprint et les données de gameplay sont externalisées dans des `DataTable` (`Data_Inventory`, `DT_BuildItems`, `DT_MerchantTrades`, `DT_Contracts`).
2. **Hub central dans `BP_FirstPersonCharacter`** : la caméra, la trace d'interaction (`BPI_Interactable`), le tableau `Inventory` (`Array<S_InventorySlot>`), `Gold`, `ShopRerollCount`, le mode construction (`BP_BuildPreview`, `BPC_SnapPoint`), le calcul de stabilité, le démontage (`WBP_DestroyProgress`) et l'interface de sauvegarde sont pilotés depuis `BP_FirstPersonCharacter`.
3. **Niveau unique (la cour du château)** : les trois contrats partagent la même scène et la même plateforme de construction (`3 × 3` dalles de 4 m) ; la sélection devient une sélection de contrat (`WBP_ContractSelect`).
4. **Référence conservée** : les anciens nœuds de récolte (`BP_ResourceNode_Base`, `BP_Tree`, `BP_Rock`) restent dans le projet mais ne font plus partie de la boucle de jeu.

## Conséquences

- **Positif** : ajout de ressources, pièces, packs et contrats sans dupliquer de code Blueprint ; itération rapide sur l'équilibrage.
- **À surveiller** : `BP_FirstPersonCharacter` concentre beaucoup de responsabilités — isoler chaque domaine en fonctions/graphes nommés clairement (`Grab Item`, `UpdatePreview`, `CheckStability`, `Open/Close Book`, etc.).
- **Contrainte outillage** : les `UserDefinedStruct` UE 5.7 doivent avoir leurs champs créés/modifiés dans l'éditeur UE (non scriptable via `ue_python`).
