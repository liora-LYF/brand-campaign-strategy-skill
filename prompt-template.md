# Prompt Templates

Reusable prompt patterns for different campaign types. Copy the relevant template, fill in the `{{placeholders}}`, and use with the skill.

---

## 1. Full Campaign Strategy (General)

```text
Use brand-campaign-strategy-skill to create a complete brand marketing Campaign Strategy HTML report.

Brand background: {{category, positioning, stage, price tier, current perception}}
Market information: {{industry trends, competitor moves, social signals, cultural context}}
Target audience: {{priority segments, needs, behaviors, decision barriers, media habits}}
Brand diagnosis: {{current brand problem, growth constraint, perception gap}}
Communication goal: {{awareness, consideration, preference, conversion, retention}}
Product or offer: {{product info, proof points, pricing, availability, launch timing}}
Campaign type: {{momentum/launch/upgrade/seasonal/co-branding/community/repair/performance}}
Budget level: {{specific amount or tier}}
Campaign period: {{timing, launch window, key milestones, seasonality}}
Channel constraints: {{available/forbidden channels, owned/paid/earned resources}}
Must-say messages: {{mandatory claims, compliance, legal boundaries}}
Existing assets: {{VI, spokesperson, creators, CRM, landing pages}}
KPI requirements: {{business, brand, media, conversion metrics}}
Special constraints: {{reputation repair, platform sentiment, regulatory}}
Target platforms: {{priority platforms}}

Please produce:
1. A consulting-grade strategy report with the full 14-layer campaign operating system.
2. A top creative agency-level campaign idea system (5 options + 1 recommendation).
3. A channel, growth, execution, and KPI plan with platform-specific detail.
4. A Decision System with recommended path, not-recommended paths, and decision reasons.
5. A complete polished dark-mode SaaS dashboard HTML report with embedded CSS that opens locally.

If information is missing, make reasonable assumptions, label them clearly, and list validation needs.
```

---

## 2. 借势营销 (Momentum/Tie-in Marketing)

```text
Use brand-campaign-strategy-skill to create a momentum marketing campaign for {{brand}} riding on {{cultural_event}}.

Context:
- Brand: {{brand_name}}, {{category}}, current perception: {{current_perception}}
- Cultural Event: {{event_name, date, cultural significance}}
- Why this event matters to our audience: {{cultural_relevance}}
- Brand's legitimate connection to the event: {{brand_event_connection}}
- What we CANNOT do: {{red_lines, e.g., no official sponsorship claims, no athlete imagery without rights}}

Core objectives:
1. {{primary_objective}}
2. {{secondary_objective}}
3. {{tertiary_objective}}

Budget: {{amount}}
Period: {{start_date}} to {{end_date}}
Key platforms: {{priority_platforms}}

Special attention:
- Distinguish between "clever association" and "forced piggybacking (硬蹭)"
- Define what the brand adds to the event conversation, not just what it borrows
- Plan for rapid response to event moments (wins, losses, surprises)
```

---

## 3. Xiaohongshu Reputation Repair Campaign

```text
Use brand-campaign-strategy-skill to create a Xiaohongshu reputation repair campaign for {{brand}}.

Current Xiaohongshu landscape:
- Search page 1 content ratio (estimated): {{positive%}} / {{neutral%}} / {{negative%}}
- Top 3 negative themes: {{theme_1}}, {{theme_2}}, {{theme_3}}
- Root causes of negative sentiment: {{root_causes}}
- What the brand has actually improved: {{real_improvements}}

Campaign objectives:
1. Shift search-page content ratio to {{target_positive%}} positive
2. Generate {{target_ugc_count}}+ authentic positive UGC posts
3. Dilute negative content without deleting or confronting it

Budget: {{amount}}
Period: {{start_date}} to {{end_date}}

Key strategy notes:
- KOC matrix strategy > KOL single-point approach for search durability
- Content must feel authentic — imperfections increase trust
- Brand should NOT respond directly to negative posts unless there's a genuine service failure to address
- Target long-tail search keywords users actually search, not just the brand name
```

---

## 4. 新品上市 (Product Launch)

```text
Use brand-campaign-strategy-skill to create a product launch campaign for {{product_name}}.

Product information:
- Name: {{product_name}}
- Category: {{category}}
- Key differentiation: {{differentiation}}
- Proof points: {{proof_point_1}}, {{proof_point_2}}, {{proof_point_3}}
- Price point: {{price}}
- Launch date: {{launch_date}}
- Availability: {{channels, regions, platforms}}

Target audience: {{primary_segment}}
Market context: {{competitive_landscape}}
Communication goal: {{awareness_to_trial or trial_to_advocacy}}

Budget: {{amount}}
Key platforms: {{priority_platforms}}

Strategy emphasis:
- Product truth is the hero — demo > claim, experience > explanation
- Trial mechanism design is critical (sample, first-time offer, experience event)
- Early adopter → advocate pipeline should be designed, not assumed
```

---

## 5. 品牌升级 (Brand Upgrade/Repositioning)

```text
Use brand-campaign-strategy-skill to create a brand upgrade campaign for {{brand}}.

Current state:
- Current perception: {{current_perception}}
- Desired perception: {{desired_perception}}
- Why the change: {{reason_for_upgrade}}
- Evidence of change: {{what_has_actually_changed}}

Key challenge: {{perception_gap_to_close}}

Target audience:
- Retained audience: {{existing_users_we_want_to_bring_along}}
- New audience: {{new_segments_we_want_to_attract}}

Budget: {{amount}}
Period: {{start_date}} to {{end_date}}

Strategy notes:
- Brand upgrade must SHOW the change, not ANNOUNCE it
- Existing loyal users must feel upgraded, not abandoned
- New visual identity, tone, or experience must be consistently applied across all touchpoints
- Competitor context: who are we differentiating FROM, and who are we aspiring TOWARD?
```

---

## 6. Quick-Start (Minimal Input)

When the user provides minimal information, use this to extract what's needed:

```text
To create your campaign strategy, I need at minimum:

Essential (please provide):
1. Brand name and what you do
2. What this campaign needs to achieve
3. Budget level (rough is fine)
4. When does it need to happen?

Helpful (if you have it):
5. Who are we talking to?
6. What's the current challenge or problem?
7. Any channels or platforms that are must-use or can't-use?
8. Any existing assets or campaigns to build on?

I'll make reasonable assumptions for anything else and clearly label what needs validation.
```
