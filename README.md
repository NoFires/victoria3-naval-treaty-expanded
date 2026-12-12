[English](README.md) | [简体中文](README_CN.md)

# Naval Treaty Expanded `[Early Demo v0.2.5]`

[![Steam Workshop](https://img.shields.io/badge/Steam%20Workshop-3838936983-1b2838?logo=steam)](https://steamcommunity.com/sharedfiles/filedetails/?id=3838936983)
[![Victoria 3](https://img.shields.io/badge/Victoria%203-1.15.*-blue)](https://store.steampowered.com/app/529340)
[![Multiplayer](https://img.shields.io/badge/Multiplayer-Synchronized-brightgreen)](#version-info)

> **⚠️ Early Demo (`v0.2.5`):** Active playable demo. Real tonnage, live International Naval Conference Hall, map-level treaty sanctions with real embargoes & 0-infamy punitive plays, war-enforceable bilateral disarmament, 100% bespoke Victorian art, and 3-mod soft synergy are live. Feedback and PRs welcome!

**Naval Treaty Expanded** adds Washington/London-style naval arms limitation and maritime diplomacy for **Victoria 3 (`1.15.*`)**, with a real tonnage engine, locked-tier multilateral treaties with real sanctions, and coercive bilateral disarmament.

**Load Order:** After framework mods (e.g. Community Mod Framework) and before total conversions. Compatible with **[Iron & Steam: Naval Overhaul](https://steamcommunity.com/sharedfiles/filedetails/?id=3726415174)** and **[Mare Nostrum: Maritime Sovereignty](https://steamcommunity.com/sharedfiles/filedetails/?id=3854945281)** in any order.

---

## Open-Source Collaboration

Open source on GitHub—contributions on balance, 1836–1936 observer runs, UI/events, localization, and compatibility patches are welcome:

- **GitHub**: <https://github.com/NoFires/victoria3-naval-treaty-expanded>

---

## Compatibility

Uses `INJECT:`, isolated namespaces (`nte_*` / `gnl_*`), and a 6-line `gui/custom_tooltip.gui` injection for displacement cards—never touching vanilla ship types or the Ship Designer UI.

- **[Iron & Steam: Naval Overhaul](https://steamcommunity.com/sharedfiles/filedetails/?id=3726415174)** & **[Mare Nostrum: Maritime Sovereignty](https://steamcommunity.com/sharedfiles/filedetails/?id=3854945281)** — Official companions with zero-dependency soft integration.
- Compatible with most economy, politics, and UI mods.

---

## Current Features (`v0.2.5 Demo`)

### Real Tonnage, Qualitative Redlines & Fleet Roster
- Computes **real treaty tonnage** from hull class, `HP`, armor belt, and armament/yard build cost (with main-gun caliber advisories), replacing abstract ship counts.
- Capital ships and Cruisers count toward quotas; Destroyers, Torpedo Boats, Submarines, Supply Ships, and Troopships are exempt.
- Hover any ship, template, ledger row, or signatory rank for a live **single-ship displacement card** plus a hierarchical fleet roster with quota progress bars and qualitative limits.
- Navy laws matter: **`Jeune École`** grants `0.72×` compliant cruiser tonnage; **`Diplomatic Navy`** adds `+15%` council voting weight.

### Multilateral Naval Conference & Dynamic Treaties
- Once `Ironclad` is unlocked, coastal Great/Major Powers (`>= 10` ships, `>= 20` tonnage) can summon a multi-round conference across a 4-entry linked Victorian journal (**Overview**, **Treaty Council**, **Fleet Compliance**, **Naval Diplomacy**).
- Negotiate live inside the pinned **International Naval Conference Hall**: track stances and tallies, elect a Chair by effective tonnage, pick a historical venue (London, The Hague, Geneva, or port treaties), fast-track accords (unipolar, two-power, tripartite) or bargain yardstick and seat ratios clause by clause, and run crisis councils on walkouts.
- Multi-factor AI acceptance (fleet ratio, fiscal strain/reserves, navy laws, strategy, trust), `1.15` map coloring, Sea Power Ladder, and **Treaty Stability** / **Quota Usage** bars.
- Single-Chair deterministic settlement for MP sync; wartime breach exemption + 6-month postwar grace; 15-year peaceful conclusion.

### Sanctions, Real Embargoes & Treaty Diplomacy
- **Map Sanctions & Real Embargoes**: Propose `-15%` to `+15%` cap revisions, or right-click violating signatories on the map (**Diplomacy -> Move for Naval Treaty Sanctions**, also surfaced by top-bar alerts and crimson `[Over-Limit]/[Breach]/[Isolated]` badges). A **60%+** council majority (or direct action in 2-power treaties) strips the Chair, adds `+10` Infamy, cuts caps `-25%`, imposes **real Victoria 3 trade embargoes** from backing powers, penalizes credit/shipyards/fleet supply, and unlocks **0-Infamy Punitive Naval Enforcement** plays—while isolated states that disarm below their punished cap for 12 months can submit to lift isolation early.
- **Escalator Clause**: After the 6-month grace, if a non-signatory GP exceeds `85%` of Seat 1 (`5.0`) or `100%` of Seat 2 (`3.0`), signatories can raise caps `+20%` and speed up capital construction.
- **Naval Holiday, Mothballing & Scrapping**: Call a 3-year Naval Holiday, mothball peacetime reserves (`-18%` tonnage, `-20%` upkeep), or scrap old battleships for industrial conversion.
- **Submarine Protocol & Falsification**: Sign the London Submarine Protocol for prestige and raiding curbs, or hide `12%` tonnage via Falsification—risking exposure and sanctions.

### Bilateral Naval Limitation Treaty (War-Enforceable)
- Unilateral disarmament pact with Enforcer and Restricted-party journals: defaults to a **`60%`** cap, with post-signing **`30% / 50% / 60% / 75%`** tiers.
- Enforceable via **Diplomatic Play Wargoal** (`create_treaty`); auto-ends if enforcer and target go to war and pauses escalation during third-party wars.
- Enforcers get a breach alert, **Deliver Breach Ultimatum**, and map-level **Launch Punitive Naval Enforcement**; restricted states get **Mothball Reserve Fleet**, **Covert Falsification**, and **Cap-Relief Petition**.

### Synergy with Iron & Steam & Mare Nostrum
- Built to pair with **[Iron & Steam: Naval Overhaul](https://steamcommunity.com/sharedfiles/filedetails/?id=3726415174)** and **[Mare Nostrum: Maritime Sovereignty](https://steamcommunity.com/sharedfiles/filedetails/?id=3854945281)** in any order: raises super-capital ceilings, links Escalator races and maritime mandate clout into treaty votes, hammers isolated pariahs across sea sovereignty and oceanic hegemony, and illuminates custom Admiralty DLC medallions.
- Real displacement makes 10-slot refits a genuine **quality vs. fleet tonnage** tradeoff, while treaty-exempt destroyers and submarines shine as asymmetric counters.

---

## Version Info

- **Current Version**: `v0.2.5` (Early Demo)
- **Supported Languages**: English, 简体中文 (Full bilingual localization)
- **Multiplayer**: Fully `multiplayer_synchronized = true`
- **Game Version**: Victoria 3 **`1.15.*`** (updated for `1.15.3`)
- **Steam Workshop**: <https://steamcommunity.com/sharedfiles/filedetails/?id=3838936983>
- **GitHub Repository**: <https://github.com/NoFires/victoria3-naval-treaty-expanded>
