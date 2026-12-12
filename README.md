# Technical Documentation — Medieval Contract Builder (SandboxProject)

Technical overview, gameplay loop, and architectural specifications for the Unreal Engine **Medieval Contract Builder** project.

> **Reference Docs:**
> - Full Game Design Document (v2): [`docs/GDD.md`](docs/GDD.md)
> - Architecture Decision Records & Multi-AI Handoff: [`docs/adr/README.md`](docs/adr/README.md)
> - Shared AI Instructions (Antigravity / Claude / Gemini): [`AGENTS.md`](AGENTS.md)
>
> **Inspirations:** *ARK / Valheim* (snapping & structural load), *Hydroneer* (resource purchasing & logistics), *PowerWash Simulator* (contracts, restart & 3 stars), *Medieval Dynasty / Enshrouded* (medieval aesthetic & universe).

## 📋 Table of Contents

1. [Core Concept & Gameplay Loop](#1-core-concept--gameplay-loop)
2. [Overall Project Architecture](#2-overall-project-architecture)
3. [Main Classes, Blueprints & Structures](#3-main-classes-blueprints--structures)
4. [Merchant, Economy & Reroll System](#4-merchant-economy--reroll-system)
5. [Construction, Build Zone & Structural Physics](#5-construction-build-zone--structural-physics)
6. [Contracts, Validation & Scoring (1–3 Stars)](#6-contracts-validation--scoring-13-stars)
7. [Roadmap & To-Do List](#7-roadmap--to-do-list)

---

## 1. Core Concept & Gameplay Loop

The project shifted from a classic survival/harvesting loop to a **level-based medieval construction puzzle & economy game**:

1. **Contract Briefing:** A royal/noble client (King, Baron, Queen, Princess, Noble, or representative NPC) commissions a building project with **mandatory constraints**, **optional bonus requests**, and a starting **Gold budget**.
2. **Resource Purchasing (`BP_Merchant` & `WBP_Shop`):**
   - Manual world harvesting (`BP_Tree`, `BP_Rock`) is retired from the main loop (kept in project files as backup).
   - The player spends Gold at the merchant to buy **resource packs/bundles** (e.g., mixed bundles like `Wood + Stone`, `Stone + Iron`, or boosted single-resource offers like `Wood x2`), cross-optimizing purchases to save as much Gold as possible.
   - Purchasing any offer automatically **rerolls all 3 shop slots**. A manual **Reroll** button is also available with an **exponentially increasing Gold cost** for the entire level.
3. **Constrained Building & Structural Integrity:**
   - Building is only allowed inside a **dedicated construction zone** (`BP_BuildPreview` blocks placement outside).
   - Each building piece consumes resources from the player's inventory and refunds them on manual dismantling.
   - **Valheim-style load physics:** Materials have distinct load capacities (`Wood < Stone < Iron`, etc.). Exceeding a structure's supported load causes the newly placed piece to fracture (`BP_FracturedBuild`) and refund **50%** of its resource cost.
4. **Delivery & Rating:**
   - Talking to the client/representative NPC evaluates the build against mandatory constraints, optional requests, and remaining Gold to award a **score and 1 to 3 stars**.
   - Running out of resources/Gold before meeting mandatory constraints results in **Game Over**, allowing the player to restart the level from the level selection menu.

```
┌─────────────────────────┐     ┌─────────────────────────┐     ┌─────────────────────────┐
│  Client NPC / Contract  ├────►│  BP_Merchant (WBP_Shop) ├────►│ BP_FirstPersonCharacter │
│  (Budget & Objectives)  │     │  (3 Packs + Reroll)     │     │ (Gold & Inventory)      │
└────────────┬────────────┘     └─────────────────────────┘     └────────────┬────────────┘
             ▲                                                               │
             │ (Validate Build & 1-3 Stars)                                  ▼
┌────────────┴────────────┐                                     ┌─────────────────────────┐
│ Dedicated Build Zone    │◄────────────────────────────────────┤ Building & Load Physics │
│ (Constraints & Bonus)   │                                     │ (DT_BuildItems / Chaos) │
└─────────────────────────┘                                     └─────────────────────────┘
```

---

## 2. Overall Project Architecture

* **Engine & Implementation:** Unreal Engine 5.7 (Blueprints, UMG, Chaos Physics), single-player focus.
* **Core Logic Hub:** Centralized in `BP_FirstPersonCharacter` (camera, line-trace interaction via `BPI_Interactable`, inventory array `S_InventorySlot`, Gold management, build preview/snapping, and destruction hold gauge).
* **Data-Driven Design:**
  * `Data_Inventory` (`S_ItemData`) defines resources & items (`Wood`, `Stone`, upcoming `Iron`, `Straw/Thatch`, etc.).
  * `DT_BuildItems` (`F_BuildItem`) defines buildable pieces, mesh classes, fractured geometry, resource costs, and structural limits.
  * `DT_MerchantTrades` (`F_MerchantTrade`) defines merchant purchase packs and Gold prices.
* **3D Art Pipeline:** Modular medieval building meshes (Wood, Stone, Thatch/Straw, Iron) authored in `Content/Fab/WoodHammer/Assets.blend` and imported under `/Game/Assets/Building` and `/Game/Assets/Building_Stone`.

---

## 3. Main Classes, Blueprints & Structures

### Blueprints & Widgets

| **Asset** | **Type** | **Description** |
| :--- | :--- | :--- |
| `BP_FirstPersonCharacter` | Character | Handles camera, `BPI_Interactable` interaction trace, `Inventory` (`S_InventorySlot[]`), Gold balance, build preview (`BP_BuildPreview`), snapping, and destruction hold. |
| `BPI_Interactable` | Interface | Common interaction interface (`Interactor`) used by interactable world actors such as `BP_Merchant`. |
| `BP_Merchant` | Character | Merchant NPC implementing `BPI_Interactable`; opens `WBP_Shop` and manages shop zone exit closure. |
| `WBP_Shop` | User Widget | Right-aligned 3-slot merchant UI with pack contents, Gold prices, exponential manual reroll button, close button (`X` / `Esc`), and top-corner Gold display. |
| `WBP_InventoryGrid` / `WBP_InventorySlot` | User Widgets | Player inventory grid displaying `S_InventorySlot` stacks, drag-and-drop world spawning, and top-corner Gold display. |
| `WBP_BuildMenu` / `WBP_BuildSlot` | User Widgets | Construction catalog populated from `DT_BuildItems`. |
| `BP_BuildBase` (`BP_WoodPalet`, `BP_WoodWall`, etc.) | Actors | Modular placeable building pieces with `BPC_SnapPoint` sockets and structural load properties. |
| `BP_BuildPreview` | Actor | Ghost preview actor with snapping and validity feedback (`M_Ghost_Preview_Green`, `M_Ghost_Preview_Red`). |
| `BP_FracturedBuild` | Actor | Chaos Geometry Collection actor spawned when a piece is destroyed or breaks under structural overload. |
| `WBP_DestroyProgress` | User Widget | Progress gauge displayed while holding right-click to dismantle a build piece. |
| `BP_GrabItem` (`BP_Wood`, `BP_Stone`) | Actors | Physical world item actors with `Simulate Physics` enabled. |
| `BP_ResourceNode_Base` (`BP_Tree`, `BP_Rock`) | Actors | Legacy harvesting nodes kept in project for backup/reference. |

### Key Data Structures & Tables

#### `S_ItemData` / `Data_Inventory`
```
struct S_ItemData {
    FText Name;
    UTexture2D* Icon;
    FText Description;
    int32 MaxStack;
    TSubclassOf<BP_GrabItem> SpawnObject;
};
```

#### `S_InventorySlot`
```
struct S_InventorySlot {
    FDataTableRowHandle ItemRow;  // Reference to Data_Inventory row
    int32 Quantity;
};
```

#### `F_BuildItem` / `DT_BuildItems`
```
struct F_BuildItem {
    FName Name;
    UTexture2D* Icon;
    TSubclassOf<BP_BuildBase> BuildingClass;
    UGeometryCollection* FracturedGeometry;
    // GDD v2 extensions:
    // TArray<S_InventorySlot> ResourceCost;
    // int32 StabilityCost;
    // int32 SupportPoints;        // proposed
    // int32 AnchorStabilityPoints;
};
```

#### `F_MerchantTrade` / `DT_MerchantTrades`
```
struct F_MerchantTrade {
    FText Label;                      // Pack / offer display name (e.g., "Pack maçon", "Lot de bois")
    TArray<S_InventorySlot> Items;    // Price is calculated dynamically from Data_Inventory.UnitPrice
};
```

---

## 4. Merchant, Economy & Reroll System

* **Gold Currency:** Player Gold is tracked centrally on `BP_FirstPersonCharacter` and displayed in the top corner of both `WBP_InventoryGrid` and `WBP_Shop`.
* **3-Slot Pack Offers:** `WBP_Shop` presents **3 unique offers** (no duplicates) drawn from `DT_MerchantTrades` on the right side of the screen. Pack prices are computed dynamically as `Sum(UnitPrice * Quantity)` from `Data_Inventory`.
* **Auto-Reroll on Purchase:** Buying any of the 3 offers grants its `Items` to `Inventory` (dropping overflow via `BP_GrabItem`), deducts the computed price from `Gold`, and immediately **rerolls all 3 slots**.
* **Capped Exponential Manual Reroll:** A dedicated reroll button lets the player refresh the 3 slots manually at `min(5 * 2^n, cheapest pack price in DT_MerchantTrades)`, where `n` persists across the **entire contract** without resetting on purchase.
* **Closing `WBP_Shop`:** Can be closed via the UI close button (`X`), pressing `Esc`, or walking out of the merchant's interaction zone.
* **Future Expansion:** A second specialized **barter merchant** (resource-for-resource trading) is planned outside the minimum scope.

---

## 5. Construction, Build Zone & Structural Physics

* **Dedicated Build Zone:** Placement is restricted to a fixed `3 × 3` 4 m stone platform (`12 × 12 m`, `2 m` grid) in the castle courtyard; attempting to place outside shows `M_Ghost_Preview_Red` and blocks placement.
* **Resource Cost & Refund:**
  * Placing a piece checks `Inventory` for `ResourceCost` in `DT_BuildItems` and deducts it.
  * Manually dismantling a piece (`WBP_DestroyProgress`) refunds **100%** of its materials.
* **Structural Integrity (Valheim-inspired):**
  * Each piece has a material-dependent `StabilityCost` (weight) and `SupportPoints` / `AnchorStabilityPoints` (`Straw < Wood < Stone < Iron`) and propagates weight down through `BPC_SnapPoint` connections.
  * **Binary Ghost Preview:** `BP_BuildPreview` uses **only Green (valid) and Red (blocked)** — no intermediate orange state.
  * **Chain Collapse:** Removing a support triggers chain fractures (`BP_FracturedBuild`) on unsupported pieces (tracking visited pieces to prevent loops), refunding `Ceil(Quantity * 0.5)` of their materials.

---

## 6. Contracts, Validation & Scoring (1–3 Stars)

* **Single Level, 3 Contracts:** All three contracts take place in the castle courtyard (`DT_Contracts`: *Cabanon*, *Forge*, *Boutique-laboratoire*).
* **Book (`Tab`) & HUD:** `Tab` opens the two-tab book (`WBP_InventoryGrid` + `WBP_ContractBriefing`) or `WBP_BuildMenu` while in build mode (`A`). `WBP_ContractHUD` displays objectives and remaining Gold.
* **Criteria-Based 3 Stars:**
  * **★1:** All mandatory requirements validated in the build zone.
  * **★2:** All optional bonus objectives fulfilled.
  * **★3:** Remaining Gold exceeds the contract threshold (`SeuilOr`).
* **Game Over & Restart:** Triggered only upon delivery confirmation (`WBP_ConfirmDelivery`) if any mandatory requirement is missing (0 stars, return to `WBP_ContractSelect`).
* **Save System (`USaveGame`):** Auto-saves at contract end and menu return, plus manual save from `WBP_PauseMenu`.

---

## 7. Roadmap & To-Do List

See [`docs/GDD.md`](docs/GDD.md) (section 2) and [`docs/adr/README.md`](docs/adr/README.md) for the full 9-week plan and live task handoff status.

- [x] **Phase 1 — Core Inventory & Interaction:** `BP_FirstPersonCharacter`, `BPI_Interactable`, `Data_Inventory`, `S_InventorySlot`, `WBP_InventoryGrid` / `WBP_InventorySlot`, `BP_GrabItem`.
- [x] **Phase 2 — Modular Snapping & Destruction:** `BP_BuildBase`, `BPC_SnapPoint`, `BP_BuildPreview`, `BP_FracturedBuild`, `WBP_BuildMenu`, `DT_BuildItems`, `WBP_DestroyProgress`.
- [ ] **Phase 3 — Economy, Shop & Menus (Weeks 1–2):**
  - Add `UnitPrice` to `S_ItemData` / `Data_Inventory`, finalize `F_MerchantTrade` (`Label`, `Items`) & populate `DT_MerchantTrades`.
  - Implement `WBP_Shop` logic (calculated prices, 3 unique slots, auto-reroll, capped exponential reroll, close via `X` / `Esc` / exit zone), `WBP_MainMenu`, and `WBP_PauseMenu`.
- [ ] **Phase 4 — Platform, Preview & Stability (Weeks 3–4):**
  - Enforce `3 × 3` stone platform, binary Green/Red preview, mouse-wheel rotation, `100%` dismantle refund, point-based stability + `Ceil(Qty * 0.5)` chain collapse, and world overflow drop.
- [ ] **Phase 5 — Contracts, Book UI, Save & Polish (Weeks 5–9):**
  - Build `WBP_ContractHUD`, two-tab Book (`Tab`), `WBP_ConfirmDelivery`, `BP_Client`, `DT_Contracts`, `WBP_ContractSelect`, `USaveGame`, castle kit export, and audio/balancing.
