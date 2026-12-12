# ADR-0002 : Économie, prix calculés depuis `Data_Inventory` et boutique `WBP_Shop`

- **Statut** : Accepté (remplace le modèle initial avec champ `Price` fixe et troc)
- **Date** : 2026-12-12
- **Référence GDD** : Sections 3, 6, 8, 9, 10

## Contexte

Lors du prototypage initial, `F_MerchantTrade` prévoyait un champ `Price` fixe par offre (et une première ébauche de troc). Le GDD v2 standardise l'économie autour d'une monnaie unique (**Or**) et d'un équilibrage piloté par les prix unitaires des matériaux.

## Décision

1. **Prix unitaire centralisé** : `S_ItemData` / `Data_Inventory` porte le champ `UnitPrice` (`Integer`) pour chaque ressource (`Wood=10`, `Straw=10`, `Stone=15`, `Iron=25`).
2. **Prix des packs calculé dynamiquement** : `F_MerchantTrade` ne contient **que** `Label` (`Text`) et `Items` (`Array<S_InventorySlot>`). Le prix affiché et débité dans `WBP_Shop` est calculé à la volée :
   $$\text{PrixPack} = \sum_{i} (\text{UnitPrice}_i \times \text{Quantité}_i)$$
3. **Tirage & persistance des 3 slots** :
   - `WBP_Shop` affiche 3 packs tirés de `DT_MerchantTrades` **sans doublons**.
   - Les 3 offres restent conservées tant que le joueur n'achète pas et ne relance pas (même s'il ferme puis rouvre la boutique).
   - L'achat d'une offre crédite `Inventory` (surplus au sol via `BP_GrabItem` si `MaxStack` / grille pleine), débite `Gold`, et **reroll automatiquement les 3 slots**.
4. **Reroll manuel plafonné et persistant sur le contrat** :
   $$\text{CoûtReroll}(n) = \min\big(5 \times 2^n,\; \min(\text{PrixPack dans } \text{DT\_MerchantTrades})\big)$$
   où `n` (`ShopRerollCount`) est conservé sur le contrat et **n'est pas réinitialisé** lors d'un achat.
5. **Fermeture & hors-périmètre** : fermeture par `Btn_CloseShop` (`X`), `Échap`, ou sortie de la zone de `BP_Merchant`. Le marchand ne rachète rien et les ressources restantes sont perdues en fin de contrat. Le marchand de troc est reporté hors périmètre minimum.

## Conséquences

- Supprimer tout besoin de maintenir des prix en double dans `DT_MerchantTrades` : modifier `UnitPrice` dans `Data_Inventory` met automatiquement à jour tous les packs et le plafond de reroll.
- Prévoir une fonction utilitaire pure (ex. `CalculateTradePrice`) utilisée à la fois pour l'affichage de `WBP_Shop`, la vérification d'achat et le calcul du plafond de reroll.
