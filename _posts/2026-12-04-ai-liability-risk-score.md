---
layout: post
published: true
title: "Scoring AI Liability Risk"
description: "The AI Liability Score measures AI liability exposure across 1,300+ US-listed companies from 28 public data sources. How the scoring framework works and what the initial findings show."
date: 2026-12-04
author: Joerg Proeve
category: "AI & Emerging Risks"
tags: [ai-liability]
read_time: "6 min read"
permalink: /insights/ai-liability-risk-score/
image: /assets/images/Blog-AI-Liability-Risk-Score.webp
image_alt: "AI liability risk scoring across 1,300+ US-listed companies"
---

<div style="background: #F0F7FF; border-left: 3px solid #3B82F6; padding: 14px 18px; border-radius: 0 8px 8px 0; margin-bottom: 24px; font-size: 14px; color: #1E3A5F; line-height: 1.6;">
<strong>Updated, December 2026.</strong> The AI Liability Score now covers 1,300+ companies across 28 data sources and three dimensions — Exposure, Preparedness, and Track Record — replacing the five-dimension model and 600-company universe described below. The article describes the original prototype; the current methodology and all individual scorecards are at <a href="https://score.breezyrisk.com/methodology/" style="color: #2563EB; font-weight: 600;">score.breezyrisk.com</a>.
</div>

Over the past few months, I've been working through this question from different angles: can AI liability risk be measured from public data alone? My question was whether assembling signals from SEC filings, court records, enforcement databases, and state legislative data into a scoring framework would actually differentiate companies on the dimension that matters for underwriting -- AI exposure relative to governance.

So, I built a prototype to find out. It covers 600+ US-listed companies across 15 industries, draws on 27 public data sources, and scores each company on five dimensions of AI liability exposure. The model measures companies that *deploy* AI in consequential decisions -- such as lending, underwriting, prior authorization, and hiring -- not companies that build foundation models.

Individual company scorecards are at [score.breezyrisk.com](https://score.breezyrisk.com).

## What the AI liability score measures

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
<div><span style="font-size: 16px; font-weight: 600; color: #0A2540;">Disclosure Gap</span> <span style="font-size: 15px; color: #6B7B8D;">— How transparent is the company about AI risks in SEC filings?</span></div>
</div>
</div>

The weights: Decision Impact 30%, Governance Gap 20%, Regulatory Surface 20%, Loss History 15%, Disclosure Gap 15%.

Decision Impact is derived from industry and sub-industry classification, not from company-specific evidence of AI deployment -- the model assumes a health insurer has higher decision impact than a construction firm based on what the industry does, not what the individual company discloses. Governance Gap and Disclosure Gap both measure *relative to* exposure -- a hospital system deploying AI in clinical decisions with no governance program scores high; a retailer with low AI deployment and no governance scores low. The gap is the signal.

## How the score works

The model draws on 27 public data sources across five categories: SEC filings, court and litigation records, enforcement and regulatory databases, industry-specific sources (such as the FDA device registry and CFPB complaints), and public intelligence (patents, news, and state AI legislation). Most AI-adjacent cases aren't labeled as "AI lawsuits" -- the model matches by defendant and fact pattern, not case caption.

<p style="margin-bottom: 8px;">Companies are ranked by five risk tiers:</p>
<div style="overflow-x: auto;">
<table style="width: 100%; border-collapse: collapse; font-size: 14px; margin: 0 0 8px;">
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
<td style="padding: 10px 12px; color: #6B7B8D;">Largest modeled exposure-governance gap</td>
</tr>
<tr style="border-bottom: 1px solid #eee;">
<td style="padding: 10px 12px; color: #F59E0B; font-weight: 600;">High</td>
<td style="padding: 10px 12px; color: #6B7B8D;">55 to 69</td>
<td style="padding: 10px 12px; color: #6B7B8D;">Significant modeled exposure-governance gap</td>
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

23 of 607 companies are flagged Provisional (with three or fewer active data sources) -- their scores rely on structural assumptions and should be treated as directional. Scores are based on data collected through November 29, 2026.

For now, the weights are expert-assigned, informed by my experience in carrier strategy, technology governance, and MGA operations. The methodology and all individual scorecards are open for public review at [score.breezyrisk.com](https://score.breezyrisk.com) through January 15, 2027.

## Preliminary findings

Financial services and healthcare lead -- industries where AI-augmented decisions directly affect individuals and regulatory infrastructure already scrutinizes them. But the cross-industry averages hide the more important finding: within-industry variation matters more.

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

Regulated industries produce wide variation because enforcement history, governance indicators, and litigation are unevenly distributed. In industries with less AI exposure, scores compress.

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
<div class="ind-chart-sep"></div>
<div style="font-size: 12px; color: #6B7B8D; margin-bottom: 8px;">Control industries</div>
<div class="range-chart-row">
<div class="range-chart-header"><span class="range-chart-name">Energy</span><span class="range-chart-info">27.6 — 36.0 (range: 8.4)</span></div>
<div class="range-chart-track"><div class="range-chart-fill" style="left: 27.6%; width: 8.4%;"></div><div class="range-chart-mean" style="left: 32.3%;"></div></div>
</div>
<div class="range-chart-row">
<div class="range-chart-header"><span class="range-chart-name">Construction</span><span class="range-chart-info">25.0 — 35.8 (range: 10.8)</span></div>
<div class="range-chart-track"><div class="range-chart-fill" style="left: 25.0%; width: 10.8%;"></div><div class="range-chart-mean" style="left: 31.1%;"></div></div>
</div>
</div>

## Governance gap is the strongest differentiator

Of the five dimensions, governance gap produces the widest separation between companies that look similar on every other axis. The model checks ten governance indicators per company -- things like board-level AI oversight disclosed in proxy statements, published AI ethics frameworks, and dedicated AI risk committees. 37% of companies have zero detectable indicators. Another 34% have exactly one. Only 7% have three or more.

Part of that separation is mechanical: companies with zero indicators all receive the maximum gap score, so a high-variance input will separate companies on its own. But the separation reflects genuine differences in what companies disclose about how they govern AI.

An important caveat: a high governance gap score means the model can't find governance in public filings. It doesn't prove governance is absent. Some companies may have robust internal programs that aren't publicly disclosed. That matters for underwriting. If a company deploying AI in consequential decisions can't demonstrate governance in its public filings, that's a question the application needs to ask.

## What the model does not do

The model does not predict the frequency or severity of insured losses. It identifies which companies have the widest gap between their AI exposure and their governance of that exposure. Translating that gap into an expected loss requires claims data the market hasn't collected.

For now, the weights are expert-assigned, structured by domain experience. I tested five alternative schemes -- equal weights, governance-heavy, loss-heavy, and two random perturbations -- and all show rank correlations above 0.93 against the base weights. That suggests the rankings aren't fragile to weight choice, though correlated dimensions and the dominance of Decision Impact contribute to the stability. The weights remain a structured judgment until they can be validated against real claims data.

Because Decision Impact is industry-derived and carries the highest weight, the industry-level averages partly reflect my own priors about which industries have the most consequential AI use. The within-industry variation -- driven by governance, loss history, and disclosure -- is where the model adds signal beyond industry classification.

## What comes next

After the 2020-21 ransomware wave, reinsurers tightened treaty conditions for cyber and started requiring external risk scores. That pressure created the market for BitSight and SecurityScorecard almost overnight. Those scores gave carriers a way to measure cyber risk in policies they were already writing.

My view: AI liability is heading toward the same inflection point. When reinsurers start asking what share of a carrier's casualty book involves AI-augmented decisions -- and that question becomes a treaty condition -- carriers will need a measurement framework.

None of this becomes a pricing tool without claims validation. Casualty carriers already have the data in their claims files, but it isn't tagged. The search terms exist -- algorithmic, automated decision, AI-assisted, model output -- but carriers aren't running the query systematically. The firm that matches public risk signals against developed losses will set the pricing reference -- the way BitSight and SecurityScorecard did for cyber. That's the work I'm looking to do with carrier partners -- matching the scoring framework against actual claims data to validate what the public signals predict.

---

The gap between AI exposure and visible AI governance varies enormously across companies that look similar from the outside. Whether that gap predicts losses is the next question.

Individual scorecards at [score.breezyrisk.com](https://score.breezyrisk.com).

---

<p style="font-size: 14px; color: #6B7B8D; line-height: 1.6;"><strong style="color: #0A2540;">AI Liability Series</strong><br>Previous: <a href="/insights/ai-claims-already-on-your-book/">The AI Claims Already on Your Book</a> -- the exposure is already in existing casualty books, arriving through traditional policy lines.</p>
