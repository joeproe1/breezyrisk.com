---
layout: post
published: true
title: "Scoring AI Liability Risk Across 607 Companies"
description: "A scoring prototype built from 27 public data sources measures AI liability exposure across 607 US-listed companies in 15 industries. Methodology and industry-level findings."
date: 2026-12-02
author: Joerg Proeve
category: "AI & Emerging Risks"
tags: [ai-liability]
read_time: "8 min read"
permalink: /insights/ai-liability-risk-score/
image: /assets/images/Blog-AI-Liability-Risk-Score.webp
image_alt: "AI liability risk scoring across 607 US-listed companies"
---

Over the past few months, I've been working through a single question from different angles: can AI liability risk be measured from public data? The evidence seemed to exist in SEC filings, court records, enforcement databases, state legislative data. The question was whether assembling those signals into a scoring framework would actually differentiate companies on the dimension that matters for underwriting -- AI exposure relative to governance.

I built a prototype to find out. It covers 607 US-listed companies across 15 industries, draws on 27 public data sources, and scores each company on five dimensions of AI liability exposure.

One design choice matters more than the rest. The model measures companies that *deploy* AI in consequential decisions -- lending, underwriting, prior authorization, hiring -- not companies that build foundation models or AI tools. A managed care company using AI to adjudicate coverage requests faces different liability dynamics than the vendor that sold the tool. The managed care company's exposure comes from the regulatory environment around coverage denial decisions and whether governance of AI-assisted decision-making exists at all.

Individual company scorecards are at [score.breezyrisk.com](https://score.breezyrisk.com).

## What the score measures

Five dimensions, chosen because each represents a distinct axis of liability exposure that an underwriter would evaluate separately.

<div style="margin: 24px 0; display: flex; flex-direction: column; gap: 12px;">
<div style="display: flex; align-items: flex-start; gap: 16px; padding: 16px 20px; background: rgba(0,212,170,0.05); border-left: 4px solid #00D4AA; border-radius: 0 8px 8px 0;">
<div style="font-size: 22px; font-weight: 700; color: #00D4AA; min-width: 28px;">1</div>
<div>
<div style="font-size: 15px; font-weight: 600; color: #0A2540; margin-bottom: 4px;">Decision Impact</div>
<div style="font-size: 14px; color: #6B7B8D; line-height: 1.5;">How consequential are AI-assisted decisions at this company? Inputs: industry and sub-industry classification, company scale, AI deployment type, FDA-cleared AI devices, patent portfolios.</div>
</div>
</div>
<div style="display: flex; align-items: flex-start; gap: 16px; padding: 16px 20px; background: rgba(0,212,170,0.05); border-left: 4px solid #00D4AA; border-radius: 0 8px 8px 0;">
<div style="font-size: 22px; font-weight: 700; color: #00D4AA; min-width: 28px;">2</div>
<div>
<div style="font-size: 15px; font-weight: 600; color: #0A2540; margin-bottom: 4px;">Regulatory Surface</div>
<div style="font-size: 14px; color: #6B7B8D; line-height: 1.5;">How much regulatory scrutiny does this company face for its AI use? Inputs: state AI legislation, federal and state enforcement history, sub-industry regulatory heat, FINRA and NAIC compliance signals.</div>
</div>
</div>
<div style="display: flex; align-items: flex-start; gap: 16px; padding: 16px 20px; background: rgba(0,212,170,0.05); border-left: 4px solid #00D4AA; border-radius: 0 8px 8px 0;">
<div style="font-size: 22px; font-weight: 700; color: #00D4AA; min-width: 28px;">3</div>
<div>
<div style="font-size: 15px; font-weight: 600; color: #0A2540; margin-bottom: 4px;">Governance Gap</div>
<div style="font-size: 14px; color: #6B7B8D; line-height: 1.5;">How adequate is governance relative to exposure? Inputs: board oversight, committee structures, 10-K governance language, AI principles pages -- all measured against the company's Decision Impact score.</div>
</div>
</div>
<div style="display: flex; align-items: flex-start; gap: 16px; padding: 16px 20px; background: rgba(0,212,170,0.05); border-left: 4px solid #00D4AA; border-radius: 0 8px 8px 0;">
<div style="font-size: 22px; font-weight: 700; color: #00D4AA; min-width: 28px;">4</div>
<div>
<div style="font-size: 14px; font-weight: 600; color: #0A2540; margin-bottom: 4px;">Loss History</div>
<div style="font-size: 14px; color: #6B7B8D; line-height: 1.5;">What does the documented record show? Inputs: AI-related litigation, enforcement actions, FDA adverse events, CFPB consumer complaints, incident databases, EEOC cases, news-based detection.</div>
</div>
</div>
<div style="display: flex; align-items: flex-start; gap: 16px; padding: 16px 20px; background: rgba(0,212,170,0.05); border-left: 4px solid #00D4AA; border-radius: 0 8px 8px 0;">
<div style="font-size: 22px; font-weight: 700; color: #00D4AA; min-width: 28px;">5</div>
<div>
<div style="font-size: 15px; font-weight: 600; color: #0A2540; margin-bottom: 4px;">Disclosure Posture</div>
<div style="font-size: 14px; color: #6B7B8D; line-height: 1.5;">How transparent is the company about AI risks in SEC filings? Inputs: 10-K AI risk mentions, disclosure specificity, risk paragraph density, 8-K earnings AI discussion -- all measured against the company's Decision Impact score.</div>
</div>
</div>
</div>

**Decision Impact** carries the most weight in the composite. The logic: a managed care company using AI to deny prior authorization requests creates structurally different liability than a retailer using AI for inventory planning, regardless of how sophisticated either company's AI is. The nature of the decision determines the ceiling for how consequential a failure can be.

**Governance Gap** is the design choice that makes the model useful. It measures governance *relative to* exposure. A retailer with no AI governance program and low AI exposure scores low on this dimension -- there's nothing to govern. A hospital system with no AI governance program deploying AI in clinical decisions scores high. The gap between what a company is doing with AI and how it governs those decisions is the signal.

**Disclosure Posture** uses the same relative logic. Thin AI risk disclosure in a 10-K only produces a high score if the company has significant AI exposure. A company with minimal AI deployment and minimal disclosure isn't hiding anything.

## How it works

The 27 data sources fall into five categories.

**SEC filings.** 10-K annual reports for AI risk disclosure language and governance mentions. DEF 14A proxy statements for board-level AI oversight, committee structures, director AI expertise, compensation linked to AI metrics, and vendor risk oversight. 8-K earnings releases for quarterly AI discussion patterns.

**Court and litigation records.** Federal court dockets via RECAP, curated AI-related litigation matched by defendant and fact pattern (not by case caption -- most AI-adjacent cases are filed under ERISA, ECOA, or state insurance codes, not labeled as "AI lawsuits"), and incident database reports.

**Enforcement and regulatory databases.** A curated library of federal and state enforcement actions across 12+ agency types: DOJ, CFPB, SEC, OCC, CFTC, FTC, HHS OCR, state attorneys general, state insurance commissioners, OSHA, and others. EEOC algorithmic discrimination cases. NAIC AI bulletin compliance for insurers. FINRA BrokerCheck disclosures for broker-dealers. Federal rulemaking participation via Regulations.gov.

**Industry-specific sources.** FDA AI/ML cleared device registry and MAUDE adverse event database for medical device manufacturers. CMS provider quality data (facility-level star ratings, fines, deficiency counts) and HHS OIG exclusion records for hospital operators. CFPB consumer complaint data for financial services companies.

**Public intelligence.** USPTO AI patent portfolios. Company website probes for AI governance pages, content-validated -- the response body must contain governance-related keywords, not just return an HTTP 200. News incident detection with dual-filter relevance scoring (articles must match both AI-related terms and harm-related terms). State AI legislative tracking across all 50 states.

Each signal is normalized to a common scale before entering the scoring engine. Fixed normalization anchors, computed from a 492-company baseline, prevent score drift as companies are added. The same raw signal produces the same normalized value regardless of how large the universe grows.

Five risk tiers:

<div style="margin: 24px 0; overflow-x: auto;">
<table style="width: 100%; border-collapse: collapse; font-size: 14px;">
<thead>
<tr style="border-bottom: 2px solid #0A2540;">
<th style="text-align: left; padding: 10px 12px; color: #0A2540; font-weight: 600;">Tier</th>
<th style="text-align: left; padding: 10px 12px; color: #0A2540; font-weight: 600;">Score Range</th>
<th style="text-align: left; padding: 10px 12px; color: #0A2540; font-weight: 600;">Interpretation</th>
</tr>
</thead>
<tbody>
<tr style="border-bottom: 1px solid #eee;">
<td style="padding: 10px 12px; color: #DC2626; font-weight: 600;">Critical</td>
<td style="padding: 10px 12px; color: #6B7B8D;">70 and above</td>
<td style="padding: 10px 12px; color: #6B7B8D;">Severe unmitigated AI liability exposure</td>
</tr>
<tr style="border-bottom: 1px solid #eee;">
<td style="padding: 10px 12px; color: #F59E0B; font-weight: 600;">High</td>
<td style="padding: 10px 12px; color: #6B7B8D;">55 to 69</td>
<td style="padding: 10px 12px; color: #6B7B8D;">Significant exposure requiring active management</td>
</tr>
<tr style="border-bottom: 1px solid #eee;">
<td style="padding: 10px 12px; color: #0A2540; font-weight: 600;">Elevated</td>
<td style="padding: 10px 12px; color: #6B7B8D;">40 to 54</td>
<td style="padding: 10px 12px; color: #6B7B8D;">Material exposure, above average for the market</td>
</tr>
<tr style="border-bottom: 1px solid #eee;">
<td style="padding: 10px 12px; color: #6B7B8D; font-weight: 600;">Moderate</td>
<td style="padding: 10px 12px; color: #6B7B8D;">25 to 39</td>
<td style="padding: 10px 12px; color: #6B7B8D;">Moderate exposure, typical for industry</td>
</tr>
<tr>
<td style="padding: 10px 12px; color: #00D4AA; font-weight: 600;">Low</td>
<td style="padding: 10px 12px; color: #6B7B8D;">Below 25</td>
<td style="padding: 10px 12px; color: #6B7B8D;">Minimal AI liability exposure</td>
</tr>
</tbody>
</table>
</div>

Each company also receives a data confidence score based on how many independent data sources contribute signals. Companies with two or fewer active sources are flagged Provisional -- their scores rely on structural assumptions (industry, state headquarters, company size) and should be treated as directional. High-confidence companies with seven or more sources have scores resting on diverse, independent signals: SEC filings, enforcement records, litigation data, and industry-specific databases.

The weights are expert-assigned. I chose them based on where I believe AI liability risk concentrates, informed by experience in carrier strategy, technology governance, and MGA operations. Five alternative weight schemes all produced rank correlations of 0.93 or higher with the baseline ordering. The overall differentiation is robust to reasonable weight changes. Individual company scores shift. The rank-order stability means the broad conclusions hold even if specific weights are adjusted.

## What the data shows

<style>
.ind-chart-row { display: flex; justify-content: space-between; align-items: baseline; margin-bottom: 2px; }
.ind-chart-label { font-size: 13px; color: #0A2540; white-space: nowrap; }
.ind-chart-score { font-size: 13px; color: #6B7B8D; font-weight: 600; min-width: 36px; text-align: right; }
.ind-chart-bar-bg { height: 18px; background: #f0eeeb; border-radius: 4px; overflow: hidden; margin-bottom: 10px; }
.ind-chart-bar { height: 100%; border-radius: 4px; }
.ind-chart-bar-top { background: #00D4AA; }
.ind-chart-bar-mid { background: rgba(0,212,170,0.5); }
.ind-chart-bar-low { background: rgba(0,212,170,0.25); }
@media (max-width: 768px) {
  .ind-chart-label { font-size: 12px; }
}
</style>
<div style="margin: 32px 0; padding: 28px; background: #f8faf9; border-radius: 10px;">
<div style="font-size: 13px; font-weight: 700; color: #0A2540; text-transform: uppercase; letter-spacing: 0.05em; margin-bottom: 20px;">Mean AI Liability Score by Industry <span style="font-weight: 400; text-transform: none; color: #6B7B8D;">(0-100 scale, higher = higher risk)</span></div>
<div class="ind-chart-row"><span class="ind-chart-label">Financial Services</span><span class="ind-chart-score">48.8</span></div>
<div class="ind-chart-bar-bg"><div class="ind-chart-bar ind-chart-bar-top" style="width: 48.8%;"></div></div>
<div class="ind-chart-row"><span class="ind-chart-label">Healthcare</span><span class="ind-chart-score">47.2</span></div>
<div class="ind-chart-bar-bg"><div class="ind-chart-bar ind-chart-bar-top" style="width: 47.2%;"></div></div>
<div class="ind-chart-row"><span class="ind-chart-label">Real Estate</span><span class="ind-chart-score">40.9</span></div>
<div class="ind-chart-bar-bg"><div class="ind-chart-bar ind-chart-bar-mid" style="width: 40.9%;"></div></div>
<div class="ind-chart-row"><span class="ind-chart-label">Transportation</span><span class="ind-chart-score">39.5</span></div>
<div class="ind-chart-bar-bg"><div class="ind-chart-bar ind-chart-bar-mid" style="width: 39.5%;"></div></div>
<div class="ind-chart-row"><span class="ind-chart-label">Hospitality</span><span class="ind-chart-score">39.0</span></div>
<div class="ind-chart-bar-bg"><div class="ind-chart-bar ind-chart-bar-mid" style="width: 39.0%;"></div></div>
<div class="ind-chart-row"><span class="ind-chart-label">Professional Services</span><span class="ind-chart-score">38.9</span></div>
<div class="ind-chart-bar-bg"><div class="ind-chart-bar ind-chart-bar-mid" style="width: 38.9%;"></div></div>
<div class="ind-chart-row"><span class="ind-chart-label">Retail</span><span class="ind-chart-score">36.3</span></div>
<div class="ind-chart-bar-bg"><div class="ind-chart-bar ind-chart-bar-mid" style="width: 36.3%;"></div></div>
<div class="ind-chart-row"><span class="ind-chart-label">Consumer Goods</span><span class="ind-chart-score">35.5</span></div>
<div class="ind-chart-bar-bg"><div class="ind-chart-bar ind-chart-bar-low" style="width: 35.5%;"></div></div>
<div class="ind-chart-row"><span class="ind-chart-label">Food Processing</span><span class="ind-chart-score">35.0</span></div>
<div class="ind-chart-bar-bg"><div class="ind-chart-bar ind-chart-bar-low" style="width: 35.0%;"></div></div>
<div class="ind-chart-row"><span class="ind-chart-label">Manufacturing</span><span class="ind-chart-score">34.5</span></div>
<div class="ind-chart-bar-bg"><div class="ind-chart-bar ind-chart-bar-low" style="width: 34.5%;"></div></div>
<div class="ind-chart-row"><span class="ind-chart-label">Environmental Services</span><span class="ind-chart-score">34.1</span></div>
<div class="ind-chart-bar-bg"><div class="ind-chart-bar ind-chart-bar-low" style="width: 34.1%;"></div></div>
<div class="ind-chart-row"><span class="ind-chart-label">Utilities</span><span class="ind-chart-score">34.0</span></div>
<div class="ind-chart-bar-bg"><div class="ind-chart-bar ind-chart-bar-low" style="width: 34.0%;"></div></div>
<div class="ind-chart-row"><span class="ind-chart-label">Agriculture</span><span class="ind-chart-score">33.6</span></div>
<div class="ind-chart-bar-bg"><div class="ind-chart-bar ind-chart-bar-low" style="width: 33.6%;"></div></div>
<div class="ind-chart-row"><span class="ind-chart-label">Energy</span><span class="ind-chart-score">32.3</span></div>
<div class="ind-chart-bar-bg"><div class="ind-chart-bar ind-chart-bar-low" style="width: 32.3%;"></div></div>
<div class="ind-chart-row"><span class="ind-chart-label">Construction</span><span class="ind-chart-score">31.1</span></div>
<div class="ind-chart-bar-bg"><div class="ind-chart-bar ind-chart-bar-low" style="width: 31.1%;"></div></div>
</div>

Financial services (48.8 mean score) and healthcare (47.2) separate from the rest of the universe. Professional services (38.9) clusters with the mid-range industries rather than the top two. The remaining industries compress into a band between 31 and 41.

The separation follows the logic of the model. Financial services and healthcare are the two industries where AI-augmented decisions most directly affect individuals -- loan approvals, coverage determinations, prior authorization, clinical recommendations -- and where regulatory infrastructure already exists to scrutinize those decisions. The scoring inputs (enforcement density, litigation volume, governance disclosure requirements) are structurally richer in those industries.

The cross-industry averages hide the more important finding. Within-industry variation matters more than the gap between industries.

<style>
.range-chart-row { margin-bottom: 14px; }
.range-chart-header { display: flex; justify-content: space-between; align-items: baseline; margin-bottom: 4px; }
.range-chart-name { font-size: 13px; color: #0A2540; font-weight: 500; }
.range-chart-info { font-size: 12px; color: #6B7B8D; }
.range-chart-track { position: relative; height: 14px; background: #f0eeeb; border-radius: 4px; }
.range-chart-fill { position: absolute; top: 0; height: 100%; background: #0A2540; border-radius: 4px; opacity: 0.65; }
.range-chart-mean { position: absolute; top: -2px; width: 3px; height: 18px; background: #00D4AA; border-radius: 2px; }
</style>
<div style="margin: 32px 0; padding: 28px; background: #f8faf9; border-radius: 10px;">
<div style="font-size: 13px; font-weight: 700; color: #0A2540; text-transform: uppercase; letter-spacing: 0.05em; margin-bottom: 20px;">Within-Industry Score Range <span style="font-weight: 400; text-transform: none; color: #6B7B8D;">(min to max, teal marker = mean)</span></div>
<div class="range-chart-row">
<div class="range-chart-header"><span class="range-chart-name">Financial Services</span><span class="range-chart-info">27.8 — 77.9 (range: 50.1)</span></div>
<div class="range-chart-track"><div class="range-chart-fill" style="left: 27.8%; width: 50.1%;"></div><div class="range-chart-mean" style="left: 48.8%;"></div></div>
</div>
<div class="range-chart-row">
<div class="range-chart-header"><span class="range-chart-name">Healthcare</span><span class="range-chart-info">26.5 — 71.0 (range: 44.5)</span></div>
<div class="range-chart-track"><div class="range-chart-fill" style="left: 26.5%; width: 44.5%;"></div><div class="range-chart-mean" style="left: 47.2%;"></div></div>
</div>
<div class="range-chart-row">
<div class="range-chart-header"><span class="range-chart-name">Professional Services</span><span class="range-chart-info">22.0 — 59.2 (range: 37.2)</span></div>
<div class="range-chart-track"><div class="range-chart-fill" style="left: 22.0%; width: 37.2%;"></div><div class="range-chart-mean" style="left: 38.9%;"></div></div>
</div>
<div class="range-chart-row">
<div class="range-chart-header"><span class="range-chart-name">Manufacturing</span><span class="range-chart-info">28.2 — 43.4 (range: 15.2)</span></div>
<div class="range-chart-track"><div class="range-chart-fill" style="left: 28.2%; width: 15.2%;"></div><div class="range-chart-mean" style="left: 34.5%;"></div></div>
</div>
<div class="range-chart-row">
<div class="range-chart-header"><span class="range-chart-name">Consumer Goods</span><span class="range-chart-info">32.9 — 40.8 (range: 7.9)</span></div>
<div class="range-chart-track"><div class="range-chart-fill" style="left: 32.9%; width: 7.9%;"></div><div class="range-chart-mean" style="left: 35.5%;"></div></div>
</div>
</div>

Financial services spans 50 points -- the widest range in the universe. The highest-scoring financial services company sits 50 points above the lowest-scoring one. Healthcare spans 44 points. Professional services spans 37.

Drop to the control industries and the picture compresses: consumer goods spans 8 points, agriculture 6, environmental services 5.

The regulated industries produce extreme variation because the inputs that drive differentiation -- enforcement history, governance indicators, disclosure quality, litigation -- are unevenly distributed. Some financial services companies have a dozen enforcement actions from multiple agencies and active litigation. Others have clean regulatory records and multiple governance indicators visible in their proxy statements. The model separates them. In the control industries, those inputs barely exist, so scores cluster around structural baselines.

For underwriters, the within-industry separation is where the value sits. Cross-industry comparisons are obvious. The harder, more useful question is differentiating within financial services or within healthcare: which companies in the same industry present materially different AI liability profiles? The model's within-industry spread suggests those differences are large and observable.

**Tier distribution.** Among the 584 non-provisional companies, 2 score Critical (above 70), 66 score High, 322 score Elevated, 192 score Moderate, and 2 score Low. 88% of companies land in the two middle tiers. The distribution has thin tails, which is what you'd expect from a model measuring relative risk in a universe where most companies deploy some AI but vary in how they govern it.

**Loss history coverage.** 92% of companies have at least one loss history signal: litigation, enforcement action, incident report, adverse event, or consumer complaint. That number was higher than I expected before assembling the collectors. The public record is denser than the market assumes, particularly when you combine federal court dockets with enforcement databases, FDA adverse event reports, news-based incident detection, and consumer complaint data. The 8% with zero signals concentrate in control industries (construction, agriculture, utilities, energy).

**Control industries validate the model.** Construction (31.1 mean), energy (32.3), and agriculture (33.6) score where they should: low to moderate, with narrow ranges and no extreme outliers. If a construction materials company somehow scored in the High tier, the model would be broken. These industries anchor the bottom of the scale and confirm the structural inputs are calibrated.

<div style="margin: 32px 0; padding: 24px; background: rgba(0,212,170,0.08); border: 1px solid rgba(0,212,170,0.3); border-radius: 10px; text-align: center;">
<div style="font-size: 16px; font-weight: 600; color: #0A2540; margin-bottom: 8px;">Individual Company Scorecards</div>
<div style="font-size: 14px; color: #6B7B8D; margin-bottom: 16px;">Search by company name, ticker, or industry across the full 607-company universe</div>
<a href="https://score.breezyrisk.com" target="_blank" rel="noopener" style="display: inline-block; padding: 10px 28px; background: #0A2540; color: #fff; text-decoration: none; border-radius: 6px; font-size: 14px; font-weight: 600;">score.breezyrisk.com &rarr;</a>
</div>

## Governance gap is the strongest differentiator

Of the five dimensions, governance gap produces the widest separation between companies that look similar on every other axis. Two companies in the same sub-industry, similar revenue, similar employee count, can differ by 20 or more composite points based on governance gap alone. The difference: one has detectable board-level AI oversight, committee structures, and 10-K governance language. The other has zero governance indicators.

<div style="margin: 32px 0; padding: 28px; background: #f8faf9; border-radius: 10px;">
<div style="font-size: 13px; font-weight: 700; color: #0A2540; text-transform: uppercase; letter-spacing: 0.05em; margin-bottom: 16px;">Governance Indicators Detected <span style="font-weight: 400; text-transform: none; color: #6B7B8D;">(10 indicators checked per company)</span></div>
<div style="overflow-x: auto;">
<table style="width: 100%; border-collapse: collapse; font-size: 14px;">
<thead>
<tr style="border-bottom: 2px solid #0A2540;">
<th style="text-align: left; padding: 10px 16px; color: #0A2540; font-weight: 600;">Indicators</th>
<th style="text-align: right; padding: 10px 16px; color: #0A2540; font-weight: 600;">Companies</th>
<th style="text-align: right; padding: 10px 16px; color: #0A2540; font-weight: 600;">Share</th>
</tr>
</thead>
<tbody>
<tr style="border-bottom: 1px solid #eee; background: rgba(220,38,38,0.04);">
<td style="padding: 10px 16px; color: #0A2540; font-weight: 500;">0 of 10</td>
<td style="padding: 10px 16px; color: #6B7B8D; text-align: right;">227</td>
<td style="padding: 10px 16px; color: #DC2626; text-align: right; font-weight: 600;">37%</td>
</tr>
<tr style="border-bottom: 1px solid #eee; background: rgba(245,158,11,0.04);">
<td style="padding: 10px 16px; color: #0A2540; font-weight: 500;">1 of 10</td>
<td style="padding: 10px 16px; color: #6B7B8D; text-align: right;">206</td>
<td style="padding: 10px 16px; color: #F59E0B; text-align: right; font-weight: 600;">34%</td>
</tr>
<tr style="border-bottom: 1px solid #eee;">
<td style="padding: 10px 16px; color: #0A2540; font-weight: 500;">2 of 10</td>
<td style="padding: 10px 16px; color: #6B7B8D; text-align: right;">87</td>
<td style="padding: 10px 16px; color: #6B7B8D; text-align: right; font-weight: 600;">14%</td>
</tr>
<tr style="border-bottom: 1px solid #eee;">
<td style="padding: 10px 16px; color: #0A2540; font-weight: 500;">3 of 10</td>
<td style="padding: 10px 16px; color: #6B7B8D; text-align: right;">44</td>
<td style="padding: 10px 16px; color: #6B7B8D; text-align: right; font-weight: 600;">7%</td>
</tr>
<tr>
<td style="padding: 10px 16px; color: #0A2540; font-weight: 500;">4 or more</td>
<td style="padding: 10px 16px; color: #6B7B8D; text-align: right;">43</td>
<td style="padding: 10px 16px; color: #00D4AA; text-align: right; font-weight: 600;">7%</td>
</tr>
</tbody>
</table>
</div>
</div>

37% of companies have zero detectable governance indicators across all ten signals. Another 34% have exactly one (usually 10-K governance language, the most commonly detected signal at 39% of the universe). Only 7% have three or more.

The ten governance indicators are weighted by signal reliability. Proxy statement signals carry the heaviest weight -- board AI oversight, risk committee AI oversight, governance committee structures, director expertise, AI compensation linkage, and vendor risk oversight -- because DEF 14A filings are subject to securities law liability. These aren't survey responses. A company can't casually fabricate board oversight in a proxy statement. 10-K governance language adds a second layer. Website probes for AI principles pages carry the least weight, because they're the easiest to create and the most prone to false positives. (An EY/Harvard Law study from October 2025 found board AI oversight disclosures roughly doubled among Fortune 100 companies from 2024 to 2025. Companies still scoring zero are increasingly outliers relative to large-cap peers.)

For underwriters, governance gap is the most actionable dimension. A company with high decision impact and zero governance indicators poses a specific, answerable question: does this company have AI governance programs that aren't visible in public filings, or does it genuinely have none? That's a submission question. It goes on the application.

The caveat: the model measures *detectable* governance. Some companies have responsible AI programs embedded in internal compliance frameworks that don't surface in proxy statements, 10-K filings, or public-facing web pages. A high governance gap score means the model can't find governance -- it doesn't prove governance doesn't exist. For an underwriter, that uncertainty is itself useful. It identifies where to ask.

## What the model does not do

The weights are expert-assigned, structured by domain experience in carrier strategy, technology governance, and MGA operations. They haven't been tested against developed losses. The rank-order stability across five alternative weight schemes (Spearman correlation 0.93+) means the model isn't fragile. It also means the weights remain structured judgment until someone validates them against claims data.

Loss History captures what the public record shows. The combined litigation and enforcement databases cover about 14% of the universe with company-specific case data. The other 86% differentiate primarily on structural factors: industry classification, regulatory environment, governance indicators, disclosure quality. That coverage ratio will shift as more enforcement actions and AI-adjacent litigation emerge. Today, it's a real limitation.

The model does not predict the frequency or severity of insured losses. It identifies which companies have the widest gap between their AI exposure and their governance of that exposure. Translating that gap into an expected loss requires claims data the market hasn't collected -- at least not in a way that flags the AI element.

## Where this goes next

After the 2020-21 ransomware wave, reinsurers tightened treaty conditions for cyber and started requiring external risk scores. That pressure created the market for BitSight and SecurityScorecard almost overnight. The scores didn't create a new cyber insurance product. They gave carriers a way to measure cyber risk in policies they were already writing.

AI liability risk could follow the same path. When reinsurers start asking what share of a carrier's casualty book involves AI-augmented decisions -- and that question becomes a treaty condition rather than a conference panel topic -- carriers need a measurement framework. The scoring approach here is one answer. Others will emerge.

The missing link is claims validation. The first firm that matches public risk signals against developed losses creates the pricing reference for this market. Casualty carriers already have most of the data in their claims files. The search terms exist: algorithmic, automated decision, AI-assisted, model output. The query isn't being run systematically, in part because few carriers have claims coding that flags AI as a contributing factor.

The cat modeling industry offers the parallel. RMS and AIR didn't just build exposure models. They assembled loss data that no single carrier would share on its own and demonstrated the correlation between modeled exposure and actual losses. AI liability measurement needs the same validation step. The firm that builds the first credible link between observable signals and loss experience will set the reference.

---

What the score measures, reduced to one sentence: the gap between how much a company relies on AI for consequential decisions and how well it governs those decisions.

That gap is observable from public data, measurable with structured methodology, and varies enormously across companies that look similar from the outside. The model is a proof of concept. It demonstrates that public signals differentiate AI liability risk on the dimensions that matter for underwriting. Whether the differentiation predicts actual loss outcomes is the question claims data will answer.

607 companies. 15 industries. 27 data sources. Individual scorecards at [score.breezyrisk.com](https://score.breezyrisk.com).

---

<p style="font-size: 14px; color: #6B7B8D; line-height: 1.6;"><strong style="color: #0A2540;">AI Liability Series</strong><br>Previous: <a href="/insights/ai-claims-already-on-your-book/">The AI Claims Already on Your Book</a> -- the exposure is already in existing casualty books, arriving through traditional policy lines.</p>
