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

- **Dernière mise à jour** : `2026-12-19` (par **Antigravity / Gemini** ; précédente : `2026-12-19` par Claude)
- **Dernier commit Git connu** : `0b9b9e5` (`Documenter le GDD v2 et les décisions`)

### Ce qui est déjà en place dans le projet
- **Documentation & Multi-IA** :
  - `docs/GDD.md` : GDD v2 complet (10 sections).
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

### Audit du système marchand (2026-12-16, Claude, lecture seule des assets UE)

**État constaté (rien n'a été modifié dans Unreal)**
- `Data_Inventory` : 2 lignes (`Wood`, `Stone`) ; colonnes `Name, Icon, Description, MaxStack, SpawnObject`. **Pas de `UnitPrice`, pas de `Straw`, pas de `Iron`.**
- `DT_MerchantTrades` : **0 ligne**, et `F_MerchantTrade` n'a qu'un champ par défaut (`MemberVar_0`) : `Label` et `Items` n'existent pas encore.
- `WBP_Shop` : mise en page terminée (3 offres, prix, reroll, fermeture, or) et variables déjà déclarées : `CurrentOffers`, `OfferPrices`, `InventoryTable`, `TradesTable`, `PlayerCharacter`. L'EventGraph ne contient que les événements `Construct`, `PreConstruct` et `Tick`, **sans logique** ; les textes (« Lot de bois / 20 Or », « Pack maçon / 40 Or », « Lot de pierre / 45 Or ») sont des valeurs fixes à remplacer.
- `BP_Merchant` : implémente `BPI_Interactable`, sphère d'overlap, texte « Appuyer sur [E] pour commercer », création de `WBP_Shop` et ajout au viewport (`ShopWidget`). Pas de fermeture à la sortie de zone ni de gestion de `Échap`.
- `BP_FirstPersonCharacter` : `Gold` et `ShopRerollCount` existent ; cast vers `BP_Merchant` présent. `IA_Inventory` ouvre/ferme l'inventaire (pas encore de bascule `Tab` en mode construction).
- `_TestShop` : widget de test, à supprimer une fois `WBP_Shop` terminé.

**Écarts avec GDD v2 / ADR-0002** : `UnitPrice` absent, packs absents, prix fixes dans le widget, pas de tirage sans doublons, pas de persistance des offres, pas d'auto-reroll, pas de reroll plafonné, pas de fermeture `Échap` / sortie de zone, `Gold` initial à 150 au lieu du budget du contrat (300 / 500 / 600).

**Contrainte outillage** : les champs de `UserDefinedStruct` et les nœuds d'EventGraph ne sont pas scriptables via `ue_python` ; les étapes 1 à 5 ci-dessous se font à la main dans l'éditeur.

**Étapes marchand (ordre à respecter)**
1. `S_ItemData` : ajouter `UnitPrice` (Integer). Puis dans `Data_Inventory` : `Wood=10`, `Stone=15`, ajouter les lignes `Straw=10` et `Iron=25` (Icon et SpawnObject peuvent rester vides, mettre `MaxStack=50`).
2. `F_MerchantTrade` : supprimer `MemberVar_0` ; ajouter `Label` (Text) et `Items` (Array de `S_InventorySlot`). Pas de champ `Price`.
3. `DT_MerchantTrades` : saisir les 6 packs (GDD section 9) : Lot de bois (Wood×2), Pack charpentier (Wood×2, Straw×1), Lot de chaume (Straw×3), Pack maçon (Stone×2, Wood×1), Pack forge (Stone×1, Iron×1), Lot de pierre (Stone×3). Prix attendus : 20, 30, 30, 40, 40, 45.
4. `WBP_Shop` : fonction pure `CalculateTradePrice(Trade)` = somme `UnitPrice × Quantité` ; fonction `RollOffers` (3 packs distincts de `DT_MerchantTrades` dans `CurrentOffers`, appelée seulement si `CurrentOffers` est vide) ; `RefreshUI` (nom, contenu, prix de chaque offre, coût du reroll, or) ; `OnBuy(i)` (vérifie `Gold`, débite, ajoute à l'inventaire, surplus via `BP_GrabItem`, puis `RollOffers` sans toucher à `ShopRerollCount`) ; `OnReroll` : coût = `min(5 × 2^ShopRerollCount, prix du pack le moins cher)`, refus si `Gold` insuffisant, sinon débit, `ShopRerollCount++`, `RollOffers`.
5. `BP_Merchant` / `BP_FirstPersonCharacter` : fermer le shop par `Btn_CloseShop`, `Échap` ou fin d'overlap, **sans détruire** les offres (garder `CurrentOffers` sur le marchand ou le personnage pour qu'elles survivent à la fermeture) ; `Gold` initial = budget du contrat (à faire quand `DT_Contracts` existe).
6. Tests : acheter (or débité, offres renouvelées) ; relancer 3 fois (coûts 5, 10, 20 puis 20) ; fermer puis rouvrir (mêmes offres) ; or insuffisant (achat et reroll refusés) ; inventaire plein (surplus au sol) ; aucun doublon dans les 3 slots.

**Prochaine étape pour la prochaine IA** : vérifier dans l'éditeur que les étapes 1 à 3 sont faites (relire `Data_Inventory` et `DT_MerchantTrades` par `ue_python`), puis guider l'étape 4. Aucun nouvel ADR : les décisions restent celles d'**ADR-0002** (statut inchangé).

**Mise à jour 2026-12-18 (Claude, lecture des assets sauvegardés)**
- Interaction E : corrigée côté joueur (collision Visibility de la capsule du marchand + événement `Event Interactor` de `BPI_Interactable` implémenté dans `BP_Merchant`, qui crée `WBP_Shop`). La boutique s'ouvre.
- **Bug en cours** : à l'ouverture, curseur invisible et caméra qui bouge. Constat : ni `BP_Merchant` ni `WBP_Shop` n'appellent `Set Show Mouse Cursor` / `Set Input Mode`, et `WBP_Shop` n'a aucune logique (pas de `Event Construct`, pas de clic sur `Btn_CloseShop`, pas de `Remove from Parent`). `BP_FirstPersonCharacter` contient déjà ce schéma pour l'inventaire (`SetInputMode_GameAndUIEx`, `bShowMouseCursor`, `RemoveFromParent`) : s'en inspirer.
- **Correctif appliqué (résolu)** : dans `WBP_Shop`, `Event Construct` → curseur visible + `Set Input Mode Game And UI` (focus sur Self) + `Set Ignore Look Input` ; `Event Destruct` → curseur masqué + `Set Input Mode Game Only` + `Reset Ignore Look Input` ; `Btn_CloseShop` → `Remove from Parent` (`Échap` pas encore fait). `UI Only` bloquait le déplacement, il n'est pas utilisé. Dans `BP_Merchant` : relier les `Condition` des deux `Branch` (`Is Valid`, `Is in Viewport`) et `Owning Player` du `Create Widget`.
- Point d'attention outillage : `export_to_json_string` sur `Data_Inventory` / `DT_MerchantTrades` a fait tomber la connexion de l'éditeur deux fois ; ne pas l'utiliser.

**Mise à jour 2026-12-18 (soir, Claude)**
- Données marchand **vérifiées et conformes** : `Data_Inventory` (`Wood=10`, `Stone=15`, `Straw=10`, `Iron=25`, `MaxStack=50`) et `DT_MerchantTrades` (6 packs : `LotBois`, `PackCharpentier`, `LotChaume`, `PackMacon`, `PackForge`, `LotPierre`, avec `Label` et `Items`). Reste : `Straw` et `Iron` n'ont ni `Icon` ni `SpawnObject`.
- Boutique : ouverture avec E, curseur visible, caméra bloquée (`Set Ignore Look Input`), déplacement conservé, fermeture par `Btn_CloseShop`. Dans `Event Destruct`, ne jamais redonner le focus à Self (boucle infinie).
- **Reste à faire dans `WBP_Shop`** : `RollOffers` (3 packs sans doublon, seulement si `CurrentOffers` est vide), `RefreshUI`, achat (`Btn_Option1..3`), reroll (`Btn_Reroll`, coût `min(5 × 2^ShopRerollCount, pack le moins cher)`), ajout à l'inventaire via la fonction du personnage (à identifier), fermeture par `Échap`.

**Mise à jour 2026-12-19 (Antigravity / Gemini)**
- **Audit complet de `WBP_Shop`, `BP_Merchant` et `BP_FirstPersonCharacter` (export `.t3d` live)** :
  - `CalculateTradePrice` : `RowName` du second `GetDataTableRow` est bien relié à `Array Element Item Row Row Name` (corrigé par l'utilisateur), **mais** la variable membre `Total` n'est pas remise à `0` en début de fonction (chaque appel cumule les totaux précédents).
  - `RollOffers` : fait `GetDataTableRowNames(DT_MerchantTrades)` → `Array_Shuffle` → `Clear(CurrentOffers)` → `Clear(OfferPrices)` → un seul `Array_Add` sur `CurrentOffers` avec `NewItem` non câblé (manque la boucle `0..2` pour tirer 3 offres distinctes et remplir `OfferPrices` via `CalculateTradePrice`).
  - `RefreshOffer` et `RefreshUI` : vides (`FunctionEntry` uniquement).
  - `EventGraph` de `WBP_Shop` : `Construct` (curseur + `GameAndUI` + `SetIgnoreLookInput`) / `Destruct` / `Btn_CloseShop` en place, mais manque l'init de `PlayerCharacter`, l'appel conditionnel à `RollOffers` (si `CurrentOffers` vide) + `RefreshUI`, les événements `OnClicked` de `Btn_Option1..3` et `Btn_Reroll`, et `OnKeyDown` (`Échap`).
  - `BP_Merchant` : `Sphere` (`radius=200`, `GenerateOverlapEvents=true`) présent, mais dans `Event Interactor`, `IsValid` teste `NewParam` (le joueur) au lieu de `ShopWidget` — à corriger + ajouter `OnComponentEndOverlap(Sphere)` pour fermer `ShopWidget` à la sortie de zone.
  - Widgets de `WBP_Shop` à cocher **Is Variable** pour pouvoir les mettre à jour en Blueprint : `Txt_ShopGoldAmount`, `Txt_RerollCost`, `Txt_OfferName1..3`, `Txt_Price1..3`, `Txt_ItemName1_1..3_2`, `Txt_ItemQty1_1..3_2`, `HBox_Item1_2`, `HBox_Item2_2`, `HBox_Item3_2`.
- **Modifications appliquées dans Unreal (`ue_python`, compilées et sauvegardées)** :
  - `BP_FirstPersonCharacter` : `Gold` par défaut aligné à `300` (budget Contrat 1 du GDD v2) + ajout de la fonction stub `AddItemToInventory` (à câbler depuis la logique de `Grab Item` avec drop du surplus via `BP_GrabItem`).
  - `WBP_InventoryGrid` : texte d'aperçu `Txt_InventoryGoldAmount` mis à `300`.
  - `WBP_Shop` : ajout des fonctions stubs `GetMinPackPrice`, `GetCurrentRerollCost` et `TryBuyOffer` (les nœuds K2 et les cases `Is Variable` ne sont pas scriptables en Python UE 5.7).
- **Prochaine étape** : appliquer les corrections manuelles guidées dans `WBP_Shop`, `BP_Merchant` et `BP_FirstPersonCharacter.AddItemToInventory`, puis tester les 6 cas de validation de l'ADR-0002.

**Mise à jour 2026-12-19 (soir, Claude) - fin de session**
- `WBP_Shop` : `RollOffers`, `RefreshOffer`, `RefreshUI` (or, noms, prix) et `Event Construct` (cache de `PlayerCharacter` typé `BP_FirstPersonCharacter`, tirage seulement si `CurrentOffers` vide) sont en place et compilent sans erreur. À tester en jeu : 3 packs différents, mêmes packs après fermeture/réouverture.
- **Non fait** : clics `Btn_Option1..3` et `Btn_Reroll`, `TryBuyOffer`, `GetMinPackPrice` et `GetCurrentRerollCost` (stubs vides ; ne pas les mettre en `Pure`, ils contiennent une boucle), `Txt_RerollCost`, `OnKeyDown` (Échap), `AddItemToInventory` dans `BP_FirstPersonCharacter` (stub vide, à reprendre de « Grab Item » avec drop du surplus), `Txt_ItemName` (contenu des packs), `BP_Merchant` (`IsValid` sur `ShopWidget` + fermeture à la sortie de zone, fichier non sauvegardé depuis le 2026-12-18).
- Reroll (rappel) : coût = `min(5 × 2^ShopRerollCount, GetMinPackPrice)`, soit 5, 10, 20 puis 20 ; l'achat ne remet pas `ShopRerollCount` à zéro.
- Release : l'utilisateur prépare un build GitHub (Package Project Windows, archive zip, release avec tag). Les builds ne doivent pas être commités dans le dépôt.

### Prochaines tâches recommandées (Semaines 1–2 du GDD)
1. Ajouter manuellement les champs dans les `UserDefinedStruct` UE (`S_ItemData.UnitPrice`, `F_MerchantTrade.Label` + `Items`, `F_BuildItem` stabilité/coût).
2. Remplir `Data_Inventory` et `DT_MerchantTrades` avec les 6 packs provisoires (section 9 du GDD).
3. Câbler la logique `EventGraph` de `WBP_Shop`, `BP_Merchant` (zone de sortie) et `BP_FirstPersonCharacter` (priorité `Échap` / `Tab` / `A`, synchro Or dans `WBP_InventoryGrid`).
4. Finaliser `WBP_MainMenu` et `WBP_PauseMenu`.
