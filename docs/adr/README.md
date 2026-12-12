# Architecture Decision Records (ADR) & Handoff Multi-IA

Ce dossier centralise les **décisions d'architecture (ADR)** et le **journal d'état courant** du projet **Medieval Contract Builder (UE 5.7)**.
Il permet à n'importe quelle IA (**Antigravity, Claude, Gemini**) de reprendre le travail exactement là où la précédente s'est arrêtée, sans perte de contexte.

---

## Règle de mise à jour (obligatoire pour toute IA)

1. **En début de session** : lire `docs/GDD.md` et la section **État courant & Handoff** ci-dessous.
2. **À chaque tâche terminée** (et **impérativement avant d'arriver à court de tokens / de contexte**) :
   - Mettre à jour la section **État courant & Handoff** (date, IA utilisée, résumé de ce qui a été fait, fichiers/assets UE modifiés, actions manuelles UE restantes, prochaine étape).
   - Créer un nouvel ADR numéroté (`000X-titre-court.md`) si une décision structurante d'architecture, de schéma de données ou de gameplay a été prise ou modifiée.
3. **Si une décision existante change** : ne pas supprimer l'ancien ADR — passer son statut à `Remplacé par ADR-000X` et créer le nouvel ADR.

---

## Index des ADRs

| ID | Titre | Statut | Date |
| :--- | :--- | :--- | :--- |
| [ADR-0001](./0001-architecture-generale-et-hub-personnage.md) | Architecture générale UE 5.7 Blueprints & hub `BP_FirstPersonCharacter` | Accepté | 2026-12-12 |
| [ADR-0002](./0002-economie-prix-calcules-et-boutique.md) | Économie, prix calculés depuis `Data_Inventory` et boutique `WBP_Shop` | Accepté (v2) | 2026-12-12 |
| [ADR-0003](./0003-construction-zone-et-stabilite-par-materiau.md) | Plateforme dédiée, aperçu binaire Vert/Rouge et stabilité par points | Accepté (v2) | 2026-12-12 |
| [ADR-0004](./0004-contrats-notation-criteres-et-sauvegarde.md) | Contrats du château, notation par critères (3 étoiles), Game Over & `USaveGame` | Accepté (v2) | 2026-12-12 |

---

## État courant & Handoff Multi-IA

- **Dernière mise à jour** : `2026-12-12` (par **Antigravity / Gemini**)
- **Dernier commit Git connu** : `9666943` (`Main Menu Start`, aligné avec `origin/main`)

### Ce qui est déjà en place dans le projet
- **Documentation & Multi-IA** :
  - `docs/GDD.md` : GDD v2 complet (14 sections/pages).
  - `docs/adr/` : Index, journal de handoff et ADR-0001 à ADR-0004.
  - `AGENTS.md`, `CLAUDE.md`, `GEMINI.md` : règles partagées (lecture GDD + ADR, mise à jour ADR avant fin de contexte, préférences d'affichage).
- **Unreal Engine 5.7 (`Content/`)** :
  - **Menus & Niveaux** : `WBP_MainMenu` et `Lvl_MainMenu` amorcés (`9666943`), `Config/DefaultEngine.ini` mis à jour (`e1bec39`).
  - **Inventaire** : `S_ItemData`, `Data_Inventory` (`Wood`, `Stone`), `S_InventorySlot`, `WBP_InventoryGrid` (avec badge Or en haut à droite), `WBP_InventorySlot`, `BP_GrabItem` (`BP_Wood`, `BP_Stone`).
  - **Personnage** : `BP_FirstPersonCharacter` (hub logique : trace, inventaire, variables `Gold=150` et `ShopRerollCount=0`, mode construction, `BP_BuildPreview`, `BPC_SnapPoint`, destruction `WBP_DestroyProgress`).
  - **Boutique** : `BP_Merchant` (`BPI_Interactable`), `WBP_Shop` (mise en page 3 slots à droite, badge Or en haut à droite, `Btn_CloseShop`, `Btn_Reroll`), `F_MerchantTrade` et `DT_MerchantTrades` créés (structure vide par défaut car l'API Python UE ne permet pas d'éditer les champs d'une `UserDefinedStruct`).
  - **Construction & Décors** : `BP_BuildBase` (`BP_WoodPalet`, `BP_WoodWall`), `BP_BuildPreview`, `BP_FracturedBuild`, `F_BuildItem`, `DT_BuildItems`, `WBP_BuildMenu`, `WBP_BuildSlot`, sets `/Game/Assets/Building` et `/Game/Assets/Building_Stone`.
  - **Référence archivée** : `BP_ResourceNode_Base`, `BP_Tree`, `BP_Rock` (non utilisés dans la boucle principale).
- **Blender** :
  - `Content/Assets/Castle.blend` ajouté (`e1bec39` : kit château).
  - `Content/Fab/WoodHammer/Assets.blend` : sets Bois et Pierre/Chaume déjà importés.

### Écarts identifiés entre l'existant UE et le GDD v2
1. `S_ItemData` / `Data_Inventory` : ajouter `UnitPrice` (`Integer`), puis ajouter les ressources `Straw` (Paille/Chaume) et `Iron` (Fer).
2. `F_MerchantTrade` / `DT_MerchantTrades` : selon le GDD v2 (**ADR-0002**), `F_MerchantTrade` ne contient **que** `Label` (`Text`) et `Items` (`Array<S_InventorySlot>`) — le champ `Price` est supprimé car calculé dynamiquement depuis `UnitPrice`.
3. `WBP_Shop` : implémenter dans l'`EventGraph` le calcul de prix des packs, tirage de 3 offres sans doublons, persistance des offres, auto-reroll après achat, reroll manuel plafonné (`min(5 * 2^n, min_pack_price)`), fermeture (`Btn_CloseShop`, `Échap`, sortie de zone).
4. `F_BuildItem` / `DT_BuildItems` : ajouter `ResourceCost`, `StabilityCost`, `SupportPoints`, `AnchorStabilityPoints`.
5. `BP_BuildPreview` : conserver uniquement Vert / Rouge (pas d'état orange), bloquer hors plateforme `3×3` (`12×12 m`).
6. Nouveaux systèmes GDD v2 à créer : `WBP_MainMenu`, `WBP_ContractSelect`, `WBP_PauseMenu`, Livre (`Tab` avec `WBP_InventoryGrid` + `WBP_ContractBriefing`), `WBP_ContractHUD`, `WBP_ConfirmDelivery`, `BP_Client`, `F_Contract` / `DT_Contracts`, `USaveGame`.

### Prochaines tâches recommandées (Semaines 1–2 du GDD)
1. Ajouter manuellement les champs dans les `UserDefinedStruct` UE (`S_ItemData.UnitPrice`, `F_MerchantTrade.Label` + `Items`, `F_BuildItem` stabilité/coût).
2. Remplir `Data_Inventory` et `DT_MerchantTrades` avec les 6 packs provisoires (section 9 du GDD).
3. Câbler la logique `EventGraph` de `WBP_Shop`, `BP_Merchant` (zone de sortie) et `BP_FirstPersonCharacter` (priorité `Échap` / `Tab` / `A`, synchro Or dans `WBP_InventoryGrid`).
4. Finaliser `WBP_MainMenu` et `WBP_PauseMenu`.
