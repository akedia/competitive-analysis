---
name: competitive-analysis
description: |
  Game industry competitive analysis framework for product managers.
  Provides structured methodologies for analyzing competing games, studios, and market positioning.
  Use when: (1) mapping the competitive landscape for a game genre or product,
  (2) building feature comparison matrices across competing titles,
  (3) analyzing positioning, monetization, or UA strategy differences,
  (4) conducting win/loss analysis on player acquisition and churn,
  (5) identifying market trends, genre shifts, and platform changes,
  (6) creating competitive intelligence briefs with web research.
  Triggers: "competitive analysis", "competitor research", "竞品分析", "竞争对手",
  "竞品调研", "市场分析", "competitor comparison", "market positioning",
  "feature matrix", "win loss analysis", "genre analysis", "品类分析",
  "竞品报告", "市场调研", "对标分析"
---

# Competitive Analysis - Game Industry Framework

A structured competitive analysis system designed for game product managers (游戏产品负责人). Provides frameworks for landscape mapping, feature comparison, positioning analysis, win/loss methodology, and market trend identification — all adapted for the game industry context.

## Table of Contents

1. [Competitive Landscape Mapping](#1-competitive-landscape-mapping-竞争格局)
2. [Feature Comparison Matrix](#2-feature-comparison-matrix-竞品特征矩阵)
3. [Positioning Analysis](#3-positioning-analysis-市场定位分析)
4. [Win/Loss Analysis](#4-winloss-analysis-竞争得失分析)
5. [Market Trend Identification](#5-market-trend-identification-市场趋势识别)
6. [/competitive-brief Command Workflow](#6-competitive-brief-command-workflow)
7. [Web Research Guide](#7-web-research-guide-情报收集)
8. [Templates & Quick Reference](#8-templates--quick-reference)
9. [LiveOps Comparison Framework](#9-liveops-comparison-framework-运营对比)
10. [Ad Creative Teardown Template](#10-ad-creative-teardown-template-素材拆解)
11. [Retention vs Monetization Trade-off](#11-retention-vs-monetization-trade-off-留存-变现权衡)
12. [Data Source Guide](#12-data-source-guide-数据源指南)
13. [China Market Analysis](#13-china-market-analysis-中国市场分析)
14. [Competitor Response Modeling](#14-competitor-response-modeling-竞争应对建模)

---

## 1. Competitive Landscape Mapping (竞争格局)

Map the full competitive environment by categorizing competitors into four tiers. This prevents tunnel vision on direct competitors while revealing threats from adjacent categories.

### Competitor Categories

| Category | Definition | Game Industry Examples |
|----------|-----------|----------------------|
| **Direct Competitors** (直接竞品) | Same genre, same target audience, same platform | Two open-world RPGs on mobile targeting mid-core players |
| **Indirect Competitors** (间接竞品) | Different genre, competes for same player time/spend | A gacha RPG vs a gacha card game — different gameplay, same spending audience |
| **Adjacent Competitors** (相邻竞品) | Same genre but different audience or platform | PC MMO vs mobile MMO; hardcore SLG vs casual SLG |
| **Substitute Competitors** (替代竞品) | Different product entirely that fulfills same need | Short-video apps competing for entertainment time; board game adaptations |

### Landscape Mapping Process

**Step 1: Define your game's core identity**

```
Genre:           [e.g., 4X SLG]
Platform:        [e.g., Mobile (iOS/Android)]
Target Audience: [e.g., Male 25-45, mid-core strategy fans, willing to spend $50+/month]
Core Loop:       [e.g., Build → Train → March → Battle → Expand]
Monetization:    [e.g., VIP subscription + gacha heroes + speed-ups]
```

**Step 2: Populate each competitor category (aim for 3-5 per category)**

For each competitor, capture:

```markdown
### [Game Title]
- **Studio/Publisher**:
- **Category**: Direct / Indirect / Adjacent / Substitute
- **Platform**: iOS / Android / PC / Console / Cross-platform
- **Launch Date**:
- **Est. Monthly Revenue**: (from SensorTower/data.ai if available)
- **Est. DAU/MAU**:
- **Key Differentiator**: What makes this competitor notable
- **Threat Level**: High / Medium / Low
- **Threat Rationale**: Why this level
```

**Step 3: Create a visual landscape map**

Use a 2x2 matrix plotting competitors along the two most strategic dimensions for your product:

```
                    High Production Value
                           │
        AAA Premium ───────┼──────── AAA F2P
        (Genshin)          │         (Wuthering Waves)
                           │
Low Accessibility ─────────┼──────────── High Accessibility
                           │
        Niche Hardcore ────┼──────── Casual Mass-market
        (Arknights)        │         (AFK Journey)
                           │
                    Low Production Value
```

Common axis pairs for game industry:
- Production value vs Accessibility
- Core depth vs Session length
- Monetization aggressiveness vs Content volume
- PvP focus vs PvE focus
- Player skill ceiling vs Time investment

### Landscape Assessment Output

After mapping, summarize:

```markdown
## Competitive Landscape Summary

**Market Density**: [Saturated / Competitive / Emerging / Blue Ocean]
**Dominant Players**: [Top 2-3 by revenue/DAU]
**Market Gaps Identified**: [Underserved player segments or mechanic combinations]
**Biggest Threats**: [Which competitors and why]
**Strategic Implications**: [What this landscape means for our product decisions]
```

---

## 2. Feature Comparison Matrix (竞品特征矩阵)

Systematically compare game features across competitors. This framework covers the dimensions that matter most to game PMs.

### Rating Scale

| Score | Label | Meaning |
|-------|-------|---------|
| 5 | Industry-leading (行业标杆) | Sets the standard others copy |
| 4 | Strong (优秀) | Clearly above average, a selling point |
| 3 | Adequate (合格) | Meets player expectations, not a differentiator |
| 2 | Below average (不足) | Noticeable gap, potential churn driver |
| 1 | Poor/Missing (缺失) | Major weakness or feature absent |
| N/A | Not applicable | Feature not relevant to this game type |

### Game Feature Comparison Template

```markdown
## Core Gameplay Mechanics (核心玩法)

| Feature | Our Game | Competitor A | Competitor B | Competitor C | Notes |
|---------|----------|-------------|-------------|-------------|-------|
| Core Loop Depth | | | | | |
| Combat System | | | | | |
| Strategic Variety | | | | | |
| Progression System | | | | | |
| Social/Guild Features | | | | | |
| PvP Balance | | | | | |
| PvE Content Volume | | | | | |
| Live Events/Seasons | | | | | |
| Tutorial/Onboarding | | | | | |
| Endgame Depth | | | | | |

## Art & Production (美术与品质)

| Feature | Our Game | Competitor A | Competitor B | Competitor C | Notes |
|---------|----------|-------------|-------------|-------------|-------|
| Art Style Distinctiveness | | | | | |
| Character Design | | | | | |
| World/Map Design | | | | | |
| Animation Quality | | | | | |
| UI/UX Polish | | | | | |
| Audio/Music | | | | | |
| Performance/Optimization | | | | | |
| Localization Quality | | | | | |

## Monetization Model (付费模型)

| Feature | Our Game | Competitor A | Competitor B | Competitor C | Notes |
|---------|----------|-------------|-------------|-------------|-------|
| Primary Revenue Model | | | | | Gacha/Battle Pass/Subscription/IAP |
| ARPPU (Est.) | | | | | |
| Pay-to-Win Perception | | | | | Lower = better |
| F2P Viability | | | | | Higher = more F2P friendly |
| First Purchase Conversion | | | | | |
| Pricing Tiers | | | | | |
| Value Perception | | | | | |
| Whale Ceiling | | | | | Max monthly spend opportunity |

## User Acquisition & Retention (获客与留存)

| Feature | Our Game | Competitor A | Competitor B | Competitor C | Notes |
|---------|----------|-------------|-------------|-------------|-------|
| App Store Rating | | | | | |
| Download Volume (Est.) | | | | | |
| D1/D7/D30 Retention (Est.) | | | | | |
| UA Creative Quality | | | | | |
| Social Media Presence | | | | | |
| Community Size | | | | | |
| Influencer/KOL Strategy | | | | | |
| Cross-promotion | | | | | |

## Platform & Technical (平台与技术)

| Feature | Our Game | Competitor A | Competitor B | Competitor C | Notes |
|---------|----------|-------------|-------------|-------------|-------|
| Platform Coverage | | | | | |
| Cross-play Support | | | | | |
| Client Size | | | | | |
| Min Device Requirements | | | | | |
| Update Frequency | | | | | |
| Server Stability | | | | | |
```

### Interpreting the Matrix

After filling the matrix, generate:

1. **Strength Map**: Where do we score 4-5 that competitors score 1-3? These are defensible advantages.
2. **Vulnerability Map**: Where do competitors score 4-5 and we score 1-3? These are urgent gaps.
3. **Parity Zone**: Where everyone scores 3? These are table stakes — maintain but do not over-invest.
4. **Differentiation Opportunities**: Where no one scores above 3? Potential blue ocean features.

---

## 3. Positioning Analysis (市场定位分析)

Understand how each competitor positions itself and identify open positioning territory.

### Positioning Dimensions for Games

Analyze each competitor across these dimensions:

```markdown
### Positioning Profile: [Game Title]

**Target Player Persona**:
- Demographics: [Age, gender, spending tier]
- Psychographics: [Competitive, social, collector, explorer, etc.]
- Play Patterns: [Session length, frequency, peak times]

**Genre Positioning**:
- Primary Genre: [e.g., Turn-based RPG]
- Sub-genre/Niche: [e.g., Waifu collector with tactical combat]
- Genre Innovation Claim: [What they claim is new]

**Value Proposition** (one sentence):
- [e.g., "The most visually stunning open-world RPG on mobile with console-quality exploration"]

**App Store Positioning**:
- Title Keywords: [Key terms in app name/subtitle]
- Screenshot Messaging: [What the first 3 screenshots emphasize]
- Category Ranking Strategy: [Which categories they target]
- Review Sentiment Themes: [Top positive/negative themes from reviews]

**Brand & Narrative Positioning**:
- IP/Lore Depth: [Original IP / Licensed IP / Minimal lore]
- Tone: [Serious, humorous, edgy, wholesome, etc.]
- Community Identity: [What does the playerbase identify as?]

**Monetization Positioning**:
- Perception Target: [Premium / Fair F2P / Generous / Pay-to-win]
- Spending Comfort Zone: [What monthly spend feels "normal" in this game]

**UA Positioning**:
- Primary UA Channels: [Performance ads, influencer, organic, cross-promo]
- Creative Themes: [What do their ads emphasize — gameplay, story, characters, social?]
- Target CPI Range: [If estimable]
```

### Positioning Map

Create a positioning map using the two most differentiating axes:

```
Example: Mobile RPG Market Positioning

              Hardcore / Depth
                    │
     Honkai Star ───┼──── Raid: Shadow
     Rail            │     Legends
                    │
  Story-Driven ─────┼──────── Collection-Driven
                    │
     Genshin ───────┼──── AFK Arena
     Impact          │
                    │
              Casual / Accessible
```

### Positioning Gap Analysis

```markdown
## Open Positioning Territories

| Gap Description | Why It's Open | Risk Assessment | Opportunity Size |
|----------------|---------------|-----------------|-----------------|
| [Underserved combo] | [No one owns this space] | [Why competitors avoid it] | [TAM estimate] |
```

---

## 4. Win/Loss Analysis (竞争得失分析)

Systematic analysis of why players choose your game or a competitor. In the game industry, "wins" and "losses" happen at multiple stages.

### Win/Loss Stages

| Stage | Win Looks Like | Loss Looks Like |
|-------|---------------|-----------------|
| **Awareness** | Player sees our ad/content and clicks | Player ignores or never sees us |
| **Install** | Player downloads our game | Player downloads competitor instead |
| **Day 1 Retention** | Player returns after first session | Player churns after tutorial |
| **Conversion** | Player makes first purchase | Player stays F2P or churns before paying |
| **Loyalty** | Player stays 30/60/90 days | Player churns to competitor |
| **Advocacy** | Player recommends to friends | Player warns others away |

### Win/Loss Data Collection Framework

```markdown
## Win Analysis Template

**Analysis Period**: [Date range]
**Data Sources**: [App store reviews, community surveys, social media, support tickets, analytics]

### Why Players Choose Us (Install Wins)
| Reason Category | Frequency | Representative Quote | Actionable Insight |
|----------------|-----------|---------------------|-------------------|
| Art/Visual Appeal | | | |
| Gameplay Hook | | | |
| IP/Brand | | | |
| Friend Referral | | | |
| Ad Creative | | | |
| App Store Discovery | | | |

### Why Players Stay (Retention Wins)
| Reason Category | Frequency | Representative Quote | Actionable Insight |
|----------------|-----------|---------------------|-------------------|
| Core Loop Satisfaction | | | |
| Social/Guild Bonds | | | |
| Collection Progress | | | |
| Competitive Drive | | | |
| Content Updates | | | |
| Sunk Cost / Investment | | | |

### Why Players Leave (Loss Analysis)
| Reason Category | Frequency | Where They Go | Preventable? | Action |
|----------------|-----------|--------------|-------------|--------|
| Content Drought | | | | |
| Pay-to-Win Frustration | | | | |
| Power Creep | | | | |
| Better Competitor Launch | | | | |
| Bug/Performance Issues | | | | |
| Social Group Dissolution | | | | |
| Life Changes | | | | |

### Competitive Loss Patterns
| Lost To | Player Segment | Primary Reason | Secondary Reason | Recovery Strategy |
|---------|---------------|---------------|-----------------|-------------------|
| [Game A] | | | | |
| [Game B] | | | | |
```

### Win/Loss Scoring

Calculate competitive win rates by segment:

```markdown
## Competitive Win Rate Dashboard

| Competitor | Install Win Rate | D30 Retention vs Them | Revenue/Player vs Them | Trend |
|-----------|-----------------|----------------------|----------------------|-------|
| Game A | 55% (we win) | -12% (they win) | +8% (we win) | Declining |
| Game B | 40% (they win) | +5% (we win) | -15% (they win) | Stable |
```

---

## 5. Market Trend Identification (市场趋势识别)

Identify macro and micro trends that will reshape the competitive landscape.

### Trend Categories

**Genre & Gameplay Trends (品类趋势)**
- Genre convergence/hybridization (e.g., SLG + roguelike, RPG + idle)
- Emerging sub-genres gaining traction
- Mechanic innovations spreading across genres
- Session length and play pattern shifts

**Platform & Technology Trends (平台趋势)**
- New platform opportunities (VR, cloud gaming, new consoles)
- Cross-platform play adoption
- Device capability improvements enabling new features
- Distribution channel changes (new stores, sideloading policies)

**Monetization Trends (付费趋势)**
- Shifting player spending preferences
- Regulatory changes affecting monetization (gacha laws, minor protections)
- New monetization models gaining acceptance
- Price point shifts and inflation effects

**Player Behavior Trends (玩家行为趋势)**
- Demographic shifts in gaming audiences
- Social feature expectations
- Content consumption patterns (streaming, UGC)
- Community platform migration (Discord, Reddit, Bilibili, TikTok)

**Market Structure Trends (市场结构趋势)**
- Studio consolidation / M&A activity
- New entrants from other industries (tech companies, film studios)
- Geographic market shifts (growth regions)
- Funding/investment climate for game studios

### Trend Analysis Template

For each identified trend:

```markdown
### Trend: [Name]

**Category**: Genre / Platform / Monetization / Player Behavior / Market Structure
**Signal Strength**: Strong (multiple data points) / Moderate (emerging signals) / Weak (early indicators)
**Time Horizon**: Near-term (0-6 months) / Mid-term (6-18 months) / Long-term (18+ months)

**Evidence**:
1. [Data point or observation]
2. [Data point or observation]
3. [Data point or observation]

**Impact on Our Product**:
- Opportunity: [How we could benefit]
- Threat: [How this could hurt us]

**Impact on Competitors**:
- [Competitor A]: [How they're positioned for this trend]
- [Competitor B]: [How they're positioned for this trend]

**Recommended Action**:
- [ ] [Specific action item]
- [ ] [Specific action item]
```

### Trend Prioritization Matrix

```
                    High Impact
                       │
    Monitor ───────────┼──────── Act Now
    Closely             │         (Strategic Priority)
                       │
Low Certainty ─────────┼──────────── High Certainty
                       │
    Watch &  ───────────┼──────── Prepare
    Wait                │         (Plan & Resource)
                       │
                    Low Impact
```

---

## 6. /competitive-brief Command Workflow

When the user requests a competitive brief (via "/competitive-brief" or asks for a competitive analysis report), follow this structured workflow.

### Phase 1: Scope Definition

Ask the user to clarify (or infer from context):

```
1. What is your game / product? (Genre, platform, target audience)
2. What is the analysis goal?
   a) Full landscape mapping (broad)
   b) Deep dive on specific competitors (focused)
   c) Trend/opportunity analysis (strategic)
   d) Pre-launch competitive positioning (planning)
3. Which competitors should be included? (or "find the top competitors for me")
4. What time frame? (current snapshot / historical comparison / forward-looking)
5. Any specific concerns? (e.g., "a new competitor just launched", "our retention is dropping")
```

### Phase 2: Intelligence Gathering (Web Research)

Use WebSearch to gather competitive intelligence. Run these searches systematically:

**Market & Revenue Data**:
```
Search: "[game name] revenue 2025 2026 SensorTower data.ai"
Search: "[game name] downloads monthly active users 2026"
Search: "[genre] mobile game market size revenue 2026"
Search: "[genre] top grossing games [region] 2026"
```

**Product & Feature Intel**:
```
Search: "[game name] latest update patch notes 2026"
Search: "[game name] new features roadmap"
Search: "[game name] review app store rating"
Search: "[game name] player complaints reddit community"
```

**UA & Marketing Intel**:
```
Search: "[game name] advertising campaign creative 2026"
Search: "[game name] influencer partnership KOL"
Search: "[game name] app store optimization ASO keywords"
Search: "[game name] user acquisition strategy"
```

**Studio & Business Intel**:
```
Search: "[studio name] funding acquisition 2026"
Search: "[studio name] new game announcement"
Search: "[studio name] hiring expansion studio size"
Search: "[genre] new games launching 2026"
```

**China Market Specific** (if relevant):
```
Search: "[游戏名] 流水 月收入 2026"
Search: "[品类] 手游 排行榜 畅销 2026"
Search: "[游戏名] 版号 审批"
Search: "[游戏名] TapTap 评分 评论"
```

### Phase 3: Analysis & Synthesis

Apply the frameworks from Sections 1-5 based on the analysis goal:

| Goal | Primary Frameworks | Deliverable Focus |
|------|--------------------|-------------------|
| Full landscape | Landscape Mapping + Feature Matrix | Broad competitor map with categorization |
| Deep dive | Feature Matrix + Positioning + Win/Loss | Detailed 1:1 comparison with actionable gaps |
| Trend analysis | Trend Identification + Positioning | Forward-looking strategic recommendations |
| Pre-launch | All frameworks | Go/no-go competitive readiness assessment |

### Phase 4: Deliverable — Competitive Brief

Structure the final output as:

```markdown
# Competitive Brief: [Your Game] vs [Market/Competitors]
**Date**: YYYY-MM-DD
**Analyst**: Claude (AI-assisted)
**Scope**: [Full landscape / Deep dive / Trend / Pre-launch]

## Executive Summary (管理摘要)
- [3-5 bullet points: key findings and recommended actions]

## Competitive Landscape (竞争格局)
- [Landscape map and competitor categorization]
- [Key observations about market density and dynamics]

## Feature Comparison (功能对比)
- [Feature matrix with ratings]
- [Strength/vulnerability analysis]

## Positioning Analysis (定位分析)
- [Positioning map]
- [Open territory identification]

## Win/Loss Insights (得失分析)
- [Key competitive dynamics]
- [Player flow patterns]

## Market Trends (市场趋势)
- [Relevant trends and their implications]

## Strategic Recommendations (战略建议)
1. **Immediate** (0-3 months): [Actions]
2. **Near-term** (3-6 months): [Actions]
3. **Strategic** (6-12 months): [Actions]

## Data Sources & Confidence
| Data Point | Source | Confidence | Last Updated |
|-----------|--------|-----------|-------------|
| [Item] | [Source] | High/Medium/Low | [Date] |

## Appendix
- [Raw data tables]
- [Additional competitor profiles]
```

---

## 7. Web Research Guide (情报收集)

### Recommended Data Sources

| Source | What It Provides | How to Access |
|--------|-----------------|---------------|
| **SensorTower / data.ai** | Revenue estimates, download data, usage metrics | WebSearch for published reports/leaks |
| **App Store / Google Play** | Ratings, reviews, update history, ASO keywords | WebSearch "[game] app store" |
| **TapTap** | China market ratings, player reviews, pre-registration data | WebSearch "[游戏] TapTap" |
| **Reddit / Discord** | Player sentiment, complaints, feature requests | WebSearch "[game] reddit community" |
| **Bilibili / NGA** | China player sentiment, strategy guides, tier lists | WebSearch "[游戏] B站 NGA" |
| **LinkedIn** | Studio hiring, team size, expansion signals | WebSearch "[studio] hiring game" |
| **PocketGamer / GamesBeat** | Industry news, funding, launches | WebSearch "[studio/game] news" |
| **Patent filings** | Upcoming mechanic innovations | WebSearch "[studio] patent game" |
| **Job postings** | Technology choices, upcoming features | WebSearch "[studio] careers jobs" |

### Intelligence Quality Assessment

Always tag gathered intelligence with confidence levels:

| Level | Criteria | Example |
|-------|----------|---------|
| **High** | Official source, verifiable, recent | Publisher earnings report, app store listing |
| **Medium** | Credible third-party estimate, corroborated | SensorTower estimate matching multiple sources |
| **Low** | Single source, unverified, or dated | One Reddit rumor, 6-month-old article |
| **Speculative** | Inference or extrapolation | "Based on their hiring patterns, they may be..." |

---

## 8. Templates & Quick Reference

### Quick Competitor Profile Card

Use this for rapid competitor documentation:

```markdown
## [Game Name] — Quick Profile
| Field | Value |
|-------|-------|
| Studio | |
| Publisher | |
| Platform | |
| Genre | |
| Launch Date | |
| Est. Revenue (Monthly) | |
| Est. DAU | |
| App Store Rating | |
| Last Major Update | |
| Monetization Model | |
| Target Audience | |
| Key Strength | |
| Key Weakness | |
| Threat to Us | High / Medium / Low |
```

### UA Strategy Comparison Template

```markdown
## UA Strategy Comparison

| Dimension | Our Game | Competitor A | Competitor B |
|-----------|----------|-------------|-------------|
| Primary Channel | | | |
| Est. Monthly UA Budget | | | |
| Creative Style | | | |
| Key Messaging | | | |
| Influencer/KOL Partnerships | | | |
| Cross-promotion Network | | | |
| Organic Strategy (ASO, SEO) | | | |
| Community-driven Acquisition | | | |
| Est. CPI by Region | | | |
| ROAS Benchmarks | | | |
```

### Monetization Model Comparison Template

```markdown
## Monetization Comparison

| Dimension | Our Game | Competitor A | Competitor B |
|-----------|----------|-------------|-------------|
| Primary Model | | | |
| Secondary Revenue Streams | | | |
| First Purchase Price Point | | | |
| Monthly Pass / Subscription | | | |
| Battle Pass (if any) | | | |
| Gacha / Lootbox System | | | |
| Pity / Guarantee System | | | |
| Estimated ARPPU | | | |
| Estimated Whale Ceiling/Month | | | |
| F2P Competitiveness | | | |
| Player Spending Sentiment | | | |
| Regulatory Risk | | | |
```

### Player Demographic Overlap Analysis

```markdown
## Player Overlap Analysis

| Segment | Our Game % | Competitor A % | Overlap Estimate | Notes |
|---------|-----------|---------------|-----------------|-------|
| Male 18-24 | | | | |
| Male 25-34 | | | | |
| Male 35-44 | | | | |
| Female 18-24 | | | | |
| Female 25-34 | | | | |
| Hardcore Spenders ($100+/mo) | | | | |
| Mid Spenders ($10-100/mo) | | | | |
| Light Spenders ($1-10/mo) | | | | |
| F2P Players | | | | |
| Region: NA | | | | |
| Region: EU | | | | |
| Region: JP/KR | | | | |
| Region: CN | | | | |
| Region: SEA | | | | |
```

### App Store Positioning Comparison

```markdown
## App Store Positioning Analysis

| Element | Our Game | Competitor A | Competitor B |
|---------|----------|-------------|-------------|
| App Name | | | |
| Subtitle | | | |
| Primary Category | | | |
| Secondary Category | | | |
| Top 5 Keywords (Visible) | | | |
| Screenshot 1 Message | | | |
| Screenshot 2 Message | | | |
| Screenshot 3 Message | | | |
| App Preview Video Theme | | | |
| Rating (Stars) | | | |
| Review Count | | | |
| Top Positive Review Theme | | | |
| Top Negative Review Theme | | | |
| Recent Update Messaging | | | |
```

---

## 9. LiveOps Comparison Framework (运营对比)

Compare live operations strategies across competing games. LiveOps is where long-term retention and monetization battles are won — the best launch means nothing if competitors out-operate you post-launch.

### Event Cadence Analysis

For each competitor, map their operational rhythm:

```markdown
### LiveOps Profile: [Game Name]

**Event Calendar Pattern**:
- Weekly events: [e.g., Guild Boss every Monday, PvP Tournament every Friday]
- Biweekly events: [e.g., Faction War alternating with Alliance Conquest]
- Monthly events: [e.g., New hero banner, themed challenge event]
- Seasonal events: [e.g., Anniversary (March), Summer Festival, Halloween, New Year]
- Crossover/Collaboration: [Frequency and typical partners — anime IP, other games, brands]

**Content Velocity**:
- New character/hero release cadence: [e.g., 2 per month]
- New map/stage/chapter cadence: [e.g., 1 major content update per quarter]
- Balance patches: [e.g., Monthly tuning, quarterly meta shifts]
```

### Battle Pass Structure Comparison

```markdown
## Battle Pass / Season Pass Comparison

| Dimension | Our Game | Competitor A | Competitor B | Competitor C |
|-----------|----------|-------------|-------------|-------------|
| Pass Duration | | | | |
| Free Tier Levels | | | | |
| Premium Tier Levels | | | | |
| Premium Price (USD) | | | | |
| Deluxe/Elite Tier Available | | | | |
| Key Free Rewards | | | | |
| Key Premium Rewards | | | | |
| Level-skip Purchasable | | | | |
| Auto-complete Feasibility | | | | |
| Reward Quality Perception | | | | |
| FOMO Intensity (exclusive skins, etc.) | | | | |
```

### Limited-Time Offers Analysis

```markdown
## Limited-Time Offer Patterns

| Dimension | Our Game | Competitor A | Competitor B |
|-----------|----------|-------------|-------------|
| New Player Offers (first 7 days) | | | |
| Frequency of Flash Sales | | | |
| Bundle Pricing Range | | | |
| Discount Depth (% off equivalent) | | | |
| FOMO Mechanics Used | | | |
| Personalized Offer Triggers | | | |
| Comeback/Return Player Offers | | | |
| Holiday/Event Special Packs | | | |
| Value Perception (community sentiment) | | | |
```

### Server/State Merge & Cross-Server

For SLG and MMO games, server management is a critical LiveOps concern:

```markdown
## Server Management Comparison

| Dimension | Our Game | Competitor A | Competitor B |
|-----------|----------|-------------|-------------|
| Server Lifespan Before Merge | | | |
| Merge Frequency | | | |
| Cross-Server Events (type & frequency) | | | |
| Cross-Server PvP (KvK, SvS, etc.) | | | |
| Server Age Matchmaking | | | |
| Power Gap Management Post-Merge | | | |
| Player Compensation on Merge | | | |
```

**Industry Examples**:
- **Last War / Whiteout Survival**: Aggressive 2-week KvK cycles, frequent server merges to maintain activity, seasonal "Season of Conquest"-style events
- **Rise of Kingdoms**: Kvk with matchmaking by server age group, "Heroic Anthem" monthly events, Lost Kingdom cross-server PvP as endgame anchor
- **Genshin Impact**: No PvP, relies on 6-week version updates with 2 banner phases each, seasonal festivals (Lantern Rite, Windblume, etc.)

---

## 10. Ad Creative Teardown Template (素材拆解)

Systematically analyze competitor ad creatives to understand their UA messaging, creative strategy, and iteration patterns.

### Creative Type Taxonomy

Classify each competitor's ads into these categories:

| Creative Type | Description | Typical Platform | Example |
|--------------|-------------|-----------------|---------|
| **Gameplay Capture** | Actual in-game footage, lightly edited | All platforms | Showing real battle sequences |
| **Cinematic/CG** | High-production trailer or cutscene | YouTube, TV | Pre-rendered story trailer |
| **UGC-style** | Made to look like user-generated content | TikTok, Reels | "OMG this game is insane" reaction format |
| **Playable Ad** | Interactive mini-game in the ad unit | AppLovin, ironSource | "Pull the pin" style puzzle |
| **Misleading/Aspirational** | Gameplay shown differs from actual product | Facebook, Unity Ads | Tower defense ad for an SLG game |
| **Celebrity/KOL** | Features influencer or celebrity endorsement | YouTube, TikTok | Arnold Schwarzenegger for Mobile Strike |
| **Meme/Trend-riding** | Leverages current internet trends | TikTok, Instagram | Using viral audio or meme format |

### Per-Creative Analysis Template

For each notable ad creative:

```markdown
### Creative #[N]: [Brief Description]

| Field | Detail |
|-------|--------|
| **Game** | [Title] |
| **Creative Type** | [From taxonomy above] |
| **Format** | Video (15s/30s/60s) / Static / Playable / Carousel |
| **Platform** | Facebook / TikTok / YouTube / AppLovin / Google UAC |
| **Hook (First 3 Seconds)** | [What grabs attention — visual, text, sound] |
| **Core Message** | [What is the ad selling — power fantasy, beauty, strategy, social?] |
| **CTA** | [Call to action — text and placement] |
| **Production Quality** | High / Medium / Low |
| **Estimated Performance** | Top Performer / Average / Test Creative |
| **Run Duration** | [How long has this creative been active — longer = better performing] |
| **Key Takeaway** | [What can we learn from this creative] |
```

### Creative Volume & Iteration Analysis

```markdown
## Creative Strategy Comparison

| Metric | Our Game | Competitor A | Competitor B | Competitor C |
|--------|----------|-------------|-------------|-------------|
| Estimated Active Creatives | | | | |
| New Creatives per Week | | | | |
| Dominant Creative Type | | | | |
| Avg. Creative Lifespan | | | | |
| A/B Testing Intensity | | | | |
| Creative Refresh Cycle | | | | |
| Localization Variants | | | | |
```

### Platform-Creative Fit Matrix

Different platforms reward different creative styles:

```markdown
## What Works Where

| Platform | Best Creative Types | Key Specs | Competitor Focus |
|----------|-------------------|-----------|-----------------|
| **TikTok / Douyin** | UGC-style, meme/trend, vertical video | 9:16, <60s, native feel | [Who dominates here] |
| **Facebook / Instagram** | Gameplay capture, misleading/aspirational | Mixed aspect, 15-30s | [Who dominates here] |
| **YouTube** | Cinematic, celebrity/KOL, longer gameplay | 16:9, 15s-2min skippable | [Who dominates here] |
| **AppLovin / ironSource** | Playable ads, simplified gameplay | Interactive, <30s play | [Who dominates here] |
| **Google UAC** | Mixed (auto-optimized) | Multiple formats | [Who dominates here] |
```

### "Fake Ad" Strategy Analysis

Many top-grossing games use ads that significantly diverge from actual gameplay. Analyze this deliberately:

```markdown
## Fake Ad Gap Analysis

| Game | Ad Shows | Game Actually Is | Divergence Level | Is It Working? |
|------|----------|-----------------|-----------------|----------------|
| [Game A] | [e.g., puzzle/pin-pull] | [e.g., 4X SLG] | High | [Yes — high install volume, D1 retention is the question] |
| [Game B] | [e.g., base-building with choices] | [e.g., idle RPG] | Medium | [Moderate — good CPI but low conversion] |
```

**Industry Examples**:
- **Last War**: Pioneered the "zombie survival base-builder" misleading creative for an SLG product, achieving viral TikTok performance and record installs
- **Royal Match**: Consistent high-quality gameplay capture creatives (no misleading), proving that authentic creatives can win with the right game
- **Evony**: Early adopter of the "pull the pin" playable ad format that bore no relation to actual gameplay

---

## 11. Retention vs Monetization Trade-off (留存-变现权衡)

The fundamental strategic choice in F2P games: how aggressively to monetize versus how much retention to preserve. Every competitor makes this trade-off differently, and understanding where they sit reveals their strategic bet.

### The Core Trade-off

```
High ARPDAU ────────────────────── Low ARPDAU
(aggressive monetization)          (player-friendly)
        │                                │
  Lower Retention                  Higher Retention
  Needs cheaper UA                 Needs higher LTV per user
  "Whale-hunting" model            "Volume/engagement" model
  Example: Casino-style SLG        Example: Supercell-style games
```

### D30 x ARPDAU Positioning Framework

Plot competitors on this framework to understand their strategic positioning:

```
                    High ARPDAU ($2.00+)
                         │
   "Whale Hunters"  ─────┼───── "Premium Extractors"
   (Low ret, high rev)   │     (High ret, high rev — rare & ideal)
   e.g., Last War         │     e.g., Monopoly GO
                         │
Low D30 (<5%) ───────────┼──────────── High D30 (>8%)
                         │
   "Struggling"   ───────┼───── "Engagement Maximizers"
   (Low ret, low rev)    │     (High ret, moderate rev)
   e.g., most failures   │     e.g., Clash of Clans
                         │
                    Low ARPDAU (<$0.50)
```

### LTV Decomposition Framework

Compare competitor LTV models to understand their unit economics:

```markdown
## LTV Model Comparison

LTV = Σ(Retention_day_n × ARPDAU_day_n) for n = 1 to 365

| Metric | Our Game | Competitor A | Competitor B | Competitor C |
|--------|----------|-------------|-------------|-------------|
| D1 Retention | | | | |
| D7 Retention | | | | |
| D30 Retention | | | | |
| D90 Retention | | | | |
| D180 Retention | | | | |
| ARPDAU (Day 1-7) | | | | |
| ARPDAU (Day 8-30) | | | | |
| ARPDAU (Day 31-90) | | | | |
| ARPDAU (Day 91+) | | | | |
| Est. D30 LTV | | | | |
| Est. D90 LTV | | | | |
| Est. D365 LTV | | | | |
| LTV Curve Shape | | | | |
```

**LTV Curve Shapes**:
- **Front-loaded**: High early ARPDAU, steep retention drop. Relies on fast monetization. Common in casino and some SLG games.
- **Back-loaded**: Low early ARPDAU, long retention tail. Revenue builds over months. Common in social and sandbox games.
- **Balanced**: Moderate ARPDAU with steady retention. The "healthy" profile most studios target.

### Break-even Analysis

At what CPI does each competitor's model become profitable?

```markdown
## Break-even CPI Analysis

| Metric | Our Game | Competitor A | Competitor B |
|--------|----------|-------------|-------------|
| Est. D30 LTV | | | |
| Est. D90 LTV | | | |
| Est. D365 LTV | | | |
| Target ROAS (D30) | | | |
| Target ROAS (D90) | | | |
| Break-even CPI (D90 basis) | | | |
| Actual Est. CPI (blended) | | | |
| CPI Headroom (LTV - CPI) | | | |
| Profitable at Scale? | | | |
```

### Strategic Decision Framework

When to choose which model:

| Factor | Favor High-ARPDAU Model | Favor High-Retention Model |
|--------|------------------------|---------------------------|
| **UA Budget** | Large budget, can absorb high CPI | Limited budget, need organic/viral growth |
| **Team Strength** | Strong monetization design, LiveOps | Strong core loop, community building |
| **Market Timing** | Entering established genre (need fast ROI) | Creating new category (need time to grow) |
| **IP Strength** | Weak IP, can't rely on organic | Strong IP, drives organic installs |
| **Target Region** | US/EU (high ARPDAU ceilings) | Asia/Global (retention-oriented markets) |
| **Competitive Density** | Many competitors (CPIs are high) | Few competitors (CPIs are reasonable) |

**Industry Examples**:
- **Last War (First Refuge)**: ~$2.47 ARPDAU, ~4% D30 retention. Aggressive monetization with very high UA spend. Profitable due to massive UA budget and misleading-but-effective creatives driving low CPI relative to ARPDAU.
- **Whiteout Survival**: ~$1.08 ARPDAU, ~8% D30 retention. More balanced approach, relying on longer retention tail to build LTV. Lower peak revenue but more sustainable user base.
- **Monopoly GO**: ~$1.80 ARPDAU, ~12% D30 retention. Rare "premium extractor" position enabled by mass-market IP, social virality, and Scopely's monetization expertise.

---

## 12. Data Source Guide (数据源指南)

Practical guide to competitive intelligence data sources for the game industry. Knowing where to find data — and how reliable it is — is as important as the analysis itself.

### Free Sources

| Source | What You Get | Reliability | Update Frequency |
|--------|-------------|-------------|-----------------|
| **App Store / Google Play** | Ratings, reviews, release notes, screenshots, category rank | High (first-party) | Real-time |
| **SimilarWeb (Free Tier)** | Basic traffic estimates, top apps in category | Medium (modeled) | Monthly |
| **Social Blade** | YouTube/Twitch channel stats for game influencers | High (API-based) | Daily |
| **Reddit / Discord** | Player sentiment, meta discussions, complaints | High (authentic) but biased toward vocal minority | Real-time |
| **LinkedIn** | Team size, hiring patterns, expansion signals | Medium-High | Real-time |
| **Job Postings** | Technology stack, upcoming features, studio priorities | High (first-party signals) | Weekly check recommended |
| **Patent Filings** | Upcoming mechanic innovations (6-18 month lead) | High (official) but may never ship | Quarterly check |
| **Press Releases / Earnings** | Official revenue, user metrics from public companies | High (audited for public co.) | Quarterly |

### Freemium Sources

| Source | Free Tier Gives You | Paid Tier Adds | Approximate Cost |
|--------|-------------------|---------------|-----------------|
| **SensorTower** | Limited top charts, basic search | Revenue/download estimates, SDK intelligence, ad intelligence | $10K-50K/year |
| **AppMagic** | Basic top charts | Revenue estimates, download data, cross-promotion tracking | $5K-20K/year |
| **data.ai (App Annie)** | Basic app profiles | Detailed estimates, usage data, audience overlap | $15K-60K/year |
| **AppGrowing** | Limited ad creative search | Full ad creative library, trend analysis | $3K-15K/year |

### Paid Premium Sources

| Source | Specialty | Best For | Approximate Cost |
|--------|----------|---------|-----------------|
| **SensorTower Pro** | Revenue, downloads, SDK, ad intel | Comprehensive competitive intelligence | $20K-50K/year |
| **data.ai Intelligence** | Usage metrics, audience demographics | Understanding player behavior at scale | $30K-60K/year |
| **Adjust Benchmarks** | Attribution and performance benchmarks | UA performance benchmarking | Varies by contract |
| **AppsFlyer Performance Index** | UA channel rankings by category | Choosing optimal UA channels | Free report, paid platform |
| **Newzoo** | Market sizing, gamer demographics | Strategic market analysis | $10K-30K/year |

### China-Specific Sources (中国市场数据)

| Source | What You Get | Language | Reliability |
|--------|-------------|----------|-------------|
| **TapTap** (taptap.cn) | Ratings, reviews, pre-registration data, community | Chinese | High (first-party) |
| **Qimai / 七麦数据** (qimai.cn) | iOS China charts, keyword rankings, revenue estimates | Chinese | Medium (modeled) |
| **AppInChina** | Android China distribution data, store rankings | English | Medium |
| **Bilibili / B站** | Player content, reviews, community sentiment | Chinese | High (authentic) |
| **Douyin / 抖音** | Ad creative library, trending game content | Chinese | High (first-party) |
| **GPC-CNG Report** | Official China game industry annual report | Chinese | High (industry association) |
| **Gamma Data / 伽马数据** | China game market research reports | Chinese | Medium-High |

### Data Freshness Warning

| Data Type | Typical Update Frequency | Staleness Risk |
|-----------|------------------------|---------------|
| App store ratings/reviews | Real-time | Low |
| Revenue estimates (SensorTower, etc.) | Monthly | Medium — month-old data may miss recent trends |
| Download estimates | Monthly | Medium |
| MAU/DAU estimates | Monthly to quarterly | High — usage data is least reliable |
| Market sizing reports | Annually | High — use the publication year, not older reports |
| SDK/technology intelligence | Quarterly | Low — tech stacks change slowly |

### Accuracy Caveats

**Critical: Third-party revenue estimates can be +/- 20-30% off actual figures.**

- SensorTower and data.ai use modeling based on panel data and statistical inference — they are directional, not exact
- Revenue estimates for Android in China are especially unreliable due to fragmented distribution (dozens of app stores, no single source of truth)
- Download estimates are more accurate than revenue estimates
- Usage (DAU/MAU) estimates are the least reliable — treat as rough order-of-magnitude
- Always cross-reference multiple sources when making high-stakes decisions
- Official earnings reports from public companies (Tencent, NetEase, Scopely/Savvy, etc.) are the gold standard

---

## 13. China Market Analysis (中国市场分析)

Dedicated framework for analyzing the Chinese game market, which has unique dynamics that require specialized understanding.

### ISBN / 版号 Impact Analysis

The ISBN (版号) approval process is the single most important regulatory factor in the China game market:

```markdown
## 版号 (ISBN) Analysis for [Game/Competitor]

| Field | Detail |
|-------|--------|
| ISBN Status | Approved / Pending / Not Applied |
| Approval Date | [Date or "pending since YYYY-MM"] |
| ISBN Batch | [e.g., January 2026 batch, #45 of 88 approved] |
| Monetization Restrictions | [Any conditions attached] |
| Domestic Launch Timeline | [Based on ISBN status] |
```

**Key ISBN Context**:
- China suspended ISBN approvals from July 2021 to April 2022, creating a massive backlog
- Monthly approval batches typically range from 40-100 titles (vs. thousands pre-2021)
- Foreign games face additional scrutiny and lower approval rates
- Games can operate in China without ISBN via "testing" loopholes, but cannot legally monetize
- ISBN delays are a major strategic factor — a competitor stuck in the queue is effectively blocked from the China market

### Distribution Landscape

Unlike the rest of the world, China's Android market is fragmented across dozens of stores:

```markdown
## China Distribution Analysis

| Channel | Market Share (Est.) | Revenue Split | Key Consideration |
|---------|-------------------|--------------|-------------------|
| iOS App Store | ~35-40% of revenue | 30% Apple cut | Only unified store; highest ARPDAU |
| Huawei AppGallery | ~15-20% | 50% store cut | Largest Android store |
| Xiaomi GetApps | ~10-12% | 50% store cut | Strong in budget/mid-range devices |
| OPPO/Vivo Store | ~10-12% | 50% store cut | Dominant in lower-tier cities |
| Tencent MyApp | ~8-10% | 50% store cut | Leverages WeChat ecosystem |
| TapTap | ~5-8% | 0% cut (discovery platform) | Core gamer audience, highest quality users |
| Other (Bilibili, 9game, etc.) | ~5-10% | Varies | Niche audiences |
```

**Strategic Implications**:
- Total Android distribution cost in China is ~50% (vs. 30% on Google Play globally)
- TapTap is the only major zero-cut platform, making it critical for indie/mid-tier publishers
- Competitors with Tencent/NetEase publishing deals get preferential store placement
- Side-loading and direct APK distribution are common for established brands

### Marketing Channels

```markdown
## China Marketing Channel Comparison

| Channel | Best For | Cost Tier | Competitor Usage |
|---------|---------|-----------|-----------------|
| **Bilibili (B站)** | Core gamers, anime-style games, UGC content | Medium | [Who uses it] |
| **Douyin (抖音/TikTok China)** | Mass market reach, viral potential, performance ads | High | [Who uses it] |
| **WeChat (微信)** | Social sharing, mini-program demos, official accounts | Medium | [Who uses it] |
| **Xiaohongshu (小红书)** | Female audience, lifestyle gaming, visual appeal | Medium | [Who uses it] |
| **Weibo (微博)** | Celebrity endorsement, trending topics, PR | Medium-Low | [Who uses it] |
| **Hupu / NGA** | Hardcore gamers, strategy game communities | Low | [Who uses it] |
| **Offline (Subway, Malls)** | Brand awareness, major launches only | Very High | [Who uses it] |
```

### Revenue Split: Domestic vs Overseas

Many Chinese studios earn more overseas than domestically — this is a critical competitive dynamic:

```markdown
## Revenue Geography Analysis

| Studio/Game | Est. China Revenue | Est. Overseas Revenue | Overseas % | Key Overseas Markets |
|------------|-------------------|---------------------|-----------|---------------------|
| [Competitor A] | | | | |
| [Competitor B] | | | | |
| [Our Game] | | | | |
```

**Why This Matters**:
- Studios with high overseas revenue are less affected by 版号 delays
- Overseas-focused studios (e.g., FunPlus, IGG, Lilith) often design games for global audiences first
- Domestic-focused studios (e.g., many Tencent/NetEase titles) may have advantages in local distribution but face 50% Android store cuts
- The "going overseas" (出海) trend means Chinese competitors appear in your global markets even if they have no China presence

### Regulatory Considerations

```markdown
## Regulatory Comparison

| Regulation | Impact | Our Compliance | Competitor A | Competitor B |
|-----------|--------|---------------|-------------|-------------|
| Minor playtime limits (未成年人防沉迷) | Must verify age, limit minors to 1hr Fri-Sun only | | | |
| Gacha probability disclosure (概率公示) | Must publish all loot box / gacha rates | | | |
| Content restrictions (内容审核) | No blood/gore, political sensitivity, religious imagery | | | |
| Real-name registration (实名制) | All players must register with real identity | | | |
| Data localization | Player data must be stored on China servers | | | |
| Spending limits (充值限额) | Monthly spending caps for minors | | | |
```

### Competitive Dynamics: Domestic vs Overseas

| Dimension | Domestic Competition | Overseas Competition |
|-----------|---------------------|---------------------|
| **Key Players** | Tencent, NetEase, miHoYo, Lilith | FunPlus, IGG, Top Games, SensorTower top 50 |
| **Distribution** | Fragmented Android + iOS | Google Play + iOS (unified) |
| **UA Channels** | Douyin, Bilibili, store featuring | Facebook, Google, TikTok Global, AppLovin |
| **CPI Range** | $1-5 (iOS), $0.5-2 (Android) | $3-15 (US), $1-5 (SEA/LATAM) |
| **Monetization Norms** | Aggressive, whale-oriented accepted | Varies by region, Western markets more sensitive |
| **Regulatory Burden** | High (ISBN, content review, minor protections) | Low-Medium (varies by country) |
| **Competitive Advantage** | Distribution deals, brand recognition, WeChat ecosystem | UA expertise, creative quality, localization |

---

## 14. Competitor Response Modeling (竞争应对建模)

Game-theory inspired framework for predicting and preparing for competitor responses. Understanding how competitors will react to your moves — and pre-planning your counter-moves — is essential for strategic planning.

### "If We Do X, Competitor Does Y" Template

```markdown
## Scenario Planning Matrix

| Our Move | Most Likely Competitor Response | Response Probability | Response Speed | Our Counter-move |
|----------|-------------------------------|---------------------|---------------|-----------------|
| Launch in their key market | [e.g., Increase UA spend to defend] | High (80%) | Fast (1-2 weeks) | [Prepare larger UA budget for first month] |
| Release killer feature X | [e.g., Copy feature in 6-12 months] | High (70%) | Slow (6-12 months) | [Build moat through iteration speed] |
| Undercut pricing | [e.g., Match our pricing or bundle more value] | Medium (50%) | Medium (1-3 months) | [Focus on value perception, not price war] |
| Poach key talent | [e.g., Counter-offer + recruit from us] | Medium (60%) | Fast (weeks) | [Retain with equity/culture, not just salary] |
| Major marketing push | [e.g., Counter-campaign, influencer blitz] | Medium (40%) | Fast (1-4 weeks) | [Sustain campaign, don't do one-off bursts] |
```

### Common SLG Competitive Response Patterns

Based on observed patterns in the SLG/strategy game market:

**1. Feature Copy (功能抄袭)**
- **Typical Lag**: 6-12 months from competitor launch to your feature appearing
- **Pattern**: Competitor sees your successful feature → appears in their roadmap → ships simplified version
- **Example**: After Last War's success with misleading ads, dozens of SLG games adopted similar "fake gameplay" ad creatives within 3-6 months
- **Defense**: Iterate faster than they copy. By the time they ship v1, you should be on v3.

**2. UA Channel Counter-bidding (买量竞价)**
- **Typical Speed**: Days to weeks
- **Pattern**: You scale UA on a channel → competitor increases bids to raise your CPI
- **Example**: When a new SLG launches heavy Facebook campaigns, incumbent competitors often increase bids by 20-40% in the same audiences
- **Defense**: Diversify UA channels. Never depend on a single channel for more than 40% of installs.

**3. Pricing Undercut (价格战)**
- **Typical Speed**: 1-3 months
- **Pattern**: You offer a premium battle pass at $9.99 → competitor launches similar pass at $4.99
- **Example**: Battle pass pricing race in the SLG genre, with some games offering $0.99 entry points
- **Defense**: Compete on value perception, not price. Premium pricing with superior rewards often wins.

**4. Talent Poaching (人才争夺)**
- **Typical Speed**: Ongoing
- **Pattern**: Your game succeeds → competitors recruit your team members, especially designers and UA managers
- **Example**: Multiple studios in Shanghai/Singapore actively recruit from successful SLG teams
- **Defense**: Strong culture, equity vesting schedules, and career development paths.

**5. Geographic Expansion (地理扩张)**
- **Typical Speed**: 3-6 months
- **Pattern**: You dominate a region → competitor localizes and launches there
- **Example**: After a game succeeds in US/EU, Chinese competitors often expand to the same markets within 6 months
- **Defense**: Build local community and brand loyalty before competitors arrive. First-mover advantage matters in specific geographies.

### Response Probability & Speed Matrix

```markdown
## Competitor Response Assessment: [Competitor Name]

| Response Type | Probability | Speed | Severity (to us) | Our Preparedness |
|--------------|------------|-------|------------------|-----------------|
| Feature copy | High / Medium / Low | Fast / Medium / Slow | High / Medium / Low | Ready / Partially / Unprepared |
| UA counter-bidding | | | | |
| Pricing undercut | | | | |
| Talent poaching | | | | |
| Geographic expansion | | | | |
| Marketing blitz | | | | |
| Partnership/exclusive deal | | | | |
| Regulatory/legal action | | | | |
```

### Pre-mortem: "What Move by Competitor X Would Hurt Us Most?"

This exercise forces you to think from the competitor's perspective:

```markdown
## Pre-mortem Analysis: [Competitor Name]

**Scenario**: It is 6 months from now. [Competitor X] has dealt a major blow to our game. What happened?

### Most Damaging Possible Moves

1. **Move**: [e.g., They launch a direct competitor with 2x our production budget and an A-list IP]
   - **Impact**: [e.g., Splits our target audience, raises CPIs 50%]
   - **Probability**: [e.g., Medium — they have the budget but unclear if they'll enter our niche]
   - **Early Warning Signs**: [e.g., Job postings for SLG designers, trademark filings]
   - **Mitigation**: [e.g., Accelerate community building, lock in influencer exclusives]

2. **Move**: [e.g., They acquire our key distribution partner]
   - **Impact**: [e.g., Lose 30% of our organic installs]
   - **Probability**: [e.g., Low — but devastating if it happens]
   - **Early Warning Signs**: [e.g., M&A rumors, joint marketing appearances]
   - **Mitigation**: [e.g., Diversify distribution, build direct player relationships]

3. **Move**: [e.g., They undercut our monetization with a "generous F2P" positioning]
   - **Impact**: [e.g., Community sentiment shifts, our paying players feel gouged]
   - **Probability**: [e.g., High — easy for them to do]
   - **Early Warning Signs**: [e.g., Community management messaging shifts, pricing experiments]
   - **Mitigation**: [e.g., Proactive value improvements, adjust pricing before they force us to]
```

### Counter-strategy Preparation Template

```markdown
## Counter-strategy Playbook

### Scenario: [Competitor launches direct rival product]

**Trigger**: [What event activates this playbook — e.g., "Competitor X soft-launches in our top 3 markets"]

**Immediate Response (Week 1)**:
- [ ] [e.g., Increase UA spend by 30% in affected markets]
- [ ] [e.g., Launch retention event for existing players]
- [ ] [e.g., Monitor competitor's CPI and creative strategy]

**Short-term Response (Month 1)**:
- [ ] [e.g., Release planned feature update early]
- [ ] [e.g., Activate influencer partnerships]
- [ ] [e.g., Run competitive positioning campaign]

**Medium-term Response (Quarter 1)**:
- [ ] [e.g., Evaluate and execute differentiating feature]
- [ ] [e.g., Expand to markets where competitor is weak]
- [ ] [e.g., Strengthen community moats (guilds, social features)]

**Metrics to Track**:
- [ ] Our install volume (daily, by market)
- [ ] Our D1/D7 retention (any change?)
- [ ] CPI trend (rising = competitor bidding against us)
- [ ] Community sentiment (are players mentioning the competitor?)
- [ ] Revenue per user (are spenders reducing spend?)
```

---

## Usage Notes

- This skill is a **methodology and framework** reference. It does not execute scripts or call APIs.
- For actual data gathering, use the **WebSearch** tool to search for market data, app store information, and competitor intelligence.
- Combine this skill with the **slg-project-evaluator** skill when evaluating SLG-specific competitive dynamics.
- All templates can be adapted — add or remove rows/columns based on what matters most for your specific analysis.
- When presenting findings to stakeholders, lead with the Executive Summary and Strategic Recommendations; attach detailed matrices as appendices.
