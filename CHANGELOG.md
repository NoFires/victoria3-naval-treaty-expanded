[English](CHANGELOG.md) | [简体中文](CHANGELOG_CN.md)

# Changelog — Naval Treaty Expanded

## [v0.3.0] - 2026-12-20

### Added
- Added three-tier over-limit sanctions (dockyard throughput −5/−10/−15%, navy goods +3/+6/+9%), voluntary public register disclosure with grace relief and 6/12-month credit recovery cycles, and in-port inspection compromises for isolated powers.
- Added the 2-of-4 Admiralty Inspectorate policy framework, proactive attaché audits based on public register vs. projection gaps, crisis-window falsification with voluntary correction, and voluntary surplus retirement preview/execution.
- Added venue-specific institutional effects, delegation mandates that auto-advance technical rounds, diplomatic backing costs when opposing isolation, visible delegate voting rationales, and a standalone, re-openable Naval Design Council.

### Changed
- Separated legal counted tonnage from naval projection power, anchored common era bands to member technologies, added live delta previews and history records for revision ballots, and shifted annual docket reviews to causal triggers based on deliveries and shifting fleets.

### Fixed
- Fixed displayed quota usage clamping at 120% when exceeding legal ceilings, added null-group guards to single-ship tonnage calculations, and added an observer guard to `nte_tooltips.gui`.

## [v0.2.10] - 2026-12-15

### Added
- Added **Move for Council Joint Naval Blockade** (available in the Permanent Naval Council and Diplomacy panel) and a dedicated Joint Naval Blockade journal entry using native 1.15 temporary naval hostilities: signatories can assemble fleets, engage an isolated or breaching power at sea, track sunken hulls, capital losses, flagships, and heavy port blockades, and trigger crossroads events (total war, continued hostilities, or ceasefire & surrender) as well as two-way reversal if the target defeats the coalition fleet.
- Added the **Post-Blockade Disarmament Conference** inside the International Naval Conference Hall, where victors vote on Versailles-style, Washington Standard, or Lenient Re-accession terms; signing enforces immediate hull scrapping and treaty ceilings, while refusing ignites a full coalition war.
- Added live ceiling formula breakdowns (`Base × +20% Escalator` / Disarmament terms), compliance grace countdowns, exact sanction grounds, and AI defiance intelligence directly inside Quota Bar, Signatory Seat, Tonnage Return, and Isolation Hearing tooltips.

### Changed
- Redesigned unilateral breach and Council isolation sanctions to focus on trade embargoes, maritime commerce disruption, and mild diplomatic/credit penalties—removing domestic shipyard and fleet supply debuffs so naval coercion comes from real Joint Naval Blockades rather than passive industrial penalties.
- Sanctioned AI powers now weigh naval supremacy, treasury health, naval doctrine, overshoot size, and sustained embargo pressure before deciding whether to voluntarily scrap surplus ships or defy sanctions and dare a Joint Naval Blockade; mid-blockade voluntary scrapping is disabled.
- Refined Conference Hall and treaty panel UI polish and tooltip formatting.

### Fixed
- Fixed Escalator Safeguard status priority and wording so active +20% headroom is clearly reflected right away and never shadowed by the generic threat banner, and immediately refreshes quota bars and compliance flags upon activation.
- Fixed isolation sanction eligibility so signatories in the 4-month compliance grace period or 6-month postwar demobilization window can no longer be impeached before grace expires, and fixed wartime breach suspension so minor 0-ship colonial skirmishes no longer wipe active breach penalties or grant free postwar exemptions.
- Fixed Council Isolation Sanctions being erased when a sanctioned power leaves, walks out of, or dissolves the treaty.

## [v0.2.9] - 2026-12-13

### Added
- Added automatic coalesced re-apportionment conferences and two-way quota recalibration whenever a signatory joins or withdraws from an active International Naval Limitation Treaty, with safe grace handling for shifted seats.

### Changed
- Sanctioned or persistently over-limit AI signatories—under both the International Naval Limitation Treaty and Bilateral Naval Limitation Treaties—now actively decommission and scrap excess treaty-counted warships month by month while at peace, prioritizing obsolete and older hulls while sparing exempt escorts, transports, and flagships.
- Over-limit or sanctioned AI navies now halt new treaty-counted capital ship, carrier, and cruiser construction in peacetime, and scrap offending oversized warships under Council isolation so AI powers genuinely disarm back to compliance.
- Improved Punitive Naval Enforcement AI so powers weigh relative fleet strength, naval power projection, and regional threat before acting, preventing weak navies from launching suicidal enforcement plays against vastly stronger great powers.
- Unified English and Chinese diplomatic and institution terminology across journals, events, and tooltips, and refreshed the Victorian cover artwork, main-menu medallion, and Conference Hall illustrations.

### Fixed
- Fixed five-round custom charter negotiation and fast-track preset re-apportionment so voted tonnage yardsticks, tie-breaks, and the Concert of Equals -10% reduction apply accurately, prevented AI powers from voting themselves into austere self-breach, and fixed the harsh-cut walkout option.
- Fixed a blank gray flag that could appear in Participating Countries after a signatory withdrew or ceased to exist, with regular journal and Conference Hall cleanup plus silent self-healing on existing saves.

## [v0.2.8] - 2026-12-13

### Fixed
- Updated the Submarine Protocol tooltip and integration notes for Mare Nostrum’s new strait tolls. The protocol still grants +6% sea control. Treaty rules are unchanged.

## [v0.2.7] - 2026-12-13

### Changed
- Near treaty limits, navies favor escorts and curb peacetime expansion. Recommissioning checks both bilateral and multilateral limits.
- Governments prioritize threats to home waters when considering emergency expansion and weigh their finances before acting.

## [v0.2.6] - 2026-12-12

### Changed
- Isolated countries lose Escalator Clause benefits and have their conference voting weight halved.
- Refusing a bilateral breach ultimatum (`nte_bilateral.3.b`) now also triggers a trade embargo.
- Freedom of the Seas actions lower Mare Nostrum sea-zone tension.
- AI: carrier construction is throttled under treaty caps, isolated AI mothballs or scraps ships to get back under its cap, AI uses punitive enforcement more consistently, and bilateral and accession events weigh Iron & Steam and Mare Nostrum factors.
- AI response to exposed tonnage falsification now depends on rivalry, relations, alliances, and war status.

### Fixed
- Fixed a rounding desync on the 60% sanction threshold.
- The Conference Hall sanction hearing summary still showed the old 75% threshold; it now shows 60%.

## [v0.2.5] - 2026-12-12

### Added
- Complete Naval Treaty Sanctions & Enforcement Overhaul: added two direct map-level Diplomatic Actions (right-click any violating country -> Move for Naval Treaty Sanctions and Launch Punitive Naval Enforcement with 0 Infamy and bespoke diplomatic icons), top-bar red alerts for both multilateral and bilateral treaty violators, crimson compliance tags ([Isolated]/[Breach]/[Over-Limit]/[Sanctionable]) right on the Signatory Tonnage Roll, a sanction guidance banner on the main treaty overview, tooltip action prompts, and an active Deliver Breach Ultimatum directive in the Bilateral Oversight journal.
- Added Submit to Inspectorate & Lift Isolation in Fleet Compliance so isolated powers that endure 12 months of sanctions and genuinely disarm below their punished -25% ceiling can publicly atone to end sanctions and fellow signatories' embargoes early (+4 treaty stability).
- Added a pressure-gated top-bar alert for Escalator Safeguard availability, full 3-mod soft-compatibility synergy with Mare Nostrum: Maritime Sovereignty and Iron & Steam: Naval Overhaul (maritime mandate voting clout, Escalator arms-race stability strain, arms-race victory/defeat treaty acceptance factors, and punitive enforcement victory stability closure), and 100% bespoke Victorian oil painting art across every event and office banner.

### Changed
- Strengthened multilateral isolation, multilateral breach, and bilateral breach sanctions with real bite: lowered Council isolation threshold from 75% to 60%, made all backing signatories impose real Victoria 3 trade embargoes upon passage (and on bilateral defiance), added +10 Infamy and Conference Chair removal, and added loan interest, trade advantage, shipyard/naval administration throughput, fleet supply/readiness, diplomatic reputation, and prestige penalties.
- Broadened sanction eligibility to cover immediate over-limit fleets, qualitative super-heavy breaches, exposed falsification, extreme infamy, and severely overextended Armed Maritime Inspection, with direct enforcement support in 2-power treaties and smarter AI voting across all 6 Conference Hall ballot types.

### Fixed
- Fixed a critical bug in treaty ratification where global revision, isolation sanction, and Naval Holiday cooldowns were initialized as permanent numeric values instead of expiring month timers, and added automatic one-time save-game self-healing so ongoing campaigns unlock Council motions on the next monthly tick.
- Fixed bilateral wartime auto-recommission leaving the mothballed fleet flag set, aligned shadowed bilateral falsification exposure with Mare Nostrum patrols, and safeguarded treaty exit cleanup for submarine protocol, isolation, and arms-race flags.

## [v0.2.4] - 2026-12-06

### Fixed
- Fixed an issue where the convening host who initiated the Founding Naval Conference could not stand for inaugural Chair if its active fleet ranked outside the top three: the initiating power now retains convening-host standing and automatically receives a dedicated fourth ballot ticket (complete with motion card, live tally row, diplomatic AI voting weights, and full cleanup) whenever outside the top three fleets, alongside founder goodwill parity for second and third candidates.
- Fixed an issue allowing players or AI powers to draft, ratify, or renegotiate separate International Naval Limitation Treaties while any plenary conference (Founding, Charter Re-apportionment, Tonnage Revision, Isolation Hearing, Withdrawal Crisis, or Quinquennial Review) was already in session, and paused ad-hoc accession invitation events during active conferences.

## [v0.2.3] - 2026-12-06

### Added
- Added a dedicated multi-round International Naval Conference Hall sub-journal accessible directly from the Treaty Overview and automatically pinned to the Outliner during active conferences, featuring bespoke Victorian conference dome & gavel artwork, live round countdown progress bar, multi-wave AI roll calls with motion tally percentages, live plenipotentiary stance roster, daily countdown clock, next-round and 7-day deadline event dispatches, a top-bar pending ballot alert, and automatic cleanup upon adjournment.
- Expanded multilateral naval order frameworks and situational early gavel advancement: added historical unipolar Two-Power Standard (7.5:3.5:3:1.75:1.0), classic Two-Power Parity (5:5:3:1.75:1.35), Tripartite Equals, Status-Quo Fleet Freeze, and five-round clause-by-clause drafting, with distinct early-gavel eligibility rules across chair venue designation, full-roll motions, and majority-decided ballots.

### Changed
- Redesigned the Ship Group Registry and Signatory Seat / Admiralty Ledger tooltips into structured Victorian tables displaying hull subtypes, active blueprint designs, scrollable long rosters, quota utilization progress bars, native ship-category icons, and dimmed zero-count rows, replacing missing glyph characters and adding bottom padding clear of tooltip lock badges.
- Recalibrated single-ship qualitative redlines and capital build-cost tonnage scaling steps across standalone and Iron & Steam: Naval Overhaul synergy modes (Overhaul-paired capitals calibrated to 7200 HP / 420 Armor / 13500 Cost, heavy cruisers to 3900 HP / 315 Armor / 3600 Cost, with clear >16-inch and >8-inch main-gun caliber advisories).

### Fixed
- Resolved duplicate daily countdown event ID conflicts (assigning an unused clock partner ID) and removed legacy orphaned stub events.
- Fixed Conference Hall AI random_list weight modifier syntax, null host custom-localization calls outside active conferences, ShipTemplate type comparisons (.Self), early-advance scripted GUI bindings, card minimum font sizes, and GUI hbox layout anchor errors.

## [v0.2.2] - 2026-12-04

### Added
- Multi-round Founding Naval Conference, Charter Re-apportionment Conference, and Emergency Crisis Council when top signatories withdraw, supporting Chair election weighted by effective naval tonnage, Chair-selected historical conference venue and dynamic treaty naming (London, coastal naval port, The Hague, or Geneva Naval Treaty), fast-track accords, and clause-by-clause yardstick and per-seat ratio negotiation (including Seat 1 containment caps).
- Unified single-ship treaty displacement cards embedded cleanly inside both FancyTooltip_Ship and FancyTooltip_ShipTemplate (via minimal +6-line gui/custom_tooltip.gui override), plus nested country warship category drill-down tooltips (Capital Ships, Coastal Defense, Cruisers & Carriers, Exempt Craft) across the Signatory Seat tooltip, revamped Admiralty Ledger tooltip, and Journal Entry ledger rows.
- Custom joint-mod main-menu DLC medallion (dlc_nte_overhaul) with dedicated Admiralty artwork when paired with Iron & Steam: Naval Overhaul.

### Changed
- Replaced naval power projection in treaty displacement accounting and single-ship qualitative redlines with Hull Class Base + Structural Durability (Max HP) + Armor Belt Thickness + Armament/Slipway Build Cost, plus live main-gun firepower caliber advisories (>16-inch capitals, >8-inch heavy cruisers).
- Reorganized monolithic scripts, events, GUI widgets, and localization into modular domain-grouped files; rewrote all event prose, tooltip cards, and conference labels in historical Victorian register.

### Fixed
- Fixed missing Country datacontext error (nte_standing_tier1 rendering empty parentheses in ratification events) and resolved localization and GUI static warnings for clean error.log execution.

## [v0.2.1] - 2026-12-01

### Added
- Added wartime compliance protection: Global Naval Limitation signatories at war are exempt from tonnage breach escalation and receive a 6-month postwar demobilization grace period (intra-treaty wars apply a small stability strain). Bilateral treaties now automatically terminate if enforcer and target go to war and pause breach escalation during third-party wars.
- Added a dedicated Bilateral Enforcer oversight journal entry and post-war create_treaty enforcement hook, plus three active directives for bilateral-restricted nations (Mothball Reserve Fleet, Covert Displacement Falsification, and Diplomatic Cap-Relief Petition) alongside passive bilateral intelligence audits.
- Added a 15-year peaceful conclusion outcome for the Global Naval Limitation Treaty, a 30-day founding recalibration window, a 10-year cooldown on repeat accession invitations, and a world bulletin event informing non-member coastal players when a global treaty forms.
- Added transparent quota and redline readouts across invitation, revision, falsification exposure, and Admiralty classification tooltips (showing current tonnage vs. prospective cap, personal revised cap, exposed culprit, peaceful/bilateral month progress, and dynamic hull rules).

### Changed
- Rebuilt Victorian journal widgets across all four linked treaty entries and bilateral journals: single-chair portrait with dark nameplate, Rank 6+ self highlight row and column-aligned Sea Power Ladder, inset Victorian decree cards with checkmark/lock badges, compact office banners, and bilateral face-off ruler portraits.
- Rebalanced Global Naval Limitation prerequisites and pacing: unlocked at Ironclad technology with 100 treaty cost, coastal and minimum fleet gates (10 ships / 20 tons to sign; 15 ships / 40 tons for Great Power invites), Chair selection and succession by effective naval tonnage, >= 50 tonnage requirement for GP top-seat priority, Submarine technology gate on the Submarine Protocol, and tightened Escalator Clause trigger (after 6-month grace, non-member GP exceeding 85% of Seat 1 cap or 100% of Seat 2 cap).
- Rebalanced treaty modifiers to remove trivial +1/-1 diplomatic reputation and tiny flat prestige numbers, replacing them with meaningful diplomatic reputation (+10 to +15 / -8), realistic attache influence cost (-50), and percentage-scaled prestige modifiers.

### Fixed
- Fixed cross-mod detection of Iron & Steam: Naval Overhaul in AI strategy weights by checking the global variable scope properly.
- Fixed the bilateral attache inspection button so it refreshes tonnage immediately without advancing the bilateral compliance month counter, and fixed exposure events for non-GNL bilateral falsifiers.

## [v0.2.0] - 2026-11-21

### Added
- **Treaty offices**: the Global Naval Limitation Treaty is now an overview entry plus three office entries (Treaty Council, Fleet Compliance, Naval Diplomacy). Decisions are grouped by office and shown as decree cards with real buttons.
- **Overview widgets**: tier ladder of the five quota ranks, portraits of our ruler and the conference chair, a directory of the treaty's other entries (vanilla journal cards, click to open), and a pin-to-outliner button while unpinned.
- **Invitations to accede** (`nte_global.15`): when the treaty is founded every other eligible Great Power is invited; powers that rise later get one invitation of their own. The AI weighs its attitude to the chair, navy law, strategy, fiscal pressure, war and naval superiority.
- **Map modes**: treaty members by standing, with bilateral treaty stripes; bilateral treaty map mode.
- **Treaty climate**: concord / strain modifiers on members while stability is high / low.
- **Bilateral treaty**: quota progress bar, expiry event (renew, ease to 75%, or let it lapse).
- Narrative rewrite of journal texts in both languages.

### Changed
- **Leaving only through the journal**: the treaty can no longer be withdrawn from in the diplomacy screen; use the journal button or a conference walkout.
- **The treaty survives withdrawals**: it dissolves only when no member is left or stability reaches 0.
- **AI members stay longer**: 5-year minimum membership for AI, escalator clause only under real pressure, much lower withdrawal weights.
- The treaty group is themed (no longer under "Additional Journal Entries"), the overview entry is pinned by default and announced with a popup.

### Fixed
- The overview entry stayed open forever after the treaty dissolved; it now closes, and the related script errors are gone.
- Participant list on the treaty entry, duplicate involved countries, isolation vote comparison errors, interest group loc data errors, and a crash from an unset renewal variable.

## [v0.1.1] - 2026-11-14

### Fixed
- **Real Tonnage Engine (`common/script_values/nte_ship_values.txt`)**:
  - Fixed all `is_ship_type` checks to use the required `ship_type:ship_type_*` scope prefix.
  - Added full 22-hull coverage (including `monitor`, `coastal_defense_ship`, `iron_frigate`, and modern hulls) and explicitly exempted unarmed `ship_type_early_troop_ship` and `ship_type_troop_ship` (`0` treaty tonnage).
- **GUI & VFS Assets (`gui/frontend/frontend_dlc.gui`, `common/alert_types/nte_alerts.txt`, `common/scripted_progress_bars/nte_bars.txt`)**:
  - Moved `zz_nte_frontend_dlc.gui` to `gui/frontend/frontend_dlc.gui` to cleanly override vanilla without duplicate `dlc_collection`/`dlc_button` registrations.
  - Replaced missing alert/progress-bar `.dds` texture paths with verified Vanilla `1.15.1` textures.
- **Observer-Safe Localization & Telemetry**:
  - Replaced `GetPlayer` with `ROOT.GetCountry` in `nte_btn_scrap_obsolete_hulls_desc`.
  - Fixed invalid `[scope:...]` `debug_log` formatting in `nte_bilateral_effects.txt` and added `nte_bilateral_strict_burden_paid` variable cleanup.
- **AI Strategy Injection (`common/ai_strategies/zz_nte_ai_strategy.txt`)**: Restored `value = wanted_navy_size_script_value` and all 7 Vanilla/Overhaul `ai_ship_category_*` base weights inside `INJECT:ai_strategy_default` so peacetime `wanted_navy_size` never collapses to zero.

### Changed & Improved
- **Journal Progress Bars UI (`localization/english/nte_l_english.yml`, `localization/simp_chinese/nte_l_simp_chinese.yml`)**: Shortened in-bar text on `nte_treaty_stability_bar` and `nte_personal_quota_bar` to prevent overlap/clipping, moving detailed explanations into `name`/hover tooltips.
- **Overhaul Co-Execution (`common/on_actions/zz_nte_overhaul_compat.txt`)**: Added `dreadnought_tech` era gate to `nte_global.10` so super-capital inspections do not fire prematurely in the wooden-sail era.
- **AI Treaty Decisions (`common/scripted_buttons/nte_scripted_buttons.txt`)**: Refined AI scoring for treaty buttons (`scrap`, `mothball`, `escalator`, `naval_holiday`, `submarine_protocol`, `falsify`).
- **Documentation**: Added `AGENTS.md`, synced `README.md`, and added `README_CN.md` to match Steam Workshop `v0.1.1`.

## [v0.1.0] - 2026-11-14

### Added
- Initial Early Demo release of **Naval Treaty Expanded** for Victoria 3 (`1.15.*`).
- Real tonnage calculation engine, locked `5:5:3:1.75:1.75:1.35` Global Naval Limitation Treaty with single-chair MP settlement, coercive/wargoal Bilateral Naval Limitation Treaty, multi-factor AI acceptance, and full English/简体中文 localization.
