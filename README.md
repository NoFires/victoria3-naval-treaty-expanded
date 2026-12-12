[English](README.md) | [简体中文](README_CN.md)

# Naval Treaty Expanded `[v0.2.5 Demo]`

[![Steam Workshop](https://img.shields.io/badge/Steam%20Workshop-3838936983-1b2838?logo=steam)](https://steamcommunity.com/sharedfiles/filedetails/?id=3838936983)
[![Victoria 3](https://img.shields.io/badge/Victoria%203-1.15.*-blue)](https://store.steampowered.com/app/529340)
[![Multiplayer](https://img.shields.io/badge/Multiplayer-Synchronized-brightgreen)](#version-info--source)

> **Early Demo (`v0.2.5`):** Active playable demo. Real ship displacement, the live International Naval Conference Hall, map-level sanctions with real trade embargoes, war-enforceable bilateral disarmament, bespoke Victorian artwork, and 3-mod synergy are live and verified. Bug reports, balance feedback, and PRs are always welcome!

Once ironclads and dreadnoughts arrive, naval arms races in Victoria 3 tend to spiral out of control with no real diplomatic way to cap rival fleets. **Naval Treaty Expanded** brings Washington- and London-style naval limitation to the game: measure fleets by real ship tonnage instead of flat ship counts, bring great powers to the conference table, punish cheaters with collective trade embargoes and 0-infamy enforcement wars, or force bilateral disarmament after a victory.

---

## What It Adds

### 1. Real Ship Tonnage & Qualitative Limits
- Calculates every ship's treaty tonnage from hull class, `HP`, armor belt, and armament/yard build cost, paired with main-gun caliber limits.
- Capital ships and cruisers count toward quotas; destroyers, torpedo boats, submarines, supply ships, and troopships are exempt.
- Hover any ship, template, ledger row, or signatory rank to inspect a live single-ship displacement card and a grouped fleet roster with quota progress bars.
- Navy laws shape treaty politics: **`Jeune École`** gives compliant cruisers a `0.72x` tonnage discount, while **`Diplomatic Navy`** adds `+15%` council voting weight.

### 2. Multi-Round Naval Conferences & Dynamic Treaties
- After unlocking `Ironclad`, coastal Great and Major Powers (`>= 10` ships and `>= 20` tonnage) can summon a naval conference across a linked 4-entry journal (**Overview**, **Treaty Council**, **Fleet Compliance**, **Naval Diplomacy**).
- Delegates meet inside the pinned **International Naval Conference Hall** to cast live votes, elect a Chair by effective tonnage, pick a historical signing venue (London, The Hague, Geneva, or major ports), and either fast-track standard formulas (unipolar, two-power, tripartite) or bargain tonnage yardsticks and seat ratios clause by clause. If the leading signatory walks out, an emergency crisis council convenes.
- Wartime signatories are exempt from breach escalation with a 6-month postwar grace period, and upholding the accord for 15 years reaches a peaceful conclusion.

### 3. Sanctions With Real Teeth & Treaty Maneuvers
- **Map-Level Sanctions & Real Embargoes:** Propose `-15%` to `+15%` cap revisions, or right-click any violating signatory on the map (**Diplomacy -> Move for Naval Treaty Sanctions**, backed by top-bar alerts and red `[Over-Limit]/[Breach]/[Isolated]` roster badges). A **60%+** majority (or direct action in 2-power treaties) strips the Chair, adds `+10` Infamy, cuts caps `-25%`, triggers **real Victoria 3 trade embargoes** from backing powers, hits credit/shipyards/fleet supply, and unlocks **0-Infamy Punitive Naval Enforcement** plays.
- **Compliance Way Out:** Isolated powers that disarm below their punished cap and stay compliant for 12 months can formally submit to lift isolation and embargoes early.
- **Escalator Clause, Naval Holidays, Mothballing & Cheating:** Trigger the `+20%` Escalator Clause if a non-signatory GP builds past limits; call a 3-year Naval Holiday, mothball peacetime reserves (`-18%` tonnage, `-20%` upkeep), scrap old battleships, sign the London Submarine Protocol, or secretly hide `12%` of your tonnage via Falsification (risking sanctions if exposed).

### 4. Bilateral Naval Limitation Treaty (War-Enforceable)
- Gives enforcers and restricted states dedicated journals: defaults to a **`60%`** cap, with post-signing **`30% / 50% / 60% / 75%`** tiers.
- Enforceable as a **Diplomatic Play Wargoal**; auto-ends if enforcer and target go to war and pauses breach escalation during third-party wars.
- Enforcers get breach alerts, **Deliver Breach Ultimatum**, and 0-infamy punitive enforcement; restricted states can mothball reserves, falsify displacement, or petition for cap relief.

---

## Companion Mod Synergy

Works completely standalone, and automatically integrates with our other two naval mods in any load order:

- **With [Iron & Steam: Naval Overhaul](https://steamcommunity.com/sharedfiles/filedetails/?id=3726415174):** Real displacement makes 10-slot refits a genuine **ship quality vs. fleet tonnage** tradeoff, while treaty-exempt destroyers and submarines shine as asymmetric counters.
- **With [Mare Nostrum: Maritime Sovereignty](https://steamcommunity.com/sharedfiles/filedetails/?id=3854945281):** Sea powers bring extra voting clout to the conference table, Naval Holidays deter reckless high-seas claims, Council Isolation Sanctions hit pariahs' sea sovereignty and dues hard, and custom Admiralty medallions light up on the main menu.

---

## Compatibility & Load Order

- Load after framework mods (such as Community Mod Framework) and before total conversions; compatible with **[Iron & Steam: Naval Overhaul](https://steamcommunity.com/sharedfiles/filedetails/?id=3726415174)** and **[Mare Nostrum: Maritime Sovereignty](https://steamcommunity.com/sharedfiles/filedetails/?id=3854945281)** in any order.
- Does not modify vanilla ship types or the Ship Designer UI (only appends a displacement breakdown to ship tooltips), so it works smoothly with most economy, politics, and UI mods.

---

## Version Info & Source

- **Version:** `v0.2.5` for Victoria 3 **`1.15.*`** (tested on `1.15.3`)
- **Languages & MP:** Full English & Simplified Chinese localization, multiplayer synchronized
- **Steam Workshop:** <https://steamcommunity.com/sharedfiles/filedetails/?id=3838936983>
- **GitHub:** <https://github.com/NoFires/victoria3-naval-treaty-expanded> (issues, balance feedback, and PRs welcome)
