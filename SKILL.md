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

## Usage Notes

- This skill is a **methodology and framework** reference. It does not execute scripts or call APIs.
- For actual data gathering, use the **WebSearch** tool to search for market data, app store information, and competitor intelligence.
- Combine this skill with the **slg-project-evaluator** skill when evaluating SLG-specific competitive dynamics.
- All templates can be adapted — add or remove rows/columns based on what matters most for your specific analysis.
- When presenting findings to stakeholders, lead with the Executive Summary and Strategic Recommendations; attach detailed matrices as appendices.
