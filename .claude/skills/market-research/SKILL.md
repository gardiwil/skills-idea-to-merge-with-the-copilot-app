---
name: market-research
description: Eight consultant-grade strategy and market research frameworks - complete market study, competitive analysis, idea validation, profitability, go-to-market, commercial due diligence, opportunity identification and radical differentiation. Use when Will asks for market research, competitor analysis, a GTM plan, a viability check on an idea, unit economics, due diligence on a company or partner, where the next opportunity is, or how to build a moat. Defaults to NuHome UK context (volumetric modular housing, UK affordable housing buyers) unless told otherwise.
---

# Market Research & Strategy Frameworks

## Default context (apply unless the user says otherwise)

- **Company:** NuHome UK - volumetric modular (Category 1 MMC) housing delivery.
- **Buyers:** Housing Associations, Registered Providers, local authority / council housing and regeneration teams.
- **Market:** United Kingdom, primarily England. Funding via Homes England Affordable Homes Programme, s106 affordable delivery, council HRA budgets.
- **Live project:** Wroughton.
- **Reader:** the MD. Direct, detailed, no padding, no excessive caveats.

## How to run this skill

1. Pick the framework (below) that matches the request. If the request spans several, run them in order and say which you used.
2. Fill the `[PLACEHOLDERS]` from the conversation. Ask once, in a single message, only for inputs you genuinely cannot infer.
3. Research before asserting. Use web search for current figures (Homes England allocations, RP development pipelines, competitor status, insolvencies, BOPAS/NHBC changes, Building Safety Act gateways). Cite sources and date them. Label every number as **sourced**, **estimated** (show the working) or **assumption**.
4. Be critical. Name red flags plainly. No artificial optimism, no "on the other hand" padding on a bad idea.
5. End every output with: **the single most important thing to resolve before moving forward.**

## Sector truths to check every analysis against

- Volumetric modular in the UK has a track record of high-profile failures (Ilke Homes, L&G Modular, House by Urban Splash, TopHat pause). Buyers remember. Any plan must answer "why won't you go the same way?"
- Factory economics depend on continuous throughput; pipeline gaps destroy margin. Treat order-book visibility as the core risk.
- RP/council procurement runs through frameworks (e.g. LHC, Procure Partnerships, Fusion21, Pagabo). Being off-framework slows or blocks sales.
- Warranty, BOPAS, mortgageability, insurability and lender acceptance are gating, not nice-to-haves.
- Buyer decision cycles are long (board approval, funding windows, planning). Model cash accordingly.

---

## 1. Complete Market Study

Act as a McKinsey-type strategic consulting firm and conduct a complete market study on **[INDUSTRY]** in **[COUNTRY/REGION]** focused on **[TARGET SEGMENT]**, including:
- Executive summary
- Estimated TAM / SAM / SOM and CAGR (show the working)
- Key trends
- Market segmentation
- Analysis of the top 5 competitors (market share, value proposition, advantages)
- Porter's Five Forces
- Barriers to entry
- Risks
- Strategic opportunities and actionable recommendations prioritised by impact vs difficulty

Use clear structure, coherent estimated data, tables where they add clarity, and avoid generalities.

## 2. Deep Competitive Analysis

Act as a senior strategy consultant and conduct an exhaustive competitive analysis of the **[PRODUCT/INDUSTRY]** market in **[COUNTRY]**, including:
- Competitive map (price vs value)
- Competitor comparison table (business model, pricing, segment, differential advantage, weaknesses)
- Real vs perceived differentiation
- Growth strategies
- Evaluation of structural advantages (moat)
- Underserved strategic spaces
- Recommended strategy to enter and gain market share

Avoid generalities and prioritise actionable conclusions. For NuHome, include traditional build and panelised/Category 2 MMC as competitors, not just volumetric peers.

## 3. Business Idea Validation

Act as a venture-building consultant and evaluate the viability of this idea: **[DETAILED DESCRIPTION]**, analysing:
- The real problem (and who pays to have it solved)
- Potential market size
- Demand validation (evidence, not opinion)
- Direct and indirect competition
- Sustainable competitive advantage
- Business model
- Estimated unit economics
- Key risks
- Justified probability of success

End with a clear recommendation - **invest, pivot or discard** - based on structured reasoning and without artificial optimism.

## 4. Profitability Analysis

Act as a strategic financial consultant and analyse the profitability of the business **[MODEL DESCRIPTION]**, detailing:
- Revenue structure
- Fixed and variable costs
- Estimated gross margin
- CAC, LTV, payback period
- Break-even point (for NuHome: units/year and factory utilisation %)
- Sensitivity analysis for a 20% revenue drop (and, for NuHome, a 6-month pipeline gap)
- Model scalability
- Clear financial conclusion

Use realistic, coherent estimates. No vague answers.

## 5. Go-To-Market Strategy

Act as an expert go-to-market consultant and design a market entry strategy for **[PRODUCT]** in **[COUNTRY/SEGMENT]**, defining:
- Priority segment
- Specific value proposition
- Positioning
- Pricing strategy
- Acquisition channels (for NuHome: frameworks, direct RP/council relationships, developer s106 partners, consultants and employer's agents)
- Strategic partnerships
- Brand strategy
- 90-day launch plan
- Key KPIs
- Critical risks

Deliver an actionable, executable plan without generic phrases. Name target organisations where possible.

## 6. Commercial Due Diligence

Act as a due diligence consultant for an investment fund and evaluate the company **[COMPANY]** in the **[SECTOR]** sector, analysing:
- Market quality
- Real competitive advantage
- Client concentration
- Supplier dependency
- Regulatory risks
- Scalability
- Margin sustainability
- Critical red flags
- Strategic value

End with a clear recommendation - **buy, negotiate or discard** - based on rigorous, critical analysis. Use this both on third parties (partners, suppliers, acquisition targets) and on NuHome itself as an investor would see it.

## 7. Opportunity Identification

> Note: the source post repeated the due-diligence prompt here by mistake. This is the intended framework.

Act as a strategy consultant hunting for growth and identify the highest-value opportunities for **[COMPANY]** in **[MARKET/REGION]**, analysing:
- Unmet or underserved demand (by buyer type, geography, tenure, unit type)
- Policy and funding shifts creating new demand (e.g. grant programmes, temporary accommodation pressure, regeneration schemes, estate renewal)
- Specific target organisations with live or imminent need, and why now
- Adjacent products or services that reuse existing capability
- Size, accessibility and time-to-revenue of each opportunity
- What would have to be true for each to work

Rank opportunities in a table (value, probability, time-to-revenue, capability fit) and end with the top 3 to pursue and the ones to ignore.

## 8. Radical Differentiation Strategy

Act as a disruptive strategy consultant and design a strategy to create a competitive advantage that is hard to replicate in the **[INDUSTRY]** market, identifying:
- Structural weaknesses of the current market
- Unmet customer needs
- Disruptive value proposition
- Alternative business model
- Defensive strategy (moat)
- Phased execution plan
- Risks with mitigation
- Expected 3-year outcome

Avoid incrementalism and ensure defensible strategic coherence.

---

## Output format

- Lead with a 5-line executive summary and the verdict.
- Tables for comparisons, numbers and rankings.
- Every figure labelled sourced / estimated / assumption.
- A "What you're not seeing" section: blind spots, uncomfortable risks, things the plan depends on that haven't been tested.
- Close with the single most important thing to resolve before moving forward.
