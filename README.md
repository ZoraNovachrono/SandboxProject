# Technical Documentation — Medieval Contract Builder (SandboxProject)

Technical overview, gameplay loop, and architectural specifications for the Unreal Engine **Medieval Contract Builder** project.

> **Inspirations:** *ARK / Valheim* (snapping & structural load physics), *Hydroneer* (resource purchasing & logistics), *PowerWash Simulator* (level-based contracts, restart flow & 3-star scoring), *Medieval Dynasty / Enshrouded* (medieval aesthetic & universe).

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
    // Planned extensions:
    // TArray<S_InventorySlot> ResourceCost;
    // float MaxLoadCapacity / StructuralWeight;
};
```

#### `F_MerchantTrade` / `DT_MerchantTrades`
```
struct F_MerchantTrade {
    FText Label;                      // Pack / offer display name (e.g., "Mason Pack", "Wood x2")
    int32 Price;                      // Cost in Gold
    TArray<S_InventorySlot> Items;    // 1 to N resource rewards (allows single x2 offers & mixed bundles)
};
```

---

## 4. Merchant, Economy & Reroll System

* **Gold Currency:** Player Gold is tracked centrally (e.g., on `BP_FirstPersonCharacter`) and displayed in a top corner of both `WBP_InventoryGrid` and `WBP_Shop`.
* **3-Slot Pack Offers:** `WBP_Shop` presents **3 offers** drawn from `DT_MerchantTrades` on the right side of the screen. Offers can contain a single boosted resource (`Wood x2`) or combined resource packs (`Wood + Stone`, `Stone + Iron`) to encourage cross-purchase planning.
* **Auto-Reroll on Purchase:** Buying any of the 3 offers grants its `Items` to `Inventory`, deducts `Price` from Gold, and immediately **rerolls all 3 slots**.
* **Exponential Manual Reroll:** A dedicated reroll button lets the player refresh the 3 slots manually at an **exponentially scaling Gold cost** (e.g., `BaseCost * 2^RerollCount`) that persists across the **entire level** without resetting on purchase.
* **Closing `WBP_Shop`:** Can be closed via the UI close button (`X`), pressing `Esc`, or walking out of the merchant's interaction zone.
* **Future Expansion:** A second specialized **barter merchant** (resource-for-resource trading) is planned for later phases.

---

## 5. Construction, Build Zone & Structural Physics

* **Dedicated Build Zone:** Placement is restricted to a designated build zone volume in each level; attempting to place outside shows the red ghost material (`M_Ghost_Preview_Red`) and prevents placement.
* **Resource Cost & Refund:**
  * Placing a piece checks `Inventory` for the required resources in `DT_BuildItems` and deducts them.
  * Manually dismantling a piece refunds its resource cost.
* **Structural Integrity (Valheim-inspired):**
  * Each piece has a material-dependent structural support limit (`Wood < Stone < Iron`, etc.) and transmits load to connected supports via `BPC_SnapPoint`.
  * **Ghost Preview Stability Feedback:** `BP_BuildPreview` color indicates placement validity and structural stability (green → yellow/orange near limit → red when out of zone).
  * **Overload Failure:** Placing a piece that exceeds the supported load causes it to break immediately (`BP_FracturedBuild`), refunding **50%** of its resource cost.

---

## 6. Contracts, Validation & Scoring (1–3 Stars)

* **Quest / Contract UI:** Displays the active noble's request (mandatory requirements, optional bonus objectives, remaining Gold).
* **NPC Validation:** Interacting with the client NPC (or representative) evaluates all pieces inside the dedicated build zone.
* **1–3 Star Rating:** Final score combines mandatory constraint completion, optional bonuses fulfilled, and **Gold saved**.
* **Game Over & Restart:** If the player cannot complete the mandatory build requirements (insufficient Gold/resources), the contract ends in **Game Over**, with level restart available from the level selection menu.

---

## 7. Roadmap & To-Do List

- [x] **Phase 1 — Core Inventory & Interaction:** `BP_FirstPersonCharacter`, `BPI_Interactable`, `Data_Inventory`, `S_InventorySlot`, `WBP_InventoryGrid` / `WBP_InventorySlot`, `BP_GrabItem`.
- [x] **Phase 2 — Modular Snapping & Destruction:** `BP_BuildBase`, `BPC_SnapPoint`, `BP_BuildPreview`, `BP_FracturedBuild`, `WBP_BuildMenu`, `DT_BuildItems`, `WBP_DestroyProgress`.
- [ ] **Phase 3 — Economy & Merchant Shop (`WBP_Shop`):**
  - Finalize `F_MerchantTrade` (`Label`, `Price`, `Items: Array<S_InventorySlot>`) & populate `DT_MerchantTrades`.
  - Add `Gold` variable to `BP_FirstPersonCharacter` and display Gold in a top corner of `WBP_InventoryGrid` and `WBP_Shop`.
  - Implement 3-slot random draw, purchase -> auto-reroll all 3 slots, exponential level-wide manual reroll button, and close via `X` / `Esc` / leaving merchant zone.
  - Add new resources (`Iron`, `Straw/Thatch`, etc.) with sprites and meshes from `Assets.blend`.
- [ ] **Phase 4 — Build Costs, Zone & Valheim Physics:**
  - Add resource costs & manual dismantle refunds to `F_BuildItem` / `DT_BuildItems`.
  - Enforce dedicated build zone placement restriction.
  - Implement material load capacity, stability color feedback on `BP_BuildPreview`, and overload fracture with 50% refund.
- [ ] **Phase 5 — Contracts, Quest UI, Scoring & Levels:**
  - Create Quest/Contract UI widget and Client NPC validation actor.
  - Implement 1–3 star scoring formula, Game Over state, and level selection / restart menu.
