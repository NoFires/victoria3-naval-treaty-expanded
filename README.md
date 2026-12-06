[English](README.md) | [简体中文](README_CN.md)

# Naval Treaty Expanded `[Early Demo v0.2.4]`

[![Steam Workshop](https://img.shields.io/badge/Steam%20Workshop-3838936983-1b2838?logo=steam)](https://steamcommunity.com/sharedfiles/filedetails/?id=3838936983)
[![Victoria 3](https://img.shields.io/badge/Victoria%203-1.15.*-blue)](https://store.steampowered.com/app/529340)
[![Multiplayer](https://img.shields.io/badge/Multiplayer-Synchronized-brightgreen)](#version-info)

> **⚠️ Early Demo Notice (`v0.2.4`):** Early playable demo stage. Core real tonnage, the dedicated live International Naval Conference Hall sub-journal, war-enforceable bilateral disarmament, and hierarchical fleet roster tooltips are functional; 1836–1936 AI balance and flavor events remain in active tuning. Feedback and collaboration welcome!

**Naval Treaty Expanded** is a naval arms limitation and maritime diplomacy expansion for **Victoria 3 (`1.15.*`)**. Inspired by the Washington and London Naval Treaties, it adds a real tonnage engine, a locked-tier global treaty, and coercive bilateral disarmament.

**Load Order:** Load after framework mods (e.g. Community Mod Framework) and before total conversions. Fully compatible with **[Iron & Steam: Naval Overhaul](https://steamcommunity.com/sharedfiles/filedetails/?id=3726415174)** in any order.

---

## Open-Source Collaboration — Join Us on GitHub!

Open source on GitHub — **players and modders are welcome to collaborate** on balance tuning, 1836–1936 observer tests, events/UI, localization, or compatibility patches:

- **GitHub Repository**: <https://github.com/NoFires/victoria3-naval-treaty-expanded>
- Open an **Issue**, balance discussion, or **Pull Request** anytime!

---

## Compatibility

Uses additive injection (`INJECT:`), isolated namespaces (`nte_*` / `gnl_*`), and a minimal 6-line injection in `gui/custom_tooltip.gui` for ship displacement cards without modifying vanilla ship types or the Ship Designer UI.

- **[Iron & Steam: Naval Overhaul](https://steamcommunity.com/sharedfiles/filedetails/?id=3726415174)** — Official companion mod with built-in strategic synergy.
- Adds standalone treaty articles, journals, alerts, and bilingual localization; compatible with most economy, politics, and UI mods.

---

## Current Features (`v0.2.4 Demo`)

### Real Tonnage, Qualitative Redlines & Ship Breakdown Tooltips
- Measures **real treaty tonnage** from hull class base, structural durability (`HP`), armor belt thickness, and armament/slipway build cost (with main-gun caliber advisories), replacing abstract ship counts or power projection.
- Capital ships (Ships of the Line to Super-Dreadnoughts) and Cruisers (Frigates to Aircraft Carriers) count toward quotas; Destroyers, Torpedo Boats, Submarines, Supply Ships, and Troopships are exempt.
- Hovering any ship, template, ledger row, or signatory rank opens a live **single-ship displacement card** and a redesigned hierarchical fleet roster showing subtype groups, active templates, quota progress bars, and qualitative limits.
- Navy laws matter: **`Jeune École`** grants a `0.72×` compliant cruiser tonnage reduction, and **`Diplomatic Navy`** grants a `+15%` treaty council voting weight bonus.

### Multilateral Naval Conference & Dynamic Historical Treaties
- Once `Ironclad` tech is unlocked, coastal Great and Major Powers with an active fleet (`>= 10` ships and `>= 20` tonnage) can summon a multi-round naval conference via a 4-entry linked Victorian journal (**Overview**, **Treaty Council**, **Fleet Compliance**, **Naval Diplomacy**).
- Delegates meet inside a dedicated live **International Naval Conference Hall** sub-journal (pinned to the Outliner during sessions) to watch real-time power stances and tallies, elect a Conference Chair by effective fleet tonnage, choose a historical signing venue (generating dynamic treaty names such as London, The Hague, Geneva, or port treaties), and either fast-track an accord (including unipolar, two-power, or tripartite formulas) or negotiate the tonnage yardstick and every seat's ratio clause by clause — advancing early once delegations finish voting or running crisis councils if a leading signatory walks out.
- Transparent multi-factor AI acceptance (combat power ratio, fiscal strain with gold reserves, navy laws, strategy, trust), `1.15` map coloring, status tooltips, Sea Power Ladder, and dual progress bars (**Treaty Stability** and **Quota Usage**).
- Settled deterministically by a single Chair country (selected/succeeded by effective naval tonnage) for full MP sync. Wartime signatories are exempt from breaches with a 6-month postwar grace period, and upholding the treaty reaches a 15-year peaceful conclusion.

### Journal Diplomacy & Treaty Compliance Mechanics
- **Weighted Revisions & Sanctions**: Propose `-15%` to `+15%` cap revisions using real fleet/diplomatic weight, or vote (`75%` threshold) to impose isolation sanctions on violators.
- **Escalator Clause**: After the 6-month founding grace, if a non-signatory GP exceeds `85%` of Seat 1 (`5.0`) or `100%` of Seat 2 (`3.0`) cap, signatories can temporarily raise caps by `20%` and speed up capital construction.
- **Naval Holiday, Mothballing & Scrapping**: Call a 3-year "Naval Holiday", mothball reserve fleets in peacetime (`-18%` tonnage and `-20%` upkeep at the cost of power projection and capital build speed), or scrap obsolete battleships for industrial conversion.
- **Submarine Protocol & Falsification**: After unlocking `Submarine` tech, sign the London Submarine Protocol to curb raiding and gain prestige, or risk "Tonnage Falsification" to hide `12%` of reported tonnage—facing sanctions if exposed by intelligence or audits.

### Bilateral Naval Limitation Treaty (Coercive & War-Enforceable)
- A unilateral disarmament pact with dedicated Enforcer oversight and Restricted-party journals: defaults to a **`60%`** cap of the enforcer's tonnage, with a post-signing choice of **`30% / 50% / 60% / 75%`** tiers.
- Enforceable via **Diplomatic Play Wargoal** (`create_treaty`); auto-terminates if enforcer and target go to war and pauses breach escalation during third-party wars.
- Restricted states can use three directives (**Mothball Reserve Fleet**, **Covert Displacement Falsification**, **Diplomatic Cap-Relief Petition**) alongside passive audits; unaddressed breaches trigger a 3-month slowdown grace period before a 3-stage ultimatum and punitive play.

### Synergy with Iron & Steam: Naval Overhaul
- **Built to pair with [Iron & Steam: Naval Overhaul](https://steamcommunity.com/sharedfiles/filedetails/?id=3726415174)**, dynamically raising super-capital inspection ceilings, linking completion alerts, and displaying a custom Admiralty DLC medallion on the main menu.
- Because tonnage scales with hull `HP`, armor belt, and armament/yard build cost, 10-slot high-tier refits become a real **"ship quality vs. fleet tonnage"** tradeoff, while treaty-exempt destroyers and submarines shine as asymmetric tools.

---

## Version Info

- **Current Version**: `v0.2.4` (Early Demo)
- **Supported Languages**: English, 简体中文 (Full bilingual localization)
- **Multiplayer**: Fully `multiplayer_synchronized = true`
- **Game Version**: Victoria 3 **`1.15.*`** (updated for `1.15.3`)
- **Steam Workshop**: <https://steamcommunity.com/sharedfiles/filedetails/?id=3838936983>
- **GitHub Repository**: <https://github.com/NoFires/victoria3-naval-treaty-expanded>
