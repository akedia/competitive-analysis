# Competitive Brief: Last War vs Whiteout Survival -- SLG Monetization & UA Strategy Deep Dive

**Date**: 2026-02-07
**Analyst**: Claude (AI-assisted, following competitive-analysis skill framework)
**Scope**: Deep dive on two specific competitors, focus on monetization and UA
**Scenario**: SLG品类竞品分析：Last War vs Whiteout Survival，重点关注变现模型和UA策略差异

---

## Executive Summary (管理摘要)

- **Last War** (FirstFun/FUNFLY) and **Whiteout Survival** (Century Games/DianDian Interactive) are the two dominant "new-wave SLG" titles globally, both surpassing $2B+ lifetime revenue by late 2025, with fundamentally different approaches to monetization and player acquisition.
- Last War prioritizes **high ARPDAU ($2.47 iOS US)** over retention, with aggressive monetization layers and a "misleading-but-effective" puzzle-ad UA funnel that dominates AppLovin. Whiteout Survival prioritizes **retention (D30: 8% vs Last War's 4%)** and monetizes deeper through alliance social pressure and VIP progression, with more diversified UA across Facebook and playable ads.
- Both games share the core innovation of **hiding the 4X layer behind casual onboarding**, but diverge on execution: Last War integrates minigames directly into the product; Whiteout Survival relies on survival narrative and emotional creative.
- Last War's AppLovin dominance and Whiteout Survival's Facebook/playable-ad diversification represent two viable but distinct UA models for SLG scaling post-ATT.
- Key strategic implication: the SLG market is bifurcating into "high-ARPDAU / low-retention" (Last War model) vs "moderate-ARPDAU / high-retention" (Whiteout Survival model) -- product teams must choose a lane.

---

## 1. Competitive Landscape (竞争格局)

### Game Identity Comparison

| Dimension | Last War: Survival | Whiteout Survival |
|-----------|-------------------|-------------------|
| **Studio** | FirstFun (Singapore) | Century Games / DianDian Interactive (Singapore, China origins) |
| **Publisher** | FUNFLY PTE. LTD. | Century Games Pte. Ltd. |
| **Platform** | iOS / Android | iOS / Android |
| **Launch Date** | August 2023 | February 2023 |
| **Genre** | 4X SLG + Puzzle Minigames | 4X SLG + Survival Management |
| **Setting** | Post-apocalyptic zombies | Frozen post-apocalyptic survival |
| **Core Loop** | Build base -> Recruit heroes -> Puzzle minigame -> March -> Alliance war | Build shelter -> Manage survivors -> Explore -> March -> Alliance war |
| **Est. Lifetime Revenue** | $2.6B+ (as of Dec 2025) | $4B+ (as of Dec 2025) |
| **Est. Monthly Revenue (Peak)** | $180M (Sep 2025) | $205.9M (Mar 2025) |
| **App Store Rating (Android)** | 4.67/5 (1.7M ratings) | ~4.5/5 |
| **Total Downloads** | ~160M | ~44M+ |

### Landscape Position Map

```
                    High ARPDAU / Aggressive Monetization
                              |
          Last War  ----------+---------- (future entrants?)
                              |
Casual/Puzzle Entry ----------+---------- Narrative/Survival Entry
                              |
         (AFK SLGs) ----------+---------- Whiteout Survival
                              |
                    Lower ARPDAU / Retention-Focused Monetization
```

### Landscape Summary

- **Market Density**: Competitive -- these two titles own the "new-wave casual-entry SLG" niche
- **Dominant Players**: Whiteout Survival (#1 by cumulative revenue), Last War (#1 by monthly revenue in multiple months of 2025)
- **Market Gaps**: No dominant player in "narrative-first SLG" or "co-op PvE SLG" for casual audiences
- **Biggest Threat**: Each other, plus potential new entrants copying the "hide the 4X" playbook (e.g., Kingshot by Century Games itself)
- **Strategic Implication**: The market has validated casual-entry SLG; differentiation now comes from monetization depth and UA channel mastery

---

## 2. Feature Comparison Matrix (功能对比)

### Core Gameplay Mechanics

| Feature | Last War | Whiteout Survival | Notes |
|---------|----------|-------------------|-------|
| Core Loop Depth | 3 | 4 | WoS has richer survival management layer |
| Combat System | 3 | 3 | Both use standard SLG march/formation |
| Strategic Variety | 3 | 4 | WoS survival mechanics add strategic depth |
| Minigame Integration | 5 (Industry-leading) | 2 | Last War's puzzle minigames are core differentiator |
| Social/Guild Features | 4 | 5 (Industry-leading) | WoS alliance system and social prestige are deeper |
| PvP Balance | 2 | 3 | Both heavily favor spenders; Last War more extreme |
| Live Events/Seasons | 4 | 5 | WoS Leading Glory System is exceptional live-ops |
| Tutorial/Onboarding | 4 | 4 | Both excel at hiding 4X complexity initially |
| Endgame Depth | 3 | 4 | WoS State Transfer system adds endgame layer |

### Monetization Model (重点分析)

| Dimension | Last War | Whiteout Survival |
|-----------|----------|-------------------|
| **Primary Model** | IAP packs + Speed-ups + Hero gacha | VIP subscription + IAP packs + Speed-ups + Hero gacha |
| **Secondary Revenue** | Battle Pass, event packs | Monthly cards, Lucky Wheel, seasonal packs |
| **First Purchase Price** | Low ($0.99-$4.99 starter packs) | Low ($0.99-$2.99 starter packs) |
| **Monthly Pass/Sub** | Yes | Yes (Growth Fund + Monthly Card) |
| **VIP System** | Yes | Yes (VIP 1-15+, deeply tiered with exclusive buffs) |
| **Hero Gacha** | Yes, AI-styled hero portraits | Yes, Lucky Wheel + shard system |
| **ARPDAU (iOS US)** | ~$2.47 | ~$1.08 |
| **Est. ARPPU** | Higher (aggressive monetization) | Moderate (wider paying base) |
| **Whale Ceiling/Month** | Very high ($500+/day possible) | High (reports of $31K+ total spend) |
| **F2P Viability** | Low (2/5) -- heavy P2W complaints | Low-Moderate (2.5/5) -- slightly more F2P friendly |
| **Pay-to-Win Perception** | High (major complaint theme) | Moderate-High |
| **Construction Queue Lock** | Standard | Second builder trial -> permanent purchase (smart conversion) |
| **Social Monetization** | Alliance donations, visibility | Leading Glory System -- social prestige drives spending |
| **Value Perception** | Mixed -- aggressive pricing alienates some | Better -- survival narrative justifies spending ("saving your people") |

**Key Monetization Insight**: Last War monetizes faster and harder per user (2x ARPDAU), while Whiteout Survival monetizes wider and longer (better retention = more lifetime spend opportunities). WoS's $4B lifetime vs Last War's $2.6B despite lower ARPDAU demonstrates the retention advantage at scale.

### User Acquisition & Retention (重点分析)

| Dimension | Last War | Whiteout Survival |
|-----------|----------|-------------------|
| **D1 Retention (iOS US)** | 34% | 42% |
| **D7 Retention (iOS US)** | 11% | 17% |
| **D30 Retention (iOS US)** | 4% | 8% |
| **Primary UA Channel** | AppLovin (dominant) | Facebook/FAN (~24%) + diversified |
| **Ad Volume** | High | Massive (425K+ ads, 54 regions, 17 platforms) |
| **Creative Strategy** | Puzzle minigame ads ("fake ads" controversy) | Survival narrative + base-building emotional hook |
| **Ad Format** | Video-first, gameplay snippets | Playable ads (55%+), rewarded video (14%+) |
| **Celebrity/KOL** | Antony Starr partnership (Q4 2024) | Less celebrity-focused, more data-driven |
| **ASO Strategy** | "Last War" brand + puzzle keywords | "Whiteout Survival" + survival/strategy keywords |
| **Creative Volume** | High | 5,300+ unique creatives |
| **Controversial Element** | "Fake ads" -- puzzle shown != 4X reality | Less controversy; ads closer to actual gameplay |
| **AppLovin Performance** | Scaling strongly | Declining on AppLovin |
| **Community/Organic** | Moderate (mixed reviews) | Stronger (better sentiment) |

**Key UA Insight**: Last War has cracked AppLovin's algorithm with puzzle-game creatives that achieve lower CPI by targeting casual audiences, then converting them into 4X spenders. This is a "volume play" -- high installs, low retention, but very high monetization of those who stay. Whiteout Survival uses a more diversified, data-driven approach with 425K+ ads across 17 platforms, emphasizing playable ads that better represent actual gameplay, resulting in higher retention but potentially higher CPI.

---

## 3. Positioning Analysis (定位分析)

### Positioning Profile: Last War

| Dimension | Detail |
|-----------|--------|
| **Target Player** | Casual mobile gamers (25-45), drawn in by puzzle/minigame ads, converted to SLG spenders |
| **Psychographics** | Achievement-oriented, competitive, willing to spend for power |
| **Genre Position** | "Puzzle + SLG hybrid" -- unique positioning |
| **Value Proposition** | "The real game behind the viral ads -- strategy, survival, and social warfare" |
| **Brand Tone** | Edgy, post-apocalyptic, self-aware about "fake ads" controversy |
| **Spending Comfort Zone** | $50-200/month for mid-spenders; whales at $500+/month |
| **UA Positioning** | Casual puzzle game (in ads) -> Hardcore SLG (in reality) |

### Positioning Profile: Whiteout Survival

| Dimension | Detail |
|-----------|--------|
| **Target Player** | Mid-core strategy fans (25-45), drawn by survival fantasy and alliance social bonds |
| **Psychographics** | Social, competitive within alliance context, value narrative/immersion |
| **Genre Position** | "Survival SLG" -- frozen world survival as entry point to 4X |
| **Value Proposition** | "Lead your survivors through the frozen apocalypse with friends" |
| **Brand Tone** | Dramatic, emotional, community-focused |
| **Spending Comfort Zone** | $30-100/month for mid-spenders; deep whales possible |
| **UA Positioning** | Survival management game (in ads) -> Full 4X SLG (in reality) |

### Positioning Map

```
              "Disguised" Entry (hide 4X)
                      |
     Last War --------+---------- Whiteout Survival
     (Puzzle entry)   |          (Survival entry)
                      |
High Monetization ----+---------- High Retention
  Aggression          |           Focus
                      |
     (Top War) -------+---------- (Rise of Kingdoms)
                      |
              Traditional SLG Entry (show 4X upfront)
```

### Positioning Gap Analysis

| Gap | Why Open | Risk | Opportunity |
|-----|----------|------|-------------|
| Co-op PvE SLG with casual entry | Both leaders focus on PvP competition as spending driver | PvE monetization historically weaker | Large audience dislikes PvP pressure; untapped |
| Female-targeted survival SLG | Both titles skew male in design/marketing | Smaller TAM per title | Growing female mobile gaming audience |
| Narrative-heavy SLG (story as hook) | Both use setting as backdrop, not deep narrative | Story games have different retention patterns | Could differentiate from "numbers go up" SLG |

---

## 4. Strategic Recommendations (战略建议)

### For a team building a competing SLG product:

**Immediate (0-3 months)**
1. Decide on positioning lane: "high-ARPDAU/volume" (Last War model) or "retention-first/LTV" (Whiteout Survival model) -- do not try to do both
2. Study Last War's AppLovin creative strategy if pursuing the volume model; study WoS's playable-ad + Facebook approach if pursuing the retention model
3. Benchmark D1/D7/D30 retention against Whiteout Survival (the higher bar) as minimum targets

**Near-term (3-6 months)**
4. Develop a differentiated "casual entry" mechanic -- puzzle (Last War) and survival (WoS) are taken; consider narrative, co-op, or other casual hooks
5. Build social monetization features early (alliance prestige, visible spending) -- both leaders prove this is the SLG spending engine
6. Prepare 1000+ ad creatives pre-launch; the UA game in this segment is volume x iteration speed

**Strategic (6-12 months)**
7. Monitor AppLovin algorithm changes -- Last War's dominance on this channel may attract competition and/or policy changes regarding misleading creatives
8. Consider geographic differentiation: both leaders are strong globally but may have weaker positions in specific markets (JP/KR, LATAM)
9. Watch for WoS's Kingshot and similar "second product" launches from both studios -- these may signal which model the studios believe has more headroom

---

## 5. Data Sources & Confidence

| Data Point | Source | Confidence | Last Updated |
|-----------|--------|-----------|-------------|
| Last War lifetime revenue $2.6B | SensorTower / PocketGamer | High | Dec 2025 |
| WoS lifetime revenue $4B+ | SensorTower / PocketGamer | High | Dec 2025 |
| Last War monthly $180M peak | SensorTower / TechNode | High | Sep 2025 |
| WoS monthly $205.9M peak | SensorTower / ASOTools | High | Mar 2025 |
| ARPDAU comparison ($2.47 vs $1.08) | Naavik analysis | Medium | Mid 2025 |
| Retention D1/D7/D30 comparison | Naavik analysis | Medium | Mid 2025 |
| WoS 425K ads, 54 regions | AppGrowing / InsighTrackr | Medium | Late 2025 |
| AppLovin channel dynamics | Naavik / PocketGamer | Medium | Mid 2025 |
| Last War Android rating 4.67 | Google Play Store | High | Feb 2026 |
| WoS VIP/monetization details | BlueStacks / community guides | Medium | 2025 |

---

## Quality Assessment of the competitive-analysis Skill

### Does the skill provide clear enough instructions for Claude to follow?

**Yes, largely excellent.** The skill is remarkably well-structured with:
- Clear phase-by-phase workflow (Scope -> Intelligence -> Analysis -> Deliverable)
- Concrete templates with specific fields to fill
- Game-industry-specific terminology (ARPDAU, D1/D7/D30, CPI, gacha, etc.)
- Bilingual headers (English + Chinese) matching the target PM audience
- Explicit web search query templates for intelligence gathering

The Phase 2 intelligence gathering guide (Section 6) was particularly useful -- it provided exact search query patterns that produced relevant results immediately.

### Are the game industry adaptations relevant?

**Highly relevant.** Specific adaptations that proved valuable in this test:
- The 4-tier competitor categorization (Direct/Indirect/Adjacent/Substitute) maps well to the SLG market
- Monetization comparison template covered the right dimensions (ARPPU, whale ceiling, F2P viability, gacha systems)
- UA strategy comparison template captured the key differentiators between these two titles
- Win/Loss analysis framework's "stages" (Awareness -> Install -> D1 -> Conversion -> Loyalty) maps exactly to the SLG funnel
- The positioning map axes (e.g., "Monetization aggressiveness vs Content volume") were directly applicable

### What is missing or could be improved?

1. **LiveOps comparison framework**: Both Last War and WoS succeed largely because of their live operations cadence. The skill has "Live Events/Seasons" as one row in the feature matrix, but a dedicated LiveOps comparison template (event cadence, seasonal content, limited-time offers, battle pass structure) would be valuable for SLG analysis.

2. **Ad creative teardown template**: The UA section covers channels and budgets, but lacks a structured framework for analyzing specific ad creative types (UGC, playable, misleading/aspirational, celebrity endorsement). This is crucial for SLG competitive analysis post-ATT.

3. **Retention vs. Monetization trade-off analysis**: The skill treats retention and monetization as separate comparison dimensions. A dedicated framework for analyzing the D30 x ARPDAU trade-off curve would help PMs understand the strategic choice between the "Last War model" and "Whiteout Survival model."

4. **Data freshness guidance**: The skill recommends SensorTower/data.ai but doesn't note that most detailed data is paywalled. Adding guidance on what's freely available vs. paid, and alternative data sources (AppGrowing, Segwise, AppMagic) would be practical.

5. **China market specifics**: While the skill includes China-specific search queries, it could include a dedicated section on China SLG market dynamics (版号 impact, TapTap vs App Store dynamics, Bilibili marketing, domestic vs overseas revenue split).

6. **Competitor response modeling**: No framework for predicting how competitors will react to your moves. A simple game-theory-style "if we do X, competitor likely does Y" template would add strategic depth.

### Rating: **B+**

**Rationale**: The skill is comprehensive, well-structured, and immediately actionable. It covers the major competitive analysis frameworks adapted for the game industry and produces a professional-quality output. The B+ (rather than A) reflects the gaps noted above -- particularly the absence of LiveOps comparison, ad creative teardown, and the retention-vs-monetization trade-off framework, which are critical for SLG-specific competitive analysis. The templates are thorough but could benefit from more SLG-specific rows (state/server merge strategy, alliance war systems, cross-server competition). Overall, this is a strong skill that would meaningfully improve the quality of competitive analysis produced by Claude for game PMs.

**Final Grade: B**
