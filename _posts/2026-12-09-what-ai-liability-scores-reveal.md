---
layout: post
published: false
title: "What 600+ AI Liability Scores Reveal"
description: "Governance, not industry classification, is the strongest differentiator for AI liability risk. What casualty and D&O underwriters can do with that today."
date: 2026-12-09
author: Joerg Proeve
category: "AI & Emerging Risks"
tags: [ai-liability]
read_time: "7 min read"
permalink: /insights/what-ai-liability-scores-reveal/
image: /assets/images/Blog-AI-Liability-607-Scores.webp
image_alt: "AI Liability Score data findings across 600+ companies"
---

<div style="background: #F0F7FF; border-left: 3px solid #3B82F6; padding: 14px 18px; border-radius: 0 8px 8px 0; margin-bottom: 24px; font-size: 14px; color: #1E3A5F; line-height: 1.6;">
<strong>Methodology updated, December 2026.</strong> Following feedback from carriers and brokers, I simplified the AI Liability Score to three dimensions — Exposure, Preparedness, and Track Record. The findings below remain directionally valid; governance remains the strongest within-industry differentiator. <a href="https://score.breezyrisk.com/methodology/" style="color: #2563EB; font-weight: 600;">Current methodology &rarr;</a>
</div>

The AI Liability Score covers more than 600 US-listed companies, scored on five dimensions of AI liability exposure from 27 public data sources. The [previous article](/insights/ai-liability-risk-score/) walked through how the scoring works. This one looks at what the data shows. Individual scorecards are at [score.breezyrisk.com](https://score.breezyrisk.com).

The industry a company operates in determines a floor. What the company does about AI governance determines where it actually lands. Two companies in the same SIC code, with comparable AI deployment and regulatory surface, can sit 50 points apart on the composite score. The separation comes almost entirely from governance -- whether the company has board-level AI oversight, published frameworks, and dedicated risk committees, or nothing visible in its public filings. For carriers writing casualty and D&O, that makes governance the highest-leverage underwriting variable on the application. It's also the one most applications don't ask about.

## The variation is inside the industry

Financial services, healthcare, and professional services are the three largest industry groups in the dataset. All three have high average scores. But the averages obscure the spread within each one.

<style>
.dist-chart-row { margin-bottom: 20px; }
.dist-chart-header { display: flex; justify-content: space-between; align-items: baseline; margin-bottom: 6px; }
.dist-chart-name { font-size: 14px; color: #0A2540; font-weight: 600; }
.dist-chart-stats { font-size: 12px; color: #6B7B8D; }
.dist-chart-track { position: relative; height: 24px; background: #f0eeeb; border-radius: 4px; }
.dist-chart-whisker { position: absolute; top: 11px; height: 2px; background: #ccc; }
.dist-chart-cap { position: absolute; top: 6px; width: 2px; height: 12px; background: #aaa; }
.dist-chart-box { position: absolute; top: 3px; height: 18px; background: rgba(0,212,170,0.18); border: 1.5px solid rgba(0,212,170,0.5); border-radius: 3px; }
.dist-chart-mean { position: absolute; top: 1px; width: 3px; height: 22px; background: #00D4AA; border-radius: 2px; }
.dist-chart-sep { border-top: 1px dashed #ccc; margin: 12px 0 16px; }
.dist-chart-scale { display: flex; justify-content: space-between; font-size: 11px; color: #aaa; margin-top: 8px; padding: 0 0.5%; }
</style>
<div style="margin: 32px 0; padding: 28px; background: #f8faf9; border-radius: 10px;">
<div style="font-size: 13px; font-weight: 700; color: #0A2540; text-transform: uppercase; letter-spacing: 0.05em; margin-bottom: 20px;">Score Distribution by Industry <span style="font-weight: 400; text-transform: none; color: #6B7B8D;">(line = full range, box = ±1 SD, marker = mean)</span></div>

<div class="dist-chart-row">
<div class="dist-chart-header"><span class="dist-chart-name">Financial Services <span style="font-weight: 400; color: #6B7B8D;">(237 companies)</span></span><span class="dist-chart-stats">Mean 49.0 · SD 6.6 · Range 50.3</span></div>
<div class="dist-chart-track">
<div class="dist-chart-whisker" style="left: 27.9%; width: 50.3%;"></div>
<div class="dist-chart-cap" style="left: 27.9%;"></div>
<div class="dist-chart-cap" style="left: 78.1%;"></div>
<div class="dist-chart-box" style="left: 42.4%; width: 13.2%;"></div>
<div class="dist-chart-mean" style="left: 48.85%;"></div>
</div>
</div>

<div class="dist-chart-row">
<div class="dist-chart-header"><span class="dist-chart-name">Healthcare <span style="font-weight: 400; color: #6B7B8D;">(142 companies)</span></span><span class="dist-chart-stats">Mean 47.7 · SD 10.6 · Range 44.5</span></div>
<div class="dist-chart-track">
<div class="dist-chart-whisker" style="left: 26.8%; width: 44.5%;"></div>
<div class="dist-chart-cap" style="left: 26.8%;"></div>
<div class="dist-chart-cap" style="left: 71.1%;"></div>
<div class="dist-chart-box" style="left: 37.1%; width: 21.2%;"></div>
<div class="dist-chart-mean" style="left: 47.55%;"></div>
</div>
</div>

<div class="dist-chart-row">
<div class="dist-chart-header"><span class="dist-chart-name">Professional Services <span style="font-weight: 400; color: #6B7B8D;">(115 companies)</span></span><span class="dist-chart-stats">Mean 40.3 · SD 7.7 · Range 37.2</span></div>
<div class="dist-chart-track">
<div class="dist-chart-whisker" style="left: 22.2%; width: 37.2%;"></div>
<div class="dist-chart-cap" style="left: 22.2%;"></div>
<div class="dist-chart-cap" style="left: 59.2%;"></div>
<div class="dist-chart-box" style="left: 32.6%; width: 15.4%;"></div>
<div class="dist-chart-mean" style="left: 40.15%;"></div>
</div>
</div>

<div class="dist-chart-sep"></div>
<div style="font-size: 12px; color: #6B7B8D; margin-bottom: 8px;">Control industry</div>

<div class="dist-chart-row" style="margin-bottom: 0;">
<div class="dist-chart-header"><span class="dist-chart-name">Consumer Goods <span style="font-weight: 400; color: #6B7B8D;">(11 companies)</span></span><span class="dist-chart-stats">Mean 35.9 · SD 1.8 · Range 7.4</span></div>
<div class="dist-chart-track">
<div class="dist-chart-whisker" style="left: 33.7%; width: 7.4%;"></div>
<div class="dist-chart-cap" style="left: 33.7%;"></div>
<div class="dist-chart-cap" style="left: 40.9%;"></div>
<div class="dist-chart-box" style="left: 34.1%; width: 3.6%;"></div>
<div class="dist-chart-mean" style="left: 35.75%;"></div>
</div>
</div>

<div class="dist-chart-scale"><span>0</span><span>20</span><span>40</span><span>60</span><span>80</span><span>100</span></div>
</div>

Financial services spans 50 points (27.9 to 78.2). Healthcare spans 44.5. Professional services spans 37. Consumer goods -- an industry where AI rarely touches consequential decisions about individuals -- compresses into a 7-point band. The within-industry variation in financial services alone is three times larger than the gap between the financial services and construction industry averages.

Industries where AI touches consequential decisions -- lending, claims adjudication, hiring, prior authorization -- produce wide score dispersion. Industries where AI use is peripheral compress into narrow bands. The SIC code tells an underwriter the floor. It says nothing about where a specific company lands within that range.

## Governance is the differentiator

Of the five scoring dimensions, the governance gap produces the widest separation between companies that look similar on every other axis. The model checks for published AI ethics frameworks, board-level AI oversight disclosed in proxy statements, dedicated AI risk committees, and several other indicators in public filings.

<div style="margin: 32px 0; display: flex; gap: 16px; flex-wrap: wrap;">
<div style="flex: 1; min-width: 140px; padding: 24px; background: #0A2540; border-radius: 10px; text-align: center;">
<div style="font-size: 44px; font-weight: 700; color: #fff; line-height: 1.1;">37%</div>
<div style="font-size: 13px; color: rgba(255,255,255,0.6); margin-top: 6px;">Zero governance<br>indicators</div>
</div>
<div style="flex: 1; min-width: 140px; padding: 24px; background: #f8faf9; border: 1px solid #eee; border-radius: 10px; text-align: center;">
<div style="font-size: 44px; font-weight: 700; color: #F59E0B; line-height: 1.1;">34%</div>
<div style="font-size: 13px; color: #6B7B8D; margin-top: 6px;">One<br>indicator</div>
</div>
<div style="flex: 1; min-width: 140px; padding: 24px; background: #f8faf9; border: 1px solid #eee; border-radius: 10px; text-align: center;">
<div style="font-size: 44px; font-weight: 700; color: #00D4AA; line-height: 1.1;">7%</div>
<div style="font-size: 13px; color: #6B7B8D; margin-top: 6px;">Three or more<br>indicators</div>
</div>
</div>

37% of companies have zero detectable governance indicators. Another 34% have exactly one. Only 7% have three or more. The meaningful cut is binary: governance or none. A company with one indicator and a company with four are both making visible efforts -- something shows up in proxy statements or on their website. A company deploying AI in consequential decisions with nothing visible is a different risk category.

Within financial services alone, governance gap scores range from under 20 to above 75. That spread across a single dimension is wider than the entire composite score range in most control industries. At the 20% composite weight, governance alone can shift a company's total score by up to 12 points -- enough to move it across risk tiers.

The strongest governance signals come from proxy statements: board committee disclosures, published frameworks, dedicated oversight language. 10-K governance mentions often amount to standard language about risk management without evidence of AI-specific programs. Companies that govern AI tend to say so in the proxy. Companies that don't tend to rely on boilerplate.

The important caveat: a high governance gap score means the model can't find governance in public filings. It doesn't prove governance is absent internally. Some companies may have robust programs that aren't publicly disclosed. That matters for underwriting. If a company deploying AI in consequential decisions can't demonstrate governance in its public filings, that's a question worth asking.

## How an underwriter uses this today

Three things a casualty or D&O underwriter can do with this data right now.

**Add one question to the application.** "Does your board have formal oversight of AI-assisted decision-making?" Yes or no. That single question segments the book more effectively than industry classification. The governance distribution says 37% of companies will answer no (or won't be able to answer), and that group carries measurably higher modeled risk. The question costs nothing to add.

**Run the keyword search against your claims files.** The loss history is already in the system -- it's just not tagged as AI. The search terms: *algorithmic, automated decision, AI-assisted, model output.* Match those against EEOC dockets for hiring, CFPB complaints for lending, state enforcement for claims denial. Few if any carriers are running that query systematically against their casualty or D&O books today.

**Watch the high-exposure, low-loss-history quadrant.** Several large financial services and professional services firms score high on Decision Impact and Regulatory Surface but low on Loss History. The AI is deployed, the decisions are consequential, the regulatory surface exists -- but the enforcement actions and lawsuits haven't materialized yet. When they do (and the trajectory in algorithmic lending, AI hiring discrimination, and automated claims denial suggests they will), the carriers that asked the governance questions early will have segmented their books before the loss development forces them to.

For D&O specifically: the proxy statement is already on the underwriter's desk. The governance signals -- or the absence of them -- are in the document being read as part of the existing process. The Score just quantifies what's there.

## Healthcare leads, but the data model inflates it

Six of the top 10 companies by composite score are in healthcare. Expand to the top 20, and it's 12 of 20. Managed care companies account for most of them.

Part of the concentration reflects genuine exposure. AI-assisted claims denial is the most actively litigated area in AI liability right now. Several large health insurers face federal lawsuits alleging algorithmic coverage denials. CMS enforcement, state attorney general actions, and federal court dockets create a dense, well-documented public record that the model picks up.

Part of the concentration comes from the data model itself. Two of the 27 data sources -- FDA AI/ML device clearances and FDA MAUDE adverse events -- are healthcare-only. Those two sources contribute over 5 million data points that flow exclusively to roughly 10 companies. A bank denying a mortgage through an algorithm presents comparable liability risk to an insurer denying a claim through one. The public data on the insurer is just better documented.

The healthcare concentration is directionally correct -- managed care companies genuinely sit at the intersection of consequential AI decisions, vulnerable populations, and aggressive enforcement. But the degree of dominance in the rankings overstates the gap. Financial services companies with algorithmic lending and professional services firms with AI-driven hiring are under-represented relative to their actual exposure, because the public enforcement infrastructure around those decisions is thinner.

## The loss record is already in the system

The loss history dimension draws on federal litigation dockets, enforcement databases, FDA MAUDE adverse events, CFPB complaints, state attorney general actions, and the AI Incident Database. Over 95% of companies in the dataset score above the structural baseline, meaning documented signals exist beyond the industry-level prior the model assigns.

The claims aren't labeled "AI liability." They show up as EEOC enforcement actions for algorithmic hiring discrimination, CFPB complaints for automated lending decisions, FDA adverse event reports for clinical AI, state attorney general enforcement for claims denial systems. Each database tracks its own domain. Nobody is aggregating them into a loss signal for underwriting.

The exposure isn't hypothetical. The claims are already in the system. They're just not tagged.

---

The AI Liability Score measures the gap between AI exposure and governance across more than 600 public companies. The data shows that gap varies enormously within industries, that governance is the strongest differentiator, and that the public loss record is denser than the casualty market has accounted for. Closing the measurement gap between scoring and pricing requires developed loss data the market hasn't collected. The companies and enforcement records are public. The bridge to pricing is the work that comes next.

Individual scorecards at [score.breezyrisk.com](https://score.breezyrisk.com).

---

<p style="font-size: 14px; color: #6B7B8D; line-height: 1.6;"><strong style="color: #0A2540;">AI Liability Series</strong><br>Previous: <a href="/insights/ai-liability-risk-score/">Scoring AI Liability Risk</a> -- the methodology behind the AI Liability Score.</p>
