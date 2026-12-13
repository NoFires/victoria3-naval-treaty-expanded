[English](README.md) | [简体中文](README_CN.md)

# Naval Treaty Expanded `[Early Demo v0.2.9]`

[![Steam Workshop](https://img.shields.io/badge/Steam%20Workshop-3838936983-1b2838?logo=steam)](https://steamcommunity.com/sharedfiles/filedetails/?id=3838936983)
[![Victoria 3](https://img.shields.io/badge/Victoria%203-1.15.*-blue)](https://store.steampowered.com/app/529340)
[![Multiplayer](https://img.shields.io/badge/Multiplayer-Synchronized-brightgreen)](#version-info)

> **⚠️ Early Demo Notice (`v0.2.9`):** Currently in early playable demo stage. Real ship tonnage, the International Naval Conference Hall, treaty sanctions, and war-enforceable bilateral disarmament are implemented while balance continues to be tuned. Feedback and bug reports are welcome.

**Naval Treaty Expanded** is a naval arms limitation and maritime diplomacy mod for **Victoria 3 (`1.15.*`)**. Inspired by the Washington and London Naval Treaties, it adds real ship tonnage tracking, multilateral naval treaties with enforceable sanctions, and coercive bilateral disarmament.

**Load Order:** Recommended after framework mods (such as Community Mod Framework) and before total conversions. Compatible with **[Iron & Steam: Naval Overhaul](https://steamcommunity.com/sharedfiles/filedetails/?id=3726415174)** and **[Mare Nostrum: Maritime Sovereignty](https://steamcommunity.com/sharedfiles/filedetails/?id=3854945281)** in any load order.

---

## Open Source & Feedback

- **GitHub Repository**: <https://github.com/NoFires/victoria3-naval-treaty-expanded>
- Issues, balance feedback, and Pull Requests are welcome.

---

## Compatibility

- Uses `INJECT:` and isolated namespaces (`nte_*` / `gnl_*`), appending only a small displacement block to `gui/custom_tooltip.gui` without modifying vanilla ship types or the Ship Designer UI.
- Adds standalone treaty articles, journals, alerts, and bilingual localization; compatible with most economy, politics, and UI mods.
- No hard dependencies on **[Iron & Steam: Naval Overhaul](https://steamcommunity.com/sharedfiles/filedetails/?id=3726415174)** or **[Mare Nostrum: Maritime Sovereignty](https://steamcommunity.com/sharedfiles/filedetails/?id=3854945281)**; cross-mod interactions activate automatically when loaded together.

---

## Current Features (`v0.2.9`)

### Real Tonnage, Qualitative Limits & Fleet Roster
- Near treaty limits, navies favor escorts and curb peacetime expansion; over-limit or sanctioned AI powers halt new treaty-counted hulls and gradually scrap obsolete excess warships while at peace (sparing exempt escorts, transports, and flagships). Recommissioning checks both bilateral and multilateral limits.
- Calculates treaty tonnage from hull class, `HP`, armor belt, and armament/yard build cost, alongside main-gun caliber limits.
- Capital ships and cruisers count toward quotas; destroyers, torpedo boats, submarines, supply ships, and troopships are exempt.
- Hovering ships, templates, ledger rows, or signatory seats shows a live single-ship displacement card and a grouped fleet roster with quota progress bars.
- Navy law bonuses: **`Jeune École`** applies a `0.72x` tonnage discount to compliant cruisers, and **`Diplomatic Navy`** adds `+15%` council voting weight.

### Multilateral Naval Conferences & Dynamic Treaties
- After unlocking `Ironclad`, coastal Great and Major Powers (`>= 10` ships, `>= 20` tonnage) can call a naval conference across a linked 4-entry journal (**Overview**, **Treaty Council**, **Fleet Compliance**, **Naval Diplomacy**).
- Delegates vote live inside the pinned **International Naval Conference Hall**: elect a Chair by effective tonnage, choose a signing venue (London, The Hague, Geneva, or major ports), fast-track standard formulas (unipolar, two-power, tripartite) or negotiate yardsticks and seat ratios clause by clause; the Council automatically reconvenes to recalibrate caps whenever signatories join or withdraw.
- Settled by a single Chair country for MP sync; wartime signatories are exempt from breach escalation with a 6-month postwar grace period, and upholding the accord for 15 years reaches a peaceful conclusion.

### Treaty Sanctions, Embargoes & Diplomacy
- **Revisions & Sanctions**: Propose `-15%` to `+15%` cap revisions, or open a violator's Diplomacy panel (**Move for Naval Treaty Sanctions**, aided by top-bar alerts and roster tags). A **60%+** majority (or direct action in 2-power treaties) strips the Chair, adds `+10` Infamy, cuts caps `-25%`, imposes **formal trade embargoes** from backing powers, penalizes credit/shipyards/fleet supply, and unlocks **zero-infamy Punitive Naval Enforcement** plays (AI weighs fleet strength and threat before acting).
- **Lifting Isolation**: Isolated states that stay below their punished cap for 12 months can submit to lift isolation and trade embargoes early.
- **Escalator Clause, Naval Holidays, Mothballing & Falsification**: Invoke the `+20%` Escalator Clause if a non-signatory GP exceeds `85%` of Seat 1 (`5.0`) or `100%` of Seat 2 (`3.0`); call a 3-year Naval Holiday, mothball peacetime reserves (`-18%` tonnage, `-20%` upkeep), scrap old battleships, sign the London Submarine Protocol, or hide `12%` tonnage via Falsification (risking sanctions if exposed).

### Bilateral Naval Limitation Treaty (War-Enforceable)
- Includes dedicated Enforcer and Restricted-party journals: defaults to a **`60%`** cap, with post-signing **`30% / 50% / 60% / 75%`** tiers.
- Enforceable via **Diplomatic Play Wargoal**; auto-ends if enforcer and target go to war and pauses breach escalation during third-party wars.
- Enforcers receive breach alerts, **Deliver Breach Ultimatum**, and 0-infamy punitive enforcement; restricted states can mothball reserves, falsify displacement, or petition for cap relief.

### Mod Synergy
- **With [Iron & Steam: Naval Overhaul](https://steamcommunity.com/sharedfiles/filedetails/?id=3726415174)**: Displacement scales with hull `HP`, armor, and armament cost, making 10-slot refits a tradeoff between ship quality and fleet tonnage while treaty-exempt destroyers and submarines remain effective asymmetric counters.
- **With [Mare Nostrum: Maritime Sovereignty](https://steamcommunity.com/sharedfiles/filedetails/?id=3854945281)**: Sea powers gain extra conference voting weight, Naval Holidays double new-claim infamy, Council Isolation Sanctions reduce naval projection and Admiralty Capacity, and custom Admiralty medallions appear on the main menu.

---

## Version Info

- **Current Version**: `v0.2.9` (Early Demo)
- **Supported Languages**: English, 简体中文
- **Multiplayer**: Synchronized
- **Game Version**: Victoria 3 **`1.15.*`** (updated for `1.15.3`)
- **Steam Workshop**: <https://steamcommunity.com/sharedfiles/filedetails/?id=3838936983>
- **GitHub Repository**: <https://github.com/NoFires/victoria3-naval-treaty-expanded>
