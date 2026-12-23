<style>
  /* Obere Theme-Leiste & Buttons ausblenden */
  #header, header, .header, .btn, a.btn {
    display: none !important;
  }
  #main_content_wrap, .wrapper, section {
    margin-top: 0 !important;
    padding-top: 20px !important;
  }

  /* Schwebendes Inhaltsverzeichnis oben rechts */
  .floating-toc {
    position: fixed;
    top: 16px;
    right: 16px;
    z-index: 9999;
    background-color: #1c1f24;
    color: #f0f0f0;
    border: 1px solid #444;
    border-radius: 8px;
    padding: 8px 14px;
    box-shadow: 0 8px 24px rgba(0,0,0,0.6);
    max-width: 280px;
    font-size: 14px;
  }
  .floating-toc summary {
    cursor: pointer;
    font-weight: 600;
    color: #ffffff;
    list-style: none;
    user-select: none;
  }
  .floating-toc summary::-webkit-details-marker { display: none; }
  .floating-toc ol {
    margin: 10px 0 4px 0;
    padding-left: 20px;
    max-height: 75vh;
    overflow-y: auto;
  }
  .floating-toc li { margin: 4px 0; }
  .floating-toc a { color: #79b8ff; text-decoration: none; }
  .floating-toc a:hover { text-decoration: underline; }
</style>

<details class="floating-toc">
  <summary>📑 Table of Contents</summary>
  <ol>
    <li><a href="#core-concept">Core Concept</a></li>
    <li><a href="#controls-and-interface">Controls and Interface</a></li>
    <li><a href="#cards-rarity-and-tiers">Cards, Rarity and Tiers</a></li>
    <li><a href="#building-a-team">Building a Team</a></li>
    <li><a href="#how-battles-work">How Battles Work</a></li>
    <li><a href="#getting-pokémon">Getting Pokémon</a></li>
    <li><a href="#rates">Rates</a></li>
    <li><a href="#safari">Safari</a></li>
    <li><a href="#farm">Farm</a></li>
    <li><a href="#expedition">Expedition</a></li>
    <li><a href="#lab">Lab</a></li>
    <li><a href="#craft-business">Craft Business</a></li>
    <li><a href="#battle-tower-and-random-battles">Battle Tower and Random Battles</a></li>
    <li><a href="#gym">Gym</a></li>
    <li><a href="#pokécenter-and-police-station">PokéCenter and Police Station</a></li>
    <li><a href="#pokémart">PokéMart</a></li>
    <li><a href="#hub-and-players-house">Hub and Player's House</a></li>
    <li><a href="#pokédex-and-missions">Pokédex and Missions</a></li>
    <li><a href="#saving-and-accounts">Saving and Accounts</a></li>
    <li><a href="#resource-overview">Resource Overview</a></li>
    <li><a href="#tips">Tips</a></li>
  </ol>
</details>

# PokéBro – Player Guide

Welcome to **PokéBro**! This guide explains every system in the game and tells you where to find what.

> **Tip:** Everything is saved in your browser. Use **☰ → Save** to export a backup or create an account for Cloud Save (see [Saving and Accounts](#saving-and-accounts)).

![The Hub (home screen) with the top bar, burger menu and World button](images/overview-hub.webp)

---

## Core Concept

PokéBro is a collection and team-building game. You collect Pokémon as **cards**, build a team of three and send it into automatic battles. Everything around the battles (Safari, Farm, Expedition, Lab, Crafting) feeds your collection and your resources.

The main loop:

1. Collect Pokémon (Safari, Region Summon, Eggs, Fossils, Expeditions …)
2. Build a strong team of **Attacker, Support, Defender**
3. Win battles and raids to earn PD (the in-game currency) and materials
4. Spend resources on crafting, upgrades and new Pokémon

---

## Controls and Interface

| Where | What |
|---|---|
| **Top bar** | Your PD (money). The ⌄ button opens the **Resources** popup (sorted by area, see also [Resource Overview](#resource-overview)). The 🎯 button opens the **Mission overview** (active Lab mission and your favourite Dex mission). |
| **Hub** (home screen) | Your personal display. Decorate it with Pokémon, backgrounds and weather effects. The **World** button opens the town map. |
| **☰ Menu** | Teambuilder, Box, PokéDex, Guide, **Settings**, Save, Reset. Greyed out while a battle or minigame is running. |
| **World map** | Tap a building: Farm, Lab, Battle Tower, Gym, Workshop (Craft Business), PokéMart, PokéCenter, Police Station, Docks (Safari and Region Summon), Player's House. |

![The World map with all buildings](images/world-map.webp)

### Settings (☰ → Settings)
- **Window scale** (70–130 %): scales the whole game window.
- **Popup size** (60–120 %): scales popups independently from the window.
- **Audio**: music and sound controls.

The sliders are saved per device, not in your save file.

### Moving in Safari and Expedition

| Platform | How |
|---|---|
| **Desktop (keyboard)** | WASD or arrow keys |
| **Desktop (mouse)** | Hold the left button on the map and drag slightly in the direction you want to walk |
| **Mobile** | Touch the map and drag slightly in the direction you want to walk. Lift your finger to stop |
| **Interact** | **Space** or tap the speech bubble ("TOUCH" on mobile) over a Pokémon, NPC or door. In an encounter, Space = **Run** |
| **Map zoom** | Tap the 🔍 button, then use the **slider** to zoom freely (from full-map view to 240 %). **Reset** returns to the default zoom. The value is remembered |
| **Info bar** | The **Info** tab on the map opens/closes the info bar (Safari: lure, boost, ambush, items. Expedition: HP, inventory, buffs). It glows when something needs attention (ambush ready, low HP) |

![Safari screen: info bar with lure slot, rarity boost, ambush bar, swarm, map and items buttons](images/safari-ui.webp)

---

## Cards, Rarity and Tiers

Every Pokémon is a card with:

- **Total** (base stat total), **ATK**, **DEF**, **SPE**
- **Bonus values** (+0 to +94 per stat, rolled when you get the card)
- **Three effects**: **A** (Attack), **S** (Support), **D** (Defend)
- A rarity symbol and optional badges: ✨ **Shiny**, **Alpha**, **Mythical**

**Shiny and Alpha Pokémon always have the maximum bonus (+94) in all three stats.** Mythical Pokémon roll their bonus like normal cards.

![Anatomy of a card (name, total, stats, effects, rarity symbol)](images/card-anatomy.webp)

### Rarity (by Total)

| Rarity | Total |
|---|---|
| Common | up to 399 |
| Uncommon | 400–499 |
| Rare | 500–549 |
| Epic | 550+ |
| Legendary | flagged legendary Pokémon |

### Tiers (used for battles)

| Tier | Total |
|---|---|
| 1 – Beginner | 0–299 |
| 2 – Trainer | 300–399 |
| 3 – Challenger | 400–499 |
| 4 – Expert | 500–549 |
| 5 – Champion | 550+ |

Some battle modes require all three of your team members to be in the **same tier**.

### Box tools
In the **Box** you can filter by tier and region, sort (total stats, ATK/DEF/SPE, name, favorites, shinies) and search by Pokémon name or by effect name. Tap a card's picture to open its menu (favorite, place in Hub, release).

- **Favorites** (⭐) are protected from release.
- **Mass Release** removes all non-favorite, non-team Pokémon of one tier for PD.
- Release values: Shiny 5,000 PD, Legendary 1,000, Epic 100, Rare 50, Uncommon 20, Common 10.

---

## Building a Team

Open **☰ → Teambuilder**. You have **6 team slots** (renameable) with three positions each:

| Position | What it does |
|---|---|
| **Attacker** | Its **ATK** is your team's ATK and its **A-effect** (the attack) is used. |
| **Support** | Its **S-effect** is applied once at battle start. |
| **Defender** | Its **DEF** is your team's DEF and its **D-effect** is a passive ability. |

**Team stats**

- **HP** = sum of the Totals of all three Pokémon
- **ATK** = the Attacker's higher attack stat + bonus
- **DEF** = the Defender's higher defense stat + bonus
- **SPE** = sum of the SPE (+ bonus) of all three

The **Box** button in the Teambuilder opens your cards with the same filters as the Box. Tap a card to assign it to a position.

### Mega Stones and Mode Stones (the **+** under each slot)

Stones transform a compatible Pokémon with new stats and a new look. They are crafted in the Lab's Construction Unit (see [Lab](#lab)) and are a one-time purchase each.

| | Mega Stone | Mode Stone |
|---|---|---|
| **Effect** | Mega Evolution of the matching Pokémon | Changes the **form** of certain Pokémon, e.g. Deoxys Attacker Form, Primal Kyogre, Palafin Hero Form … |
| **Limit** | **Only one Mega Stone active per team slot** | **Unlimited** per team slot |
| **Needs** | Mega DNA (raid drop) + Meteorite Shards + Research Data + Nuggets | Meteorite Shards + Research Data + Nuggets |

A stone only works if the Pokémon in that position is the matching one. Tap an occupied stone button to unequip.

### Trainer Cap (the **+ Cap** slot)
A crafted item that boosts team HP/ATK/DEF/SPE by percentages. **One cap applies to all team slots.** Buttons socketed into the equipped cap add perks. See [Craft Business](#craft-business) for everything about caps and buttons.

![Teambuilder with stats bar, stone buttons and cap slot](images/teambuilder.webp)

---

## How Battles Work

Battles run **automatically** and last **up to 30 turns**. If neither team is defeated by then, the enemy counts as the winner.

**Each turn:**

1. The team with the higher **current SPE** acts first.
2. Each team attacks with its Attacker effect.
3. End of turn: healing, poison/burn/sand damage, statuses tick down.

**Damage:** ATK × (move power ÷ 100), then reduced by the target's DEF. The defense reduction is roughly `(DEF ÷ 50 + 10) × 2` percent, **capped at 90%**.

**Other rules**

- **Stat stages** range from **−6 to +6** (ATK, DEF, SPE, ACC, EVA).
- **Critical hits** deal ×1.5 damage. Base crit chance is about 4%. Crit stages (CRT) raise it up to 100%.
- **Statuses** (Poison, Burn, Paralyze, Sleep, Freeze, Confusion, Flinch) last about 2 turns. Only one status at a time.
  - Burn halves ATK, Paralyze halves SPE (and can stop moves), Sleep and Freeze prevent attacking.
- **Weather** (Sun, Rain, Sand, Snow) and **Terrain** (Grassy, Electric, Psychic) are set by effects and change power or heal/damage each turn.
- Hover or tap an effect name to see its description.

### Effects
- **A – Attack effect:** a move with power, accuracy, tags and sometimes a secondary effect (status chance, drain, recoil, multi-hit, always-crit …).
- **S – Support effect:** a one-time boost at battle start (stat changes, weather, terrain, protection, debuffs for the enemy).
- **D – Defend effect:** a passive ability (power boosts for certain move tags, damage reduction, starting weather, survival effects …).

Effects come in five rarities. New cards roll their effects with these chances:

| Common | Uncommon | Rare | Epic | Legendary |
|---|---|---|---|---|
| 40% | 35% | 15% | 7.5% | 2.5% |

Good teams combine effects that work together, for example a weather-setting Support with an Attacker that benefits from that weather.

![A battle in progress: HP bars, weather/status icons, boost bar](images/battle-screen.webp)

---

## Getting Pokémon

| Source | How it works |
|---|---|
| **Region Summon** (Docks → Region tab) | Opens 10 cards at once. Costs **25,000 PD** (50,000 PD with Shiny Charm mode, which also uses 1 Shiny Charm per opening). **Every 10th opening guarantees a shiny.** A region unlocks when you beat its **Elite Four** (Battle Tower guest stage). |
| **Safari** | Catch wild Pokémon in 12 biomes. Includes Alpha, Mythical and Swarm Pokémon. |
| **Eggs** (Farm) | Variation Eggs and Regional Eggs (1,500 PD each at the Farmshop), hatched with steps and berries. |
| **Fossil Unit** (Lab) | Revive fossil Pokémon (Basic: Omanyte, Kabuto, Lileep, Anorith, Cranidos, Shieldon, Tirtouga, Archen, Tyrunt, Amaura. Advanced: their evolutions, Aerodactyl and the fossil hybrids). |
| **Fusion Unit** (Lab) | Fuse two specific Pokémon plus a fusion item and 1,000 Nuggets: Kyurem-White/Black, Calyrex-Ice/Shadow-Rider, Necrozma-Dusk-Mane/Dawn-Wings. The two Pokémon are **permanently consumed**. |
| **Reassembly Unit** (Lab) | Build Zygarde-10, -50 and -Complete from Cells, Cores and Nuggets. |
| **Expedition** | Evolution quests, Ancient PokéBalls, Beast Balls, Time Rift (Paradox) Balls, Legendary Cavern balls, Gholdengo's gift. |
| **Lab Starters** | Free **Alpha** starter teams in three waves (wave 2 needs 50, wave 3 needs 150 Pokédex entries). Wave 3 are exclusive Taiji forms. |
| **Rescue Mission** (Police Station) | Win the end boss for a boosted Alpha Pokémon. |
| **Lure** (Farm) | Costs 1 Charm Stone + 25 of each berry. Gives a Pokémon you do not have yet (see [Farm](#farm)). |
| **Unown Dex** (Expedition) | Collect all 28 Unown symbols for a guaranteed Shiny. |

---

## Rates

All numbers in one place. Rates marked ⚙️ can be improved with **Trainer Button perks** on your equipped cap (see [Craft Business](#craft-business)). Safari perks work as a percentage on top of the base rate (+50% = ×1.5).

### Safari

| Event | Base rate | Notes |
|---|---|---|
| Wild encounter | **15% per step** on walkable tiles | |
| Rarity of an encounter | Common 60.2% · Uncommon 36.5% · Rare 3% · Epic 0.25% · Legendary 0.05% | Rare/Epic/Legendary ⚙️. Changed by the [Rarity Boost](#rarity-boost) |
| Shiny | **1 in 5,120** ⚙️ | Multiplied by the Rarity Boost at a full streak (×3 to ×8) |
| Alpha encounter | **1 in 1,280** ⚙️ (max. gear: about 1 in 512) | |
| Injured Pokémon | 1 in 1,024 | Not affected by gear |
| Mythical Pokémon | **1 in 16,348** per encounter, only in that day's roaming biome | |
| Baby Pokémon | Every 300 steps a 6% check. It vanishes after 50 more steps | |
| Map items | 12% per encounter step that an empty item spot fills. Alpha item spots only fill 25% of the time | |
| Team E.V.I.L Ambush | Ready every 500 Safari steps | |

### Shiny rates by source

| Source | Shiny chance |
|---|---|
| Safari (wild, Alpha) | 1 / 5,120 ⚙️ (×3–×8 at a full Rarity Boost) |
| Region Summon | 1% per card · **15%** with Shiny Charm mode · every 10th opening guaranteed |
| Egg hatching | 1% |
| Fossil Unit (Basic and Advanced) | 1% |
| Reassembly Unit | 3% |
| Fusion Unit | 3% |
| Expedition: Ancient PokéBall | 1% |
| Expedition: Beast Ball, Time Rift Ball, Legendary Cavern balls | 3% |
| Expedition: Evolution Quest reward | 3% |
| Expedition: Gholdengo's gift | 3% |
| Rescue Mission reward | 0.5% |
| Unown Dex redeem | **100% guaranteed** |
| Lure, Lab Starters, Mythical | never shiny |

### Other rates

| Event | Rate |
|---|---|
| Region Summon card rarity | Common 46% · Uncommon 35% · Rare 15% · Epic 3.5% · Legendary 0.5% |
| Egg breaks while hatching | 30% (prevented by the "Eggs can't break" button perk ⚙️) |
| Expedition: random fight | 1.5% per step on normal floor tiles |
| Expedition: Special Enemy | about 33% of random fights (35% of all fights that are not a Legendary Enemy) |
| Expedition: Legendary Enemy | 5% of random fights |
| Expedition: Rare Drop after a win | 0.5% (Decoration or 10,000 PD) |
| Expedition: Portal / Raider in a room | 10% each per room |

---

## Safari

Enter Safari from the **Docks**. Pick one of **12 biomes**: Plains, Forest, Mountains, Cave, Snow, Swamp, Jungle, Desert, Volcanic, Beach, Graveyard, Ocean. The biome buttons on the map show today's events (Swarm, Mythical roamer, active Rarity Boost).

![Safari map with biome buttons and event badges](images/safari-map.webp)

### Walking and encounters
Each step on a walkable tile has a **15% chance** of a wild encounter. Every step (Safari **and** Expedition) also counts toward your [Farm production](#farm).

### Catching

1. An encounter shows the Pokémon and its rarity. A small Dex icon in the header means you already own it.
2. Pick a ball. A ring minigame starts: **tap when the ball is fully inside the green ring.**
3. You have **3 attempts** per encounter. Cancelling a throw (✕) counts as a miss.
4. **Master Ball** is a guaranteed catch (with confirmation).
5. **Run** (or Space) leaves the encounter.

| Ball | Shop price | Speed of the moving ball |
|---|---|---|
| PokéBall | 500 PD | normal |
| Great Ball | 1,500 PD | 28% slower |
| Ultra Ball | 3,000 PD | 50% slower |
| Master Ball | craft only | guaranteed |

Higher rarity means a faster ball (Common is slow, Legendary is very fast), so use Great/Ultra Balls on rare targets.

![The ring minigame: ball inside the green ring](images/safari-catch-minigame.webp)

### Rarity Boost

Catching the same rarity again and again in **one biome** builds a streak. Each catch raises the spawn chance of that rarity in that biome. At the maximum streak you also get a **Shiny multiplier**.

| Rarity | Normal chance | Max chance | Catches to max | Gain per catch | Shiny multiplier at max |
|---|---|---|---|---|---|
| Common | 60.2% | 80% | 100 | +0.20% | ×3 |
| Uncommon | 36.5% | 40% | 60 | +0.06% | ×4 |
| Rare | 3% | 13.7% | 30 | +0.36% | ×5 |
| Epic | 0.25% | 5.7% | 10 | +0.55% | ×6 |
| Legendary | 0.05% | 1.42% | 5 | +0.27% | ×8 |

- The other rarities shrink proportionally to make room.
- Only **one** boost can be active at a time, and it only works in its biome.
- The streak **breaks** if you catch a different rarity, catch a shiny, or let a Pokémon flee. Mythical encounters do not break it. Alpha catches count toward it.
- The active boost is shown in the info bar and on the biome button.

### Special events

| Event | What happens |
|---|---|
| **Swarm** (daily, one biome) | One Pokémon is the Swarm Pokémon (shown on the map). **Any** Pokémon can be a Swarm, even ones that normally do not live in the Safari. It **replaces all spawns of its rarity** in that biome, so every encounter of that rarity is the Swarm Pokémon. |
| **Mythical Roamer** (daily, one biome) | A rare special **Mythical** appears in one biome (marked "?" on the map, species kept secret). Catching it uses the Legendary minigame speed. Mythical cards have a silver frame, random bonus stats and **do not count for the Pokédex**. |
| **Alpha Encounter** | A powerful Pokémon (HP = Total × 10, +94 stats). See below. |
| **Injured Pokémon** | Help it with **1 Full Restore** (craft it at the PokéCenter, see [Potion Craft](#pokécenter-and-police-station)) and receive a **Lucky Egg** (needed for Enhanced crafting). |
| **Baby Pokémon** | A baby sits somewhere on the map. Walk next to it, press Space/tap and **Help** to get a baby resource that you trade to Nurse Joy for TY Tokens (5 each). |
| **Team E.V.I.L Ambush** | See below. |

**Baby Pokémon by biome:** Ocean Azurill · Cave Bonsly · Plains Budew, Toxel · Graveyard Chingling, Mime Jr. · Desert Cleffa · Volcanic Elekid, Riolu · Snow Happiny · Forest Igglybuff, Smoochum · Jungle Magby, Togepi · Beach Mantyke, Munchlax · Swamp Tyrogue, Wynaut · Mountains Pichu.

### Alpha Encounters
You can **Fight**, **Calm** or **Run**.

- **Fight:** a battle against the Alpha (its effects are fixed). **Win** and you get the catch minigame. **Lose** and it flees.
- **Calm:** three steps, each one a chance to win it over:
  1. **Berries**: it wants 50× a specific berry.
  2. **Item**: it wants the Alpha item of this biome.
  3. **Reaction**: choose the right response to its behaviour (e.g. "The Pokémon looks sleepy" → "start to sing").

  For berry and item steps you can **Give** (safe), **Gamble** (any berry ×50 or any Alpha item, 25% success) or **Skip**.
  **2 successes** unlock the catch minigame. 2 failures, or 3 steps without 2 successes, start the fight.
- **Alpha items** are found on the map (Alpha item spots), saved in the **Items** button and **reset daily**.
- A caught Alpha keeps its effects and has **+94 in all stats**.

![An Alpha encounter: choose Fight, Calm or Run](images/safari-alpha-calm.webp)

### Team E.V.I.L Ambush
- The ambush bar in the info card fills with **500 Safari steps** (Expedition steps do not count). When full, press the fight button to start it.
- The enemy team is a random tier (Beginner 35% · Trainer 25% · Challenger 20% · Expert 15% · Champion 5%) with **double HP**.

| Tier | Badges | PD | Balls |
|---|---|---|---|
| 1 | 1 | 500 | 3 PokéBalls |
| 2 | 3 | 1,000 | 5 PokéBalls, 1 Great |
| 3 | 5 | 1,500 | 3 Great |
| 4 | 8 | 2,000 | 5 Great, 1 Ultra |
| 5 | 10 | 2,500 | 3 Ultra |

- **Losing** costs up to 1,000 PD. You can also **Run**.

### Lure slot
Insert berries to limit encounters to Pokémon that match that berry type. **One berry is used per encounter.** You can take the remaining berries back out. Which Pokémon likes which berry is shown on each Pokémon's **Pokédex card** (berry icon next to the location).

### Items on the map
Apricorns, berries, materials, nuggets, iron/tumblestone, chests and Alpha items can be picked up by walking over them. See [Resource Overview](#resource-overview) for which biome gives which material.

---

## Farm

The Farm produces resources **while you walk** in Safari or on Expeditions. Every step counts for all production at once.

![The Farm map with Mine, Fields, Farmhouse, Farmshop, Fishing, Hatching, Lure and Bug Catching](images/farm.webp)

| Building | Purpose |
|---|---|
| **Fields** | Grow Apricorns and Berries |
| **Mine** | Produces Nuggets, Tumblestone and Iron Chunks |
| **Hatching** | Hatch eggs |
| **Farmshop** | Buy eggs and farm Pokémon, sell materials, trade Nuggets for berries |
| **Farmhouse** | Change your farm skin |
| **Fishing** | Daily minigame for PD and Rainbow Scales |
| **Bug Catching** | Memory minigame for PD and Gold Bugs |
| **Lure** | Spend a Charm Stone and berries for a guaranteed new Pokémon |

### Steps and slots

| | Fields | Mine | Hatching |
|---|---|---|---|
| **Steps per item/egg** | 140 → **min. 100** | 140 → **min. 100** | 1,000 → **min. 800** |
| **Slots** | 2 → **max. 10** | 2 → **max. 10** | 2 → **max. 10** |
| **Reduced by** | Meganium | Rhydon | Chansey |
| **Extra slots by** | Venusaur | Excadrill | Magmar |

Each building starts with 2 slots. The step numbers on the left drop with your Farm Pokémon (see below). Each item uses its own step counter, so extra slots multiply your output.

**Storage:** Fields and Mine each hold **999** items. When full, production pauses. Open the building and press **Collect All** (📦).

### Farm Pokémon
Buy them in the Farmshop for **5,000 PD** each, equip them in the matching building and train them.

- **Training:** 500 PD per training for 20 XP. Level 1 needs 20 XP, each level 20 more than the last. **Level 16 is the maximum (136 trainings, 68,000 PD in total).**
- **Boost:** a new boost every 2 levels (level 2, 4 … 16 = 8 boosts).
- **Step reducers:** Meganium / Rhydon −5 steps per boost (−40 total) · Chansey −25 steps per boost (−200 total).
- **Slot givers:** Venusaur / Excadrill / Magmar +1 slot per boost (+8 total).
- Removing Magmar returns eggs from the extra slots to your inventory and **resets their progress**.

### Hatching
- Each egg is tied to a berry type and needs **10 of that berry** to hatch once its steps are done.
- There is a **30% chance the egg breaks** (a button perk can prevent this).
- The result is a Regional or Variation Pokémon with a **1% shiny** chance.

### Fishing
You have **3 attempts per day** (resets at midnight), each attempt is one fishing game with up to **3 casts**.

**How to play**
1. Press **Start**. Pokémon swim across the water from left to right, in three depth lanes.
2. Press **Rod**. A marker starts sliding along the rod bar. Press **Rod** again to stop it. This uses one cast.
3. The bar is split into three zones (**Z1 / Z2 / Z3**, from large to small). The zone where you stop decides the depth you fish in. You get a bite **only if a Pokémon of that depth is inside the CATCH ZONE** in the middle of the screen right now. Time your stop!
4. After a bite you get a 5-second countdown, then a sequence of **5 arrow prompts** (up/down/left/right). Press the right direction before the timer bar runs out each time. Wrong direction or too slow = the Pokémon gets away.

**Rewards**

| Zone | Points per catch | PD per catch | Time per prompt |
|---|---|---|---|
| Z1 (biggest zone) | 5–15 | 250 | 3.0 s |
| Z2 | 15–35 | 500 | 1.8 s |
| Z3 (smallest zone) | 35–75 | 1,000 | 1.2 s |

- You get the **PD for every catch**, even if you do not reach the goal.
- Each game has a **target score of 60–100**. Reach it within your 3 casts to earn **1 Rainbow Scale** (needed for Shiny Charms, or sell for 1,000 PD each).
- Aim for Z3 only when you are confident, a missed prompt costs the cast.

![Fishing minigame: catch zone, rod bar with Z1/Z2/Z3 and arrow buttons](images/fishing-minigame.webp)

### Bug Catching
A memory-style minigame on a 6×6 grid. No daily limit.

**How to play**
- You have **3 hearts**, **15 turns** and a chain counter.
- Each turn you flip **3 tiles**. After the third one the turn is evaluated and costs 1 turn.
- Match tiles that belong to the **same evolution line** (e.g. Caterpie → Metapod → Butterfree). All members of a line must be flipped in the same turn: a 2-stage line scores **2 points**, a 3-stage line **4 points**.
- Matches in consecutive turns build a **chain multiplier** (Chain ×2, ×3 …). A turn without a match resets it.
- Beedrill and Vespiquen are dangerous: flipping one costs **1 heart**. 0 hearts end the game.
- The game also ends when you run out of turns or all lines are solved.

**Special tiles**

| Pokémon | Effect |
|---|---|
| Delibird | +2 turns |
| Murkrow | −2 turns |
| Chansey | Full heal |
| Electrode | Explodes and removes the 8 tiles around it |
| Abra | Reshuffles all remaining tiles |
| Arceus | Reveals the whole board for 4 seconds |
| Mew | Completes a random remaining evolution line for you |

**Rewards (by score)**

| Score | Reward |
|---|---|
| 5–10 | 1,000 PD |
| 11–14 | 2,000 PD |
| 15–19 | 1 Gold Bug |
| 20–24 | 2 Gold Bugs |
| 25–29 | 4 Gold Bugs |
| 30+ | 6 Gold Bugs |

**Gold Bugs can be sold in the Farmshop for 5,000 PD each.** Your best score is saved.

![The Bug Catching grid with hearts, turns and chain counter](images/bug-catching.webp)

### Lure
Costs **1 Charm Stone + 25 each of Sitrus, Rawst, Chesto, Lum and Leppa Berry**.

- You get a Pokémon you **do not own yet** (normal Dex, never shiny).
- **If you already own every Pokémon:** you get a random duplicate, **75% Epic / 25% Legendary**.

### Farmshop
- **Buy:** Variation Egg, Regional Egg (1,500 PD each), Farm Pokémon (5,000 PD each).
- **Sell** (PD per piece): Nuggets 1 · Rainbow Scale 1,000 · **Gold Bug 5,000** · Apricorns 1 · Berries 1 · Tumblestone 1 · Iron Chunks 1.
- **Trade:** Nuggets → Berries (10 Nuggets per berry).

---

## Expedition

Start from the **Lab → Office → Expedition**. You need a full team. An expedition is a run through ancient ruins. **Resources you collect are only safe after a successful exit.**

![The expedition entrance map with Diglett, the hiker/elder and the gate](images/expedition-entrance.webp)

### 1. The Entrance
Three things wait at the entrance map. Talk to them with Space/touch.

| NPC | What it does |
|---|---|
| **Diglett** | Dig minigame (once per expedition, see below) |
| **Hiker or Elder** | One random helper per expedition (60% Hiker puzzle, 40% Elder quiz) |
| **Gate keeper** | A random **trial** you must pass to enter the ruins |

#### Gate trials (one is chosen at random)
**Failing a trial permanently blocks the entrance and ends the expedition.**

| Trial | How it works |
|---|---|
| **Anagram** | A Pokémon name is scrambled. Tap the letters to spell the correct name (≥6 letters), then **Submit**. A wrong answer fails the trial. Closing the window without submitting just restarts the puzzle later. |
| **Flute** | Press **PLAY** and watch which of the 6 flute holes light up (5 notes). Then tap the holes in the **same order**. Any mistake fails the trial. |
| **Regi Puzzle** | Five stones (Regirock, Regice, Registeel, Regieleki, Regidrago) must all be moved to the **center column (column 4)**. Use ◀ ▶ on each row. Careful: moving one stone also moves other stones (hidden links). **Reroll** gives a new layout. This trial cannot be failed. |
| **Guardian Battle** | A battle against a team of **three identical guardians** (randomly Golem, Golurk, Kleavor or Sirfetch'd) with +94 stats and **triple HP**. Win to pass, lose and the entrance closes. |

<table>
<tr><td align="center"><img src="images/expedition-trial-anagram.webp" alt="Anagram trial"><br><sub>Anagram</sub></td><td align="center"><img src="images/expedition-trial-flute.webp" alt="Flute trial"><br><sub>Flute</sub></td></tr>
<tr><td align="center"><img src="images/expedition-trial-regi.webp" alt="Regi Puzzle trial"><br><sub>Regi Puzzle</sub></td><td align="center"><img src="images/expedition-trial-guard.webp" alt="Guardian Battle trial"><br><sub>Guardian Battle</sub></td></tr>
</table>

#### Helpers at the entrance

**Diglett – Dig minigame (once per expedition)**
- A 6×6 dirt field with **7 hidden items**. Tap a spot to dig. You have **3 digs**.
- Hidden items: **Chest**, **Coin (5,000 PD)**, **10 Charm Shards**, **10 Gimmicoins**, **10 Stoneplate Fragments**, **10 Fossils**, **10 Artifacts**.
- A **Chest** always gives PD (500–2500) plus 1 random item (2 / 5 / 10 / 15 of Fossils, Artifacts, Cells, Cores, Gimmicoins, Stoneplate Fragments or Charm Shards) and a 25% chance of a second one.
- You can close the window early and keep what you found.
- **Everything from Diglett is yours immediately, even if you quit later.** (Good for money, see [Tips](#tips).)

**Hiker (Hiker's Nightmare) – Map puzzle**
- A 5×5 map picture is shuffled **and rotated**. Tap one tile, then another to **swap** them, or press **↻ Rotate** to turn the selected tile 90°.
- Solve it so every tile is in place and upright (keyboard: arrows/WASD move, Space selects, R rotates).
- Reward (random): 15 Fossils, 10 Artifacts, 15 Cells, 10 Cores, 10 Gimmicoins, 10 Stoneplate Fragments or 15 Charm Shards.

**Elder – Pokémon Quiz**
- You see a Pokédex description. Pick the correct Pokémon out of **4 names**.
- Correct: a random reward (5 Fossils, 5 Cells, 3 Cores, 5 Charm Shards, 3 Gimmicoins, 3 Stoneplate Fragments or 3 Artifacts). Wrong: nothing.

### 2. The Ruins
After the entrance you enter a chain of connected rooms: start room → rooms and passages with **dead ends** (extra loot) and rare **treasure rooms** → the **final room with the Boss**. Each door leads to a new floor of the chain, so look for the exits on every map.

**Your HP:** you start with **100** (plus Cap perks). HP is lost by:
- Lava and acid tiles: **10 per step** (reducible with button perks).
- Losing a random fight: **−25** (−50 against a Legendary Enemy).
- Losing to a door blocker: −25.

If HP hits 0 the run fails and all unsecured loot is lost. A button perk can revive you once per level with 50 HP.

**Healing:** **Heal Eggs** restore **25 HP**. You get **1–3 Heal Eggs** when you beat the **Egg Trio** (a Special Enemy, see below). Open your inventory (🎒) → **Consumables** and tap the Heal Egg to use it.

![A ruins room with the HP bar, inventory and buff buttons](images/expedition-ruins.webp)

#### Random fights
Walking on normal floor tiles triggers a fight with **1.5% per step** (not in treasure or end rooms). The enemy gets **+20% stats per expedition level above 1**.

**Reward for a normal win** (everything scales with the expedition level, **×level**):
- PD: (100 + Money perks) × level.
- **Evolution Items:** one roll per expedition level, each roll gives a random item out of 41 (stones, apples, scales, cloth …).
- **Gems:** 75% chance, then one roll per level. Each roll gives a random Fire, Water, Grass, Electric, Ice or Rock Gem.
- **Materials:** one roll per level, each a random Safari material (Fur, Wool, Wing, Fang, Horn, Shed Skin, Pincer, Ghost Dust, Scale, Shell, Tusk, Claw, Feather).
- A tiny **0.5% Rare Drop**: a Decoration item or 10,000 PD.

**Losing:** −25 HP.

#### Special and Legendary Enemies
Instead of a normal enemy, a fight can be a:

| Type | Chance | Details |
|---|---|---|
| **Special Enemy** | about 33% of fights (35% of the non-Legendary ones) | One of **7 themed trios** (all +94 stats, equally likely). A "Special Enemy!" intro warns you. Rewards: see the table below. |
| **Legendary Enemy** | 5% of fights | One of **10 legendary trios** (Legendary Birds, Beasts, Creation Trio, Tao Trio, Regi Trio, Aura Trio, Light Trio, Combat Trio, Lake Trio, Weather Trio) with **double HP**. Win: **30,000 PD** (not multiplied by level), **10 Ancient Keys, 10 Teleport Stones, 1 Stoneplate, 1 Charm Stone** and **+50 HP heal**. Lose: **−50 HP**. |

**Special Enemy rewards** (every reward except the Egg Trio's gets **+5 per expedition level above 1**; the Sacred Trio's buff is always just 1):

| Trio | Reward |
|---|---|
| Sacred Trio | One random permanent run buff: +1% ATK, DEF or SPE for you, or −1% ATK, DEF or SPE for enemies (stacks, also carries into raids) |
| Egg Trio | **1–3 Heal Eggs** |
| Fossil Trio | 10 Fossils |
| Zygarde Trio | 10 Zygarde Cells **or** 5 Zygarde Cores |
| Crystal Trio | 10 Charm Shards |
| Coin Trio | 10 Gimmicoin |
| Artifact Trio | 5 Artifacts |

Heal Eggs only come from the Egg Trio, which is 1 in 7 Special Enemies and roughly 5% of all random fights, so use them wisely.

#### Loot, Unown and items
- **Containers** (boxes, vases, barrels) are looted by walking over them. The amount is **equal to your expedition level**. Drop chances: Zygarde Cells, Charm Shards and Fossils 19% each · Stoneplate Fragments and Gimmicoin 15% each · Zygarde Cores and Artifacts 7% each.
- **Unown** symbols (animated letters) are collected by walking over them. There are **28 symbols** (A–Z, ? and !). Collected Unown are **saved immediately, even if the expedition fails.** See [Shiny Unown Redeem](#shiny-unown-redeem).
- **Inventory (🎒):** the *Resources* tab (loot, PD, raid rewards) and the *Consumables* tab (Gems, Evolution Items, Heal Eggs). Only Resources are secured on a successful exit. Consumables and buffs **expire** when the expedition ends.
- **Buffs (✨):** shows your active +% ATK/DEF/SPE and enemy −% debuffs from this run. They carry over into raids.

#### Doors, blockers and Abra
- **Locked door:** needs **1 Ancient Key**.
- **Blocked door:** a sleeping **Snorlax/Slaking** blocks the way. Fight it (HP ×3, +94 stats) to clear the path permanently. Losing costs 25 HP.
- **Teleport Abra:** costs **1 Teleport Stone**. It teleports you **and itself** to the partner spot on that map.
- Ancient Keys and Teleport Stones are crafted at the Workshop.

#### Evolution quests
Some Pokémon ask for a specific **evolution item** (stones, apples, cloth, scales …). Hand it over to receive the evolved Pokémon (3% shiny).

**Where do the items come from?** Evolution Items are **random drops from normal fight wins** (one per win ×level) and rewards from Special Enemies. They only exist in an expedition and are used there.

#### Gholdengo
A Gholdengo trader asks for **100 Gimmicoin** and gives you a gift Pokémon. Gimmicoin comes from loot, special rewards and Raiders.

#### Ancient PokéBalls, Portals and Time Rifts
- **Ancient PokéBalls** lie in the ruins. Open them for an expedition Pokémon.
- **Beast Portal** (10% per room): leads to a dimension with Ultra Beast Balls.
- **Time Rift** (10% per room): leads to a past/future map with Paradox Balls.
- Pokémon from balls are added to your Box **immediately** (they are yours even if the expedition fails). Opening balls is a great reason to start an expedition even with a weak team.

#### Gem puzzle (Legendary Cavern)
An **Ancient Socket** tile is hidden in the ruins. Activating it costs **1 Stoneplate** (craft: 500 Stoneplate Fragments + 150 Artifacts at the Lab). It opens a type-chart puzzle:

1. Eight type slots form a **ring**. Slots 1, 3, 5, 7 are fixed. Slots 2, 4, 6, 8 are empty.
2. The center shows a **target number**.
3. Place a **Gem** in each empty slot (tap the slot, choose a gem). Tap a placed gem to take it back.
4. The ring's score is the sum, going around the circle, of how well each type hits the **next** type (super effective = 2, neutral = 1, not very effective = 0.5). The puzzle is always solvable. When your total equals the target, the cavern opens.

| Attacker → Defender | Fire | Water | Grass | Electric | Ice | Rock |
|---|---|---|---|---|---|---|
| **Fire** | 0.5 | 0.5 | 2 | 1 | 2 | 0.5 |
| **Water** | 2 | 0.5 | 0.5 | 1 | 1 | 2 |
| **Grass** | 0.5 | 2 | 0.5 | 1 | 1 | 2 |
| **Electric** | 1 | 2 | 0.5 | 0.5 | 1 | 1 |
| **Ice** | 0.5 | 0.5 | 2 | 1 | 0.5 | 1 |
| **Rock** | 2 | 1 | 1 | 1 | 2 | 1 |

**Where do Gems come from?** Normal fight wins have a 75% chance to drop Gems (Fire, Water, Grass, Electric, Ice, Rock), and Special Enemies can give them too.

Inside the **Legendary Cavern** lie special balls (Lake, Arceus, Dimension, Lunar, Aura, Regi, Loyal, Treasure …) with legendary Pokémon (3% shiny). Walk to the return tile to go back.

![The Gem puzzle with 8 slots and the target number](images/expedition-gem-puzzle.webp)

#### Team E.V.I.L Raiders
A Raider appears in a room with a 10% chance. Tier 1–5, **your team must match its tier**. Raider teams have +94 stats and ×1.5 HP.

- **Win:** **10,000 PD, 5 Teleport Stones, 5 Ancient Keys** and one random bulk item: 30 Artifacts, 30 Stoneplate Fragments, 30 Cores, 60 Cells, 60 Fossils, 60 Charm Shards or 60 Gimmicoin. Raider rewards are **not** multiplied by level and Raiders do not scale with level.
- **Lose:** ⚠️ you **lose ALL resources** in your Resources tab (loot, PD, raid rewards). Consumables and buffs stay.

### 3. Raid Battle (the Boss)
The final room contains the **Boss**. You can challenge it **once per expedition level**. A raid is a chain of 7 events:

| # | Event |
|---|---|
| 1 | Battle (Champion tier enemy) |
| 2 | **Card:** debuff the boss (−5% ATK, DEF or SPE) |
| 3 | Battle |
| 4 | **Card:** buff your team (+5% ATK, DEF or SPE) |
| 5 | Battle |
| 6 | **Card:** choose an **item** (used during the boss fight from the hotbar) |
| 7 | **Boss battle** |

**Shields:** the boss starts with **3 shields**. **Each battle you win removes one shield.** Every shield left makes the boss's **DEF +15%** during the boss fight, so winning the earlier battles makes the boss much easier.

**Rewards**
- Each won battle: 500 PD + 5 Meteorite Shards.
- Boss defeated: **10,000 PD, 100 Meteorite Shards, 50 Research Data**.
- Boss **not** defeated: rewards by remaining boss HP:

| Boss HP left | PD | Meteorite Shards | Research Data |
|---|---|---|---|
| 75% or more | 1,000 | 5 | 5 |
| 50–75% | 1,500 | 10 | 5 |
| 25–50% | 3,000 | 25 | 15 |
| below 25% | 5,000 | 50 | 25 |

- **Mega DNA** drop (needed for [Mega Stones](#building-a-team)): 50% on a win, 25% if the boss is below 25% HP, 10% if below 50%. It matches the boss.
- Buffs and debuffs you collected earlier in the expedition carry into the raid.
- Raid rewards from an expedition are **secured only after a successful exit**.

![The raid overlay with boss shields, HP bar and progress icons](images/raid-overlay.webp)

![Boss battle against Mega-Zeraora: your team against the boss with shields already removed](images/raid-battle.webp)

### 4. Finishing
Look for the **two exit tiles** in the final room:

| Exit | What it does |
|---|---|
| **Left: End Expedition** | All collected resources are **secured and added** to your inventory. |
| **Right: Continue Deeper** | Next floor, higher level. Enemies are **20% stronger per level**, but drops and PD scale with the level as well. Your loot stays unsecured. |

If you **quit** (✕) or **fail** (HP 0), everything unsecured is **lost**. (Pokémon from balls, Diglett loot, quiz and puzzle rewards and Unown stay.)

### Shiny Unown Redeem
A special NPC on some maps opens the **Shiny Unown Dex**. When all 28 symbols are collected you can redeem them. It costs **1 Stoneplate, 1 Charm Stone, 150 Artifacts and 500 Gimmicoin**, resets the Unown Dex and gives you a **guaranteed Shiny** Pokémon (preferring ones you do not have in the Shiny Dex yet).

---

## Lab

![The Lab office with Missions, Expedition, Starters, Quiz and PokéHex](images/lab.webp)

### Office
- **Missions (Prof. Mint):** choose one of three missions ("obtain X Pokémon", "obtain X Pokémon of a rarity from Expedition / Fossil / Eggs"). Accepting generates three new ones and **resets progress** of the old mission. Only Pokémon obtained **after** accepting count. Each mission rewards a resource and sometimes a bonus. **Completing 5 missions fills the Bonus Gift bar** for a free random reward.
- **Expedition:** see [Expedition](#expedition).
- **Starters:** claim free boosted Alpha starters (wave 2 needs 50, wave 3 needs 150 Pokédex entries).
- **Quiz:** a daily "Who's that Pokémon?" silhouette. **A correct answer gives 5,000 PD, 15 PokéBalls, 10 Great Balls, 5 Ultra Balls, 5 Ancient Keys and 5 Teleport Stones.** One try per day.
- **PokéHex:** a hex-board strategy game against Assistant Plum (see below).

#### PokéHex
A turn-based board game on **19 hexagons**. Both you and Plum own **one stone of each of the 18 types**. A neutral stone starts in the center.

**How to play**
1. Tap an empty hex and choose a stone. You can tap your stone again (or choose another) to take it back **before** pressing **End Turn**.
2. Every second round the **system places a neutral stone** from the leftover types on a random hex.
3. A coin flip decides who starts. The game ends when all 19 hexes are full.

**Scoring:** every stone scores for each **neighboring stone** (yours, Plum's or neutral). It earns the **type effectiveness multiplier** of its own type against the neighbor's type (2 = super effective, 1 = neutral, 0.5 = not very effective, 0 = immune). A floating number shows the points your last stone gained (you / Plum). Higher total wins.

**Reward:** win = **5,000 PD**, lose = **1,000 PD**. No daily limit.

![PokéHex board with placed stones and scores](images/pokehex.webp)

### Research
- **Material Exchange:** sell materials for PD.
- **Construction Unit:** craft items (see below).
- **Fossil Unit:** Basic and Advanced Revive (also ×10).
- **Fusion Unit:** fuse two Pokémon.
- **Reassembly Unit:** Zygarde forms.

| Craft | Cost |
|---|---|
| **Shiny Charm** | 10 Charm Stones, 5 Rainbow Feathers, 5 Rainbow Apricorns, 10 Rainbow Scales |
| **Rein of Unity / DNA-Splicers / N-Solarizer / N-Lunarizer** | each: 200 Artifacts, 500 Charm Shards, 1000 Nuggets |
| **Charm Stone** | 1,000 Charm Shards |
| **Stoneplate** | 500 Stoneplate Fragments, 150 Artifacts |
| **PokéBall** | 1 Red + 1 Brown Apricorn, 1 Iron Chunk, 1 Tumblestone |
| **Great Ball** | 5 Blue + 5 Brown Apricorn, 5 Iron, 5 Tumblestone |
| **Ultra Ball** | 10 Yellow, 10 Black, 10 Brown Apricorn, 10 Iron, 10 Tumblestone |
| **Master Ball** | 5 Rainbow Apricorns, 500 Brown Apricorns, 500 Iron, 500 Tumblestone |
| **Mega Stone** | 2,500 Meteorite Shards, 1,000 Research Data, 2,500 Nuggets + the matching Mega DNA |
| **Mode Stone** | 1,500 Meteorite Shards, 500 Research Data, 1,500 Nuggets |
| **Basic Revive** | 20 Fossils, 1 Artifacts, 20 Nuggets |
| **Advanced Revive** | 50 Fossils, 5 Artifacts, 50 Nuggets |
| **Zygarde-10** | 100 Cells, 25 Cores, 50 Nuggets |
| **Zygarde-50** | 250 Cells, 75 Cores, 250 Nuggets |
| **Zygarde-Complete** | 500 Cells, 150 Cores, 500 Nuggets |

**Fusions**

| Result | Pokémon needed | Item |
|---|---|---|
| Kyurem-White | Kyurem + Reshiram | DNA-Splicers |
| Kyurem-Black | Kyurem + Zekrom | DNA-Splicers |
| Calyrex-Ice-Rider | Calyrex + Glastrier | Rein of Unity |
| Calyrex-Shadow-Rider | Calyrex + Spectrier | Rein of Unity |
| Necrozma-Dusk-Mane | Necrozma + Solgaleo | N-Solarizer |
| Necrozma-Dawn-Wings | Necrozma + Lunala | N-Lunarizer |

Each fusion also costs **1,000 Nuggets**. Favorites and team members cannot be sacrificed.

---

## Craft Business

The **Workshop** has three areas: **Crafting**, **Material Exchange** (sell loot for PD) and **Enhancement**.

![The Workshop with Crafting, Material Exchange and Enhancement](images/craft-business.webp)

### Crafting

**Materials** (cost: 500 PD each)

| Material | Needs |
|---|---|
| Stuff | 5 Fur, 5 Wool |
| Metal | 50 Iron Chunks, 50 Tumblestone, 5 Shell, 5 Pincer |
| Reinforcement | 5 Shell, 5 Scale, 5 Pincer |
| Dye | 5 Ghost Dust, 5 Feather |
| Leather | 5 Shed Skin, 5 Wing |
| Fastener | 5 Horn, 5 Claw, 5 Fang, 5 Tusk, 1 Metal |

**Others** (cost: 100 PD each)

| Item | Needs | Used for |
|---|---|---|
| Badge | 25 Iron Chunks, 3 Fur, 3 Wool | Gym challenges |
| Ancient Key | 25 Iron Chunks, 25 Nuggets, 3 Ghost Dust | Locked doors in Expeditions |
| Teleport Stone | 3 Feather, 3 Wing, 25 Tumblestone | Abra teleports in Expeditions |

### Trainer Caps

A Cap boosts your team's **HP, ATK, DEF and SPE** by percentages. Equip it in the Teambuilder (**+ Cap**). It works for **all team slots**.

**Cap rarity decides stats and button slots**

| Rarity | Stat lines | Each line | Button slots |
|---|---|---|---|
| Common | 1 | +1.0–2.9% | 0 |
| Rare | 2 | +2.0–4.9% | 1 |
| Epic | 3 | +4.0–6.9% | 2 |
| Legendary | 4 | +6.0–9.9% | 3 |

Each stat line is HP, ATK, DEF or SPE (a stat can appear up to 3 times on one cap, the values add up).

### Trainer Buttons

A Button carries **one perk**. Socket buttons into a Cap (Enhancement → Attachment). **Perks only work from buttons socketed in the Cap you currently have equipped.** The perk values of all socketed buttons add up. Higher button rarity means stronger perks and more perk types.

| Perk | Common | Rare | Epic | Legendary |
|---|---|---|---|---|
| Safari: Shiny Rate | +1–5% | +6–10% | +11–25% | +26–50% |
| Safari: Alpha Rate | +1–5% | +6–10% | +11–25% | +26–50% |
| Safari: Rare Encounter Rate | +1–5% | +6–10% | +11–25% | +26–50% |
| Safari: Epic Encounter Rate | +1–5% | +6–10% | +11–25% | +26–50% |
| Safari: Legendary Encounter Rate | +1–5% | +6–10% | +11–25% | +26–50% |
| Expedition: Player HP | +1–5 | +6–10 | +11–15 | +26–50 |
| Expedition: Acid Damage Reduction | – | −1–5 | −6–10 | – |
| Expedition: Lava Damage Reduction | – | −1–5 | −6–10 | – |
| Expedition: Battle Money (PD per win) | – | – | +10–25 | +25–50 |
| Safari: All Obtainables +1 (every item picked up on the Safari map, chests excluded) | – | – | – | +1 (fixed) |
| Expedition: Revive at 50 HP (once per level) | – | – | – | yes |
| Expedition: Water Walk (walk on water tiles) | – | – | – | yes |
| Farm: Eggs Can't Break | – | – | – | yes |

**Normal vs. Enhanced crafting**

| | Normal | Enhanced |
|---|---|---|
| **Common** | 75% | 55% |
| **Rare** | 15% | 25% |
| **Epic** | 8% | 15% |
| **Legendary** | 2% | 5% |
| **Cap cost** | 5,000 PD + 2 each of Stuff, Reinforcement, Dye, Leather, Fastener | 10,000 PD + 5 each of the same + **1 Lucky Eggs** |
| **Button cost** | 5,000 PD + 2 each of Metal, Reinforcement, Dye, Fastener | 10,000 PD + 5 each of the same + **1 Lucky Eggs** |

Lucky Eggs come from helping **Injured Pokémon** in the Safari. Inventory limits: **20 Caps, 60 Buttons.**

### Enhancement

| Tab | What it does |
|---|---|
| **Refinement** | Reroll the stats of a Cap with **TY Vouchers** (100 TY Tokens each in the PokéMart). Choose a mode: **Options** rerolls which stats and their values, **Numbers** only rerolls the values and keeps the stat types. **Basic Reroll (1 Voucher):** the new result replaces the old one immediately. **Advanced Reroll (5 Vouchers):** you see the new result and can choose to **Keep Current** or **Take New Result**. The vouchers are spent either way. |
| **Attachment** | Socket Buttons into a Cap (up to its slot count). Tap a slot to choose a button or to take one out, then press **Update** to save. Buttons in use are locked. |
| **Dismantling** | Break a Cap (needs all buttons removed first) into 1 Stuff, Reinforcement, Dye, Leather and Fastener. A Button gives 1 Metal, Reinforcement, Dye and Fastener. |

![Refinement tab with a Cap, mode buttons and reroll buttons](images/enhancement-refinement.webp)
![Examples of a Legendary Cap and a Legendary Button](images/cap-and-button-cards.webp)

---

## Battle Tower and Random Battles

### Random Battle
Choose a tier. Your team's three Pokémon must match that tier (Champion is always available).

**Daily reward limit:** the **n-th win of the day** pays **n × 100 PD** for the first **10 wins** (100, 200 … 1,000 = 5,500 PD). After 10 rewarded wins you can still fight, but wins give **no rewards** until the next day. After a loss you can **Rematch**.

### Battle Tower
A run through **100 stages**. Your enemy tier rises: stages 1–5 Beginner, 6–10 Trainer, 11–15 Challenger, 16–19 Expert, from stage 21 Champion. From stage 21 enemies get **+1% stats per stage**.

| Stages | PD per win |
|---|---|
| 1–5 | 50 |
| 6–10 | 100 |
| 11–15 | 150 |
| 16–19 | 200 |
| 21–99 (not guest) | 250 |

**Guest stages (20, 40, 60, 80, 100)**
- You face an **Elite Four of a random region**: 5 trainers in a row, all must be beaten.
- Clearing a guest stage gives **5,000 PD**. The **first time** per region it also **unlocks Region Summon** for that region.
- **Battle items cannot be used** in guest stages.
- Losing in a guest stage ends the run.

**Cards between stages**
- **Stat cards** (after stages 5, 15, 25 … 95): choose +5% ATK, DEF or SPE for the rest of the run.
- **Item cards** (after stages 10, 20, 30 … 90): choose 1 of 3 items. Items go into a hotbar (max. 9). Click an item during a normal fight to activate it **next turn**. One item per fight, the item is used up.

**Losing ends the run.** PD you already earned is kept. Your highscore and total wins are shown on the Tower screen.

![The Battle Tower screen with highscore and the item hotbar in a fight](images/battle-tower.webp)

---

## Gym

Located on the World map. It is abandoned at first. **Take it over for 100,000 PD.**

![Gym battle area with 9 slots, challenger and wave info](images/gym-battle-area.webp)

### Trainers
- **Recruitment:** buy trainers. Rarity decides cost and starting **Power**.

| Rarity | Base chance | Cost | Power |
|---|---|---|---|
| Rookie | 40% | 100 PD | 1–9 |
| Trainer | 30% | 500 PD | 10–19 |
| Ace | 15% | 1,500 PD | 20–29 |
| Expert | 10% | 3,000 PD | 30–39 |
| Master | 5% | 5,000 PD | 40–50 |

  Chances improve with Prestige. The pool (5 trainers) can be rerolled: the first reroll each day is free, then 250, 500, 1,000 … PD.
- **Roster:** train trainers with PD to raise their Power (cost 50 + 25 per level). Each trainer has a **Potential** (A–E) that limits how far you can train: **A 40–50, B 30–39, C 20–29, D 10–19, E 1–9**. 10% of trainers have a **perk**. The roster size grows with Prestige.
- **Battle Area:** assign trainers to up to 8 slots plus the **Gym Leader** slot (slot 9, doubles that trainer's Power).

### How the challenge works (types and damage)
1. Each trainer has a **type** (shown on its card and slot).
2. A challenge starts with **waves**. Each wave a **challenger with a random type** and a pool of HP walks through your slots **from slot 1 to slot 9**.
3. At every slot the trainer deals **damage = Power × type multiplier**, using the normal type chart: **2× if the trainer's type is super effective** against the challenger's type, **1×** neutral, **0.5×** not very effective, **0×** if immune.
4. If the challenger's HP reaches 0 the wave is cleared. If it walks past slot 9 the run ends.
5. So a mixed roster covers more challengers, but strong trainers in the early slots stop most waves early.

| Wave | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|
| Challenger HP | 50 | 100 | 200 | 400 | 600 | 800 | 1,000 | 1,400 | 1,800 | 2,200 |
| PD | 100 | 200 | 300 | 500 | 700 | 900 | 1,200 | 1,600 | 2,000 | 2,500 |
| Prestige EXP | 20 | 30 | 40 | 50 | 70 | 90 | 115 | 145 | 180 | 225 |

You start with **3 waves**. Prestige adds more waves (up to 10).

### Perks
Perks only work in **slots 2, 5 and 8** (or slot 9 for Leader perks).

| Perk | Effect |
|---|---|
| Power boost (adjacent / right / left) | Raises the Power of neighbor trainers |
| Typed power boost | Raises the Power of neighbors of a specific type |
| Change neighbor type | Changes the typing of neighbor trainers (e.g. to hit the challenger better) |
| **Leader:** change challenger type | Sets the challenger's type for every wave |
| **Leader:** money boost | +PD per wave |
| **Leader:** team power up (all / typed) | Raises Power of all or all-of-one-type trainers |

### Challenge rules
- A challenge costs **1 Badge** (craft in the Workshop).
- **Daily attempts:** 1, +1 at Prestige 10 and +1 at Prestige 20.
- PD and Prestige EXP from the waves you cleared are paid even if you lose.

### Prestige
**You get Prestige EXP only by clearing waves** (see the table above, a full 10-wave clear gives 965 EXP). Reaching 18,415 EXP in total gets you to the maximum, Prestige 25.

| Prestige | Reward |
|---|---|
| 1, 4 | +1 roster slot |
| 2, 7, 12, 16, 21 | +1 trainer slot (3 → 8) |
| 3, 8 | +1 wave |
| 5, 10, 15, 20, 25 | Better recruitment rates |
| 6, 11, 14, 19, 24 | Bonus PD per wave (+100, +100, +200, +200, +300) |
| 9, 13 | +2 roster slots |
| 10, 20 | +1 daily attempt |
| 17 | +2 waves |
| 18 | +4 roster slots |
| 22 | +3 waves |
| 23 | +5 roster slots |

---

## PokéCenter and Police Station

### PokéCenter
- **Potion Craft:** 20 Fresh Water + 10 King's Leaf = 1 **Full Restore**. Full Restore is **required to help an Injured Pokémon** in the Safari (which gives a Lucky Egg).
- **Baby Rescue:** hand over baby Pokémon from Safari to Nurse Joy for **5 TY Tokens** each.

### Police Station
**Rescue Mission** (once per day, even if you fail)

A side-scrolling run with Magikarp. Today's tier is shown on the button and your team must match it.

- **Controls:** **Jump** (from the ground) and **Extra Jump** (costs 1 of your **5 Action Points**, works in mid-air). Press **Start** to begin.
- You run **5 loops** and then reach the end boss. You have **3 lives**.
- **Collect** items floating at three heights (ground, jump height, extra-jump height). They are added immediately.
- **Small obstacles** (small rock, small stump) can be cleared with a **normal jump**.
- These need an **Extra Jump**: **big stone, big tree stump, Pikachu, Emolga** and the **big grass patch**.
- Hitting an obstacle costs a life. **Grass patches** start a battle instead (win: +100 PD. Lose: −1 life).
- The end boss is a battle. **Win** for a boosted **Alpha Pokémon** (0.5% shiny).

![The Rescue Mission with Magikarp, obstacles and HP/AP display](images/rescue-mission.webp)

**Bounty:** exchange Team E.V.I.L Badges for **TY Tokens (1:1)** or for **100 PD each**.

---

## PokéMart

- **PokéBalls:** PokéBall 500 PD, Great Ball 1,500 PD, Ultra Ball 3,000 PD.
- **TY Voucher:** 100 TY Tokens each (used for Cap rerolls).
- **Cosmetic:** Hub backgrounds and Farm skins (50,000 PD), Player's House rooms (25,000 PD).
- **Gift Code:** redeem codes for PD and Shiny Charms. You must be **logged in**, and each code works once.

---

## Hub and Player's House

**Hub**
- Change your **background** and add **weather effects** (snow, rain, sunlight, fog, storm, blizzard, sandstorm and more).
- Place Pokémon from your Box (via the card menu in the Box). Drag them around, then tap to **lock**, **flip**, **scale** (scroll wheel or two-finger pinch) or change the **layer**.
- Save up to **6 hub layouts** with the save button and load them again.

**Player's House**
- Switch **Daylight / Moonlight** lighting, change the **room** and choose your **character** (male/female, also used in Safari and Expedition).
- **Decorate** with furniture from Expedition rare drops and Dex missions.

---

## Pokédex and Missions

The **PokéDex** tracks Normal and Shiny entries per region. Each card shows where a Pokémon can be found and, for Safari Pokémon, **which berry lure it likes**. The search bar finds Pokémon across all regions.

**Dex Missions** (Dex → Missions tab) reward you for owning groups of Pokémon: PD, balls, Shiny Charms, Hub backgrounds and house decorations. Tap the ★ on a mission to **track** it in the mission overview (🎯 in the top bar).

**Lab Missions** (Lab → Missions) give resources for obtaining specific Pokémon (see [Lab](#lab)).

---

## Saving and Accounts

Open **☰ → Save**:

- **Save:** saves in this browser. The game also saves automatically.
- **Export / Import:** download or load a backup file. **Do this regularly.**
- **Account and Cloud Save:** create an account with e-mail and password, then use **Cloud Save** and **Cloud Load** to move progress between devices.
- **Reset:** deletes everything. This cannot be undone.

If the game cannot load your save, it pauses saving so your old data is not overwritten. Reload the page or restore a backup.

---

## Resource Overview

Quick lookup: where do I get it and what is it for?

### General

| Resource | Where to get it | Used for |
|---|---|---|
| **PD** | Battles, minigames, selling, raids, missions | Everything |
| **PokéBall / Great / Ultra Ball** | PokéMart, Construction Unit, Quiz, Ambush, Safari chests, Rescue Mission, Dex missions | Catching in the Safari |
| **Master Ball** | Construction Unit, Dex missions, Bonus Gift | Guaranteed catch |
| **Rainbow Apricorn** | Rare Safari item, Lab Bonus Gift, Rescue Mission | Shiny Charm, Master Ball (sells for 1,000 PD) |
| **Rainbow Feather** | Rare Safari item, Lab Bonus Gift, Rescue Mission | Shiny Charm (sells for 1,000 PD) |
| **TY Token** | Baby Rescue, Bounty | TY Vouchers |
| **TY Voucher** | PokéMart (100 TY Tokens) | Cap rerolls |
| **Lucky Egg** | Injured Pokémon (Safari), Rescue Mission | Enhanced crafting (sells for 1,000 PD) |
| **Shiny Charm** | Construction Unit, Gift Codes, Dex missions | Shiny Summon mode |

### Farm

| Resource | Where to get it | Used for |
|---|---|---|
| **Nuggets** | Mine, Safari, Rescue Mission | Fusion, Reassembly, Stones, Revives, trading for berries |
| **Rainbow Scale** | Fishing (reach target score) | Shiny Charm (sells for 1,000 PD) |
| **Gold Bug** | Bug Catching | Sells for 5,000 PD |
| **Apricorns** (Brown, Yellow, Black, Red, Blue) | Fields, Safari | PokéBall crafting, Master Ball |
| **Berries** (Lum, Chesto, Leppa, Sitrus, Rawst) | Fields, Safari, Nugget trade | Egg hatching, Safari Lure, Farm Lure, Alpha calming |
| **Tumblestone, Iron Chunks** | Mine, Safari | Balls, Metal, Badges, Keys |
| **Variation / Regional Egg** | Farmshop (1,500 PD), Bonus Gift, Rescue Mission | Hatching |

### Expedition and Raids

| Resource | Where to get it | Used for |
|---|---|---|
| **Charm Shard** | Loot, Dig, quizzes, puzzles, Rescue Mission, Raiders | Charm Stone, fusion items |
| **Charm Stone** | Legendary Enemy, Construction Unit (1,000 Charm Shards) | Shiny Charm, Lure |
| **Fossils** | Loot, Dig, quizzes, puzzles, Raiders | Fossil Unit |
| **Artifacts** | Loot, Dig, quizzes, puzzles, Raiders | Fusion items, Stoneplate |
| **Zygarde Cells / Cores** | Loot, quizzes, puzzles, Raiders | Reassembly Unit |
| **Stoneplate Fragment** | Loot, Dig, quizzes, puzzles, Raiders | Stoneplate (500) |
| **Stoneplate** | Construction Unit, Legendary Enemy (Expedition) | Opens the Ancient Socket |
| **Gimmicoin** | Loot, Dig, quizzes, puzzles, Raiders | Gholdengo, Unown redeem |
| **Teleport Stone** | Workshop, Quiz, Raiders, Legendary Enemy | Abra teleports |
| **Ancient Key** | Workshop, Quiz, Raiders, Legendary Enemy | Locked doors |
| **Meteorite Shards** | Raid battles | Mega/Mode Stones |
| **Research Data** | Raid battles | Mega/Mode Stones |
| **Mega DNA** | Raid boss drop | Matching Mega Stone |
| **Evolution Items, Gems** | Expedition fights (not kept after the run) | Evolution quests, Gem puzzle |
| **Heal Egg** | Expedition: Egg Trio (Special Enemy) | Heals 25 HP (not kept after the run) |

### Craft Business and Safari materials

| Resource | Where to get it | Used for |
|---|---|---|
| **Badge** | Workshop | Gym challenges |
| **Stuff, Metal, Reinforcement, Dye, Leather, Fastener** | Workshop (crafted from the raw materials below) | Caps and Buttons |
| **Fresh Water** | Safari: Beach, Ocean | Full Restore |
| **King's Leaf** | Safari: Jungle, Forest, Plains, Swamp, Mountains, Graveyard, Cave | Full Restore |
| **Team E.V.I.L Badge** | Safari Ambush | Bounty (TY Token or PD) |
| **Baby Pokémon** | Safari | Baby Rescue (TY Token) |

**Safari raw materials by biome** (sell for 10 PD each, or craft)

| Material | Biomes |
|---|---|
| Claw | all except Ocean |
| Fang | all biomes |
| Feather | Ocean, Beach, Snow, Jungle, Forest, Plains, Swamp, Mountains, Volcanic, Desert |
| Fur | Snow, Jungle, Forest, Plains, Mountains, Graveyard, Volcanic, Desert, Cave, Beach |
| Ghost Dust | Graveyard |
| Horn | Snow, Jungle, Forest, Plains, Mountains, Graveyard, Volcanic, Cave |
| Pincer | Beach, Ocean, Cave |
| Scale | Desert, Plains, Forest, Cave, Ocean, Beach |
| Shed Skin | Desert, Jungle, Plains, Forest, Cave, Mountains, Swamp, Beach, Ocean |
| Shell | Beach, Ocean, Cave, Volcanic, Swamp |
| Tusk | Snow, Desert, Mountains, Cave |
| Wing | Swamp, Plains, Forest, Graveyard, Cave, Jungle |
| Wool | Plains, Forest, Snow, Mountains |

Which item types appear depends on each biome map's layout.

---

## Tips

### Beginner tips

1. **Claim your Welcome Gift** the first time you open the World map (PD and balls).
2. **Lab → Starters:** pick up your free Alpha starters and build your first team in the Teambuilder.
3. **Farm:** buy the **Farm Pokémon for the Mine and the Fields**, train them a bit and put in the resources you need for **PokéBall crafting** (Apricorns, Iron, Tumblestone).
4. **Safari:** catch Pokémon on purpose to build your first solid team. Look for **Uncommons with high ATK** (e.g. Barraskewda, Sharpedo, Darmanitan, Absol, Golem, Bisharp).
5. Only try the **Team E.V.I.L Ambush** with a solid team and invest the **PD winnings straight into Farm Pokémon**.
6. **Walk in Safari** while your Farm works for you. Fill your Fields and Mine slots first.
7. Do your **dailies:** Lab Quiz, Rescue Mission, 10 Random Battle wins, Fishing (3 tries), Gym challenge (when unlocked), check Swarm and Mythical.
8. **Expedition:** open the Ancient PokéBalls even if your team is not strong enough to finish the expedition. Those Pokémon stay with you even if the run fails.
9. Match the **tier** of your three Pokémon to unlock more battle modes.
10. Keep **favorites** (⭐) on cards you want to protect from release, and **export your save** now and then.

### Money making tips

- **Diglett minigame:** start an expedition, let Diglett dig at the entrance (rewards are paid immediately), then quit and repeat.
- **Bug Catching:** unlimited plays, and every Gold Bug sells for **5,000 PD**.
- **Team E.V.I.L Ambush** every 500 Safari steps (and badges sell for 100 PD each at the Bounty).
- **Expedition:** raid battles and **Team E.V.I.L Raiders** (10,000 PD each) are the biggest payouts. Remember to exit successfully.

---

Have fun, Trainer!
