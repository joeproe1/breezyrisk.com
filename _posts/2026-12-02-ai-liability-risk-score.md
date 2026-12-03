---
layout: post
published: true
title: "Scoring AI Liability Risk"
description: "A scoring prototype across 500+ US-listed companies, built from two dozen public data sources to measure the gap between AI exposure and governance."
date: 2026-12-02
author: Joerg Proeve
category: "AI & Emerging Risks"
tags: [ai-liability]
read_time: "6 min read"
permalink: /insights/ai-liability-risk-score/
image: /assets/images/Blog-AI-Liability-Risk-Score.webp
image_alt: "AI liability risk scoring across 500+ US-listed companies"
---

Over the past few months, I've been working through a single question from different angles: can AI liability risk be measured from public data? The evidence seemed to exist in SEC filings, court records, enforcement databases, state legislative data. The question was whether assembling those signals into a scoring framework would actually differentiate companies on the dimension that matters for underwriting -- AI exposure relative to governance.

I built a prototype to find out. It covers 500+ US-listed companies across 15 industries, draws on two dozen public data sources, and scores each company on five dimensions of AI liability exposure.

One design choice matters more than the rest. The model measures companies that *deploy* AI in consequential decisions -- lending, underwriting, prior authorization, hiring -- not companies that build foundation models. The liability exposure comes from the regulatory environment around those decisions and whether governance of AI-assisted decision-making exists at all.

Individual company scorecards are at [score.breezyrisk.com](https://score.breezyrisk.com).

## What the score measures

Five dimensions, chosen because each represents a distinct axis of liability exposure that an underwriter would evaluate separately.

<div style="margin: 24px 0; display: flex; flex-direction: column; gap: 10px;">
<div style="display: flex; align-items: center; gap: 16px; padding: 14px 20px; background: rgba(0,212,170,0.05); border-left: 4px solid #00D4AA; border-radius: 0 8px 8px 0;">
<div style="font-size: 22px; font-weight: 700; color: #00D4AA; min-width: 28px;">1</div>
<div><span style="font-size: 16px; font-weight: 600; color: #0A2540;">Decision Impact</span> <span style="font-size: 15px; color: #6B7B8D;">— How consequential are AI-assisted decisions at this company?</span></div>
</div>
<div style="display: flex; align-items: center; gap: 16px; padding: 14px 20px; background: rgba(0,212,170,0.05); border-left: 4px solid #00D4AA; border-radius: 0 8px 8px 0;">
<div style="font-size: 22px; font-weight: 700; color: #00D4AA; min-width: 28px;">2</div>
<div><span style="font-size: 16px; font-weight: 600; color: #0A2540;">Regulatory Surface</span> <span style="font-size: 15px; color: #6B7B8D;">— How much regulatory scrutiny does that AI use attract?</span></div>
</div>
<div style="display: flex; align-items: center; gap: 16px; padding: 14px 20px; background: rgba(0,212,170,0.05); border-left: 4px solid #00D4AA; border-radius: 0 8px 8px 0;">
<div style="font-size: 22px; font-weight: 700; color: #00D4AA; min-width: 28px;">3</div>
<div><span style="font-size: 16px; font-weight: 600; color: #0A2540;">Governance Gap</span> <span style="font-size: 15px; color: #6B7B8D;">— How adequate is governance relative to exposure?</span></div>
</div>
<div style="display: flex; align-items: center; gap: 16px; padding: 14px 20px; background: rgba(0,212,170,0.05); border-left: 4px solid #00D4AA; border-radius: 0 8px 8px 0;">
<div style="font-size: 22px; font-weight: 700; color: #00D4AA; min-width: 28px;">4</div>
<div><span style="font-size: 16px; font-weight: 600; color: #0A2540;">Loss History</span> <span style="font-size: 15px; color: #6B7B8D;">— What does the documented record show?</span></div>
</div>
<div style="display: flex; align-items: center; gap: 16px; padding: 14px 20px; background: rgba(0,212,170,0.05); border-left: 4px solid #00D4AA; border-radius: 0 8px 8px 0;">
<div style="font-size: 22px; font-weight: 700; color: #00D4AA; min-width: 28px;">5</div>
<div><span style="font-size: 16px; font-weight: 600; color: #0A2540;">Disclosure Posture</span> <span style="font-size: 15px; color: #6B7B8D;">— How transparent is the company about AI risks in SEC filings?</span></div>
</div>
</div>

Decision Impact carries the most weight. Governance Gap and Disclosure Posture both measure *relative to* exposure -- a hospital system deploying AI in clinical decisions with no governance program scores high; a retailer with low AI deployment and no governance scores low. The gap is the signal.

## How it works

Data sources group into five categories: SEC filings, court and litigation records, enforcement and regulatory databases covering 12+ agency types, industry-specific sources like the FDA device registry and CFPB complaints, and public intelligence including patents, news detection, and state AI legislation.

Most AI-adjacent cases are filed under ERISA, ECOA, or state insurance codes, not labeled as "AI lawsuits." The model matches by defendant and fact pattern, not case caption.

Signals are normalized to a common scale with fixed anchors that prevent score drift as companies are added.

Five risk tiers:
<div style="margin: 12px 0; overflow-x: auto;">
<table style="width: 100%; border-collapse: collapse; font-size: 14px;">
<thead>
<tr style="background: #0A2540;">
<th style="text-align: left; padding: 10px 12px; color: #fff; font-weight: 600;">Tier</th>
<th style="text-align: left; padding: 10px 12px; color: #fff; font-weight: 600;">Score Range</th>
<th style="text-align: left; padding: 10px 12px; color: #fff; font-weight: 600;">Interpretation</th>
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

Companies with three or fewer active data sources are flagged Provisional -- their scores rely on structural assumptions and should be treated as directional.

For now, the weights are expert-assigned, informed by experience in carrier strategy, technology governance, and MGA operations.

## Preliminary findings

<style>
.ind-chart-row { display: flex; justify-content: space-between; align-items: baseline; margin-bottom: 2px; }
.ind-chart-label { font-size: 13px; color: #0A2540; white-space: nowrap; }
.ind-chart-score { font-size: 13px; color: #6B7B8D; font-weight: 600; min-width: 36px; text-align: right; }
.ind-chart-bar-bg { height: 18px; background: #f0eeeb; border-radius: 4px; overflow: hidden; margin-bottom: 10px; }
.ind-chart-bar { height: 100%; border-radius: 4px; }
.ind-chart-bar-top { background: #00D4AA; }
.ind-chart-bar-mid { background: rgba(0,212,170,0.5); }
.ind-chart-bar-low { background: rgba(0,212,170,0.25); }
.ind-chart-sep { border-top: 1px dashed #ccc; margin: 8px 0 12px; }
@media (max-width: 768px) {
  .ind-chart-label { font-size: 12px; }
}
</style>
<div style="margin: 32px 0; padding: 28px; background: #f8faf9; border-radius: 10px;">
<div style="font-size: 13px; font-weight: 700; color: #0A2540; text-transform: uppercase; letter-spacing: 0.05em; margin-bottom: 20px;">Mean AI Liability Score <span style="font-weight: 400; text-transform: none; color: #6B7B8D;">(0-100 scale, higher = higher risk)</span></div>
<div class="ind-chart-row"><span class="ind-chart-label">Financial Services</span><span class="ind-chart-score">48.8</span></div>
<div class="ind-chart-bar-bg"><div class="ind-chart-bar ind-chart-bar-top" style="width: 48.8%;"></div></div>
<div class="ind-chart-row"><span class="ind-chart-label">Healthcare</span><span class="ind-chart-score">47.2</span></div>
<div class="ind-chart-bar-bg"><div class="ind-chart-bar ind-chart-bar-top" style="width: 47.2%;"></div></div>
<div class="ind-chart-row"><span class="ind-chart-label">Professional Services</span><span class="ind-chart-score">38.9</span></div>
<div class="ind-chart-bar-bg"><div class="ind-chart-bar ind-chart-bar-mid" style="width: 38.9%;"></div></div>
<div class="ind-chart-sep"></div>
<div style="font-size: 12px; color: #6B7B8D; margin-bottom: 8px;">Control industries</div>
<div class="ind-chart-row"><span class="ind-chart-label">Energy</span><span class="ind-chart-score">32.3</span></div>
<div class="ind-chart-bar-bg"><div class="ind-chart-bar ind-chart-bar-low" style="width: 32.3%;"></div></div>
<div class="ind-chart-row"><span class="ind-chart-label">Construction</span><span class="ind-chart-score">31.1</span></div>
<div class="ind-chart-bar-bg"><div class="ind-chart-bar ind-chart-bar-low" style="width: 31.1%;"></div></div>
</div>

Financial services (48.8) and healthcare (47.2) lead -- industries where AI-augmented decisions directly affect individuals and regulatory infrastructure already scrutinizes them. Professional services (38.9) forms a third cluster. The remaining industries compress between 31 and 41.

The cross-industry averages hide the more important finding. Within-industry variation matters more.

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

Financial services spans 50 points. Healthcare spans 44. Professional services spans 37. Drop to the control industries and the picture compresses: consumer goods spans 8 points, agriculture 6, environmental services 5. The regulated industries produce extreme variation because the differentiating inputs (enforcement history, governance indicators, litigation) are unevenly distributed. In the control industries, those inputs barely exist.

**Tier distribution.** Among 584 non-provisional companies: 2 Critical (above 70), 66 High, 322 Elevated, 192 Moderate, 2 Low. 88% land in the two middle tiers.

**Loss history.** 92% of companies have at least one loss history signal. The public record is denser than the market assumes, particularly when you combine federal court dockets, enforcement databases, FDA adverse events, and consumer complaint data.

**Control industries validate the model.** Construction (31.1 mean), energy (32.3), and agriculture (33.6) score low to moderate with narrow ranges. These anchor the bottom of the scale.

<div style="margin: 28px 0; padding: 16px 24px; background: rgba(0,212,170,0.08); border: 1px solid rgba(0,212,170,0.3); border-radius: 10px; text-align: center;">
<span style="font-size: 15px; color: #0A2540;">Individual company scorecards:</span> <a href="https://score.breezyrisk.com" target="_blank" rel="noopener" style="font-size: 15px; font-weight: 600; color: #0A2540;">score.breezyrisk.com &rarr;</a>
</div>

## Governance gap is the strongest differentiator

Of the five dimensions, governance gap produces the widest separation between companies that look similar on every other axis. Two companies in the same sub-industry, similar revenue, similar employee count, can differ by 20 or more composite points based on governance gap alone.

The model checks ten governance indicators per company. 37% have zero detectable indicators. Another 34% have exactly one. Only 7% have three or more.

Proxy statement signals carry the heaviest weight because DEF 14A filings are subject to securities law liability -- a company can't casually fabricate board AI oversight in a proxy filing. Website probes for AI principles pages carry the least, because they're the easiest to create and prone to false positives.

For underwriters, this is the most actionable dimension. A company with high decision impact and zero governance indicators poses a specific question for the application: does this company have AI governance that isn't visible in public filings, or does it genuinely have none?

The caveat: a high governance gap score means the model can't find governance. It doesn't prove governance is absent.

## What the model does not do

The weights are expert-assigned, structured by domain experience. They haven't been tested against developed losses. Five alternative weight schemes all show rank correlations above 0.93, so the model isn't fragile -- but the weights remain structured judgment until validated against claims data.

The model does not predict the frequency or severity of insured losses. It identifies which companies have the widest gap between their AI exposure and their governance of that exposure. Translating that gap into an expected loss requires claims data the market hasn't collected.

## Where this could go next

After the 2020-21 ransomware wave, reinsurers tightened treaty conditions for cyber and started requiring external risk scores. That pressure created the market for BitSight and SecurityScorecard almost overnight. That scores gave carriers an easy way to measure cyber risk in policies they were already writing.

AI liability could follow the same path. When reinsurers start asking what share of a carrier's casualty book involves AI-augmented decisions -- and that question becomes a treaty condition -- carriers need a measurement framework.

The missing link is claims validation. Casualty carriers have most of the data in their claims files, but not yet tagged. The search terms exist - algorithmic, automated decision, AI-assisted, model output - but the carriers aren't running the query systematically. The firm that matches public risk signals against developed losses will set standard, the pricing reference - similar to how RMS and AIR did it for catastrophe modeling.

---

The AI liability score measures the gap between how much a company relies on AI for consequential decisions and how well it governs those decisions. That gap is observable and measurable, and it varies enormously across companies that look similar from the outside.

Individual scorecards at [score.breezyrisk.com](https://score.breezyrisk.com).

---

<p style="font-size: 14px; color: #6B7B8D; line-height: 1.6;"><strong style="color: #0A2540;">AI Liability Series</strong><br>Previous: <a href="/insights/ai-claims-already-on-your-book/">The AI Claims Already on Your Book</a> -- the exposure is already in existing casualty books, arriving through traditional policy lines.</p>
