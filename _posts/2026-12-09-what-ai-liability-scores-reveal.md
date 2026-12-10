---
layout: post
published: true
title: "What 606 AI Liability Scores Reveal"
description: "The patterns in 606 AI Liability Scores show that governance, not industry classification, is the strongest differentiator for AI liability underwriting."
date: 2026-12-09
author: Joerg Proeve
category: "AI & Emerging Risks"
tags: [ai-liability]
read_time: "7 min read"
permalink: /insights/what-ai-liability-scores-reveal/
image: /assets/images/Blog-AI-Liability-607-Scores.webp
image_alt: "Data findings from 606 AI Liability Scores across 15 industries"
---

The AI Liability Score covers 606 US-listed companies across 15 industries, scored on five dimensions of AI liability exposure from 27 public data sources. Individual scorecards are at [score.breezyrisk.com](https://score.breezyrisk.com). The [previous article](/insights/ai-liability-risk-score/) walked through how the scoring works. This one looks at what the data shows across the full dataset.

If you rank industries by average score, the results confirm what you'd expect. Financial services and healthcare lead. Construction and agriculture sit at the bottom. That ranking is directionally correct. And it is the least interesting finding in the dataset.

The patterns that change how you would underwrite this risk live inside the industries, not between them.

## The industry averages are the wrong scoreboard

Financial services averages 49.0 on the composite score across 237 companies. Healthcare follows at 47.7 across 142. Professional services sits at 40.3 across 115. The remaining 12 industries cluster between 31 and 42. Cross-industry, the ranking looks like a straightforward gradient from "regulated and data-intensive" to "physical and low-tech."

<div style="overflow-x: auto; margin: 32px 0;">
<table style="width: 100%; border-collapse: collapse; font-size: 14px;">
<thead>
<tr style="background: #0A2540;">
<th style="text-align: left; padding: 10px 12px; color: #fff; font-weight: 600;">Industry</th>
<th style="text-align: right; padding: 10px 12px; color: #fff; font-weight: 600;">Mean</th>
<th style="text-align: right; padding: 10px 12px; color: #fff; font-weight: 600;">Min</th>
<th style="text-align: right; padding: 10px 12px; color: #fff; font-weight: 600;">Max</th>
<th style="text-align: right; padding: 10px 12px; color: #fff; font-weight: 600;">Range</th>
<th style="text-align: right; padding: 10px 12px; color: #fff; font-weight: 600;">N</th>
</tr>
</thead>
<tbody>
<tr style="border-bottom: 1px solid #eee; background: rgba(0,212,170,0.04);">
<td style="padding: 10px 12px; font-weight: 500; color: #0A2540;">Financial Services</td>
<td style="padding: 10px 12px; text-align: right; color: #0A2540; font-weight: 600;">49.0</td>
<td style="padding: 10px 12px; text-align: right; color: #6B7B8D;">27.9</td>
<td style="padding: 10px 12px; text-align: right; color: #6B7B8D;">78.2</td>
<td style="padding: 10px 12px; text-align: right; color: #DC2626; font-weight: 600;">50.3</td>
<td style="padding: 10px 12px; text-align: right; color: #6B7B8D;">237</td>
</tr>
<tr style="border-bottom: 1px solid #eee;">
<td style="padding: 10px 12px; font-weight: 500; color: #0A2540;">Healthcare</td>
<td style="padding: 10px 12px; text-align: right; color: #0A2540; font-weight: 600;">47.7</td>
<td style="padding: 10px 12px; text-align: right; color: #6B7B8D;">26.8</td>
<td style="padding: 10px 12px; text-align: right; color: #6B7B8D;">71.3</td>
<td style="padding: 10px 12px; text-align: right; color: #DC2626; font-weight: 600;">44.5</td>
<td style="padding: 10px 12px; text-align: right; color: #6B7B8D;">142</td>
</tr>
<tr style="border-bottom: 1px solid #eee; background: rgba(0,212,170,0.04);">
<td style="padding: 10px 12px; font-weight: 500; color: #0A2540;">Real Estate</td>
<td style="padding: 10px 12px; text-align: right; color: #0A2540; font-weight: 600;">41.2</td>
<td style="padding: 10px 12px; text-align: right; color: #6B7B8D;">34.5</td>
<td style="padding: 10px 12px; text-align: right; color: #6B7B8D;">48.9</td>
<td style="padding: 10px 12px; text-align: right; color: #6B7B8D;">14.4</td>
<td style="padding: 10px 12px; text-align: right; color: #6B7B8D;">10</td>
</tr>
<tr style="border-bottom: 1px solid #eee;">
<td style="padding: 10px 12px; font-weight: 500; color: #0A2540;">Professional Services</td>
<td style="padding: 10px 12px; text-align: right; color: #0A2540; font-weight: 600;">40.3</td>
<td style="padding: 10px 12px; text-align: right; color: #6B7B8D;">22.2</td>
<td style="padding: 10px 12px; text-align: right; color: #6B7B8D;">59.4</td>
<td style="padding: 10px 12px; text-align: right; color: #F59E0B; font-weight: 600;">37.2</td>
<td style="padding: 10px 12px; text-align: right; color: #6B7B8D;">115</td>
</tr>
<tr style="border-bottom: 1px solid #eee; background: rgba(0,212,170,0.04);">
<td style="padding: 10px 12px; font-weight: 500; color: #0A2540;">Transportation</td>
<td style="padding: 10px 12px; text-align: right; color: #0A2540; font-weight: 600;">40.3</td>
<td style="padding: 10px 12px; text-align: right; color: #6B7B8D;">32.1</td>
<td style="padding: 10px 12px; text-align: right; color: #6B7B8D;">47.4</td>
<td style="padding: 10px 12px; text-align: right; color: #6B7B8D;">15.3</td>
<td style="padding: 10px 12px; text-align: right; color: #6B7B8D;">13</td>
</tr>
<tr style="border-bottom: 1px solid #eee;">
<td style="padding: 10px 12px; font-weight: 500; color: #0A2540;">Hospitality</td>
<td style="padding: 10px 12px; text-align: right; color: #0A2540; font-weight: 600;">39.3</td>
<td style="padding: 10px 12px; text-align: right; color: #6B7B8D;">34.2</td>
<td style="padding: 10px 12px; text-align: right; color: #6B7B8D;">45.6</td>
<td style="padding: 10px 12px; text-align: right; color: #6B7B8D;">11.4</td>
<td style="padding: 10px 12px; text-align: right; color: #6B7B8D;">10</td>
</tr>
<tr style="border-bottom: 1px solid #eee; background: rgba(0,212,170,0.04);">
<td style="padding: 10px 12px; font-weight: 500; color: #0A2540;">Retail</td>
<td style="padding: 10px 12px; text-align: right; color: #0A2540; font-weight: 600;">36.7</td>
<td style="padding: 10px 12px; text-align: right; color: #6B7B8D;">30.2</td>
<td style="padding: 10px 12px; text-align: right; color: #6B7B8D;">42.2</td>
<td style="padding: 10px 12px; text-align: right; color: #6B7B8D;">12.0</td>
<td style="padding: 10px 12px; text-align: right; color: #6B7B8D;">10</td>
</tr>
<tr style="border-bottom: 1px solid #eee;">
<td style="padding: 10px 12px; font-weight: 500; color: #0A2540;">Consumer Goods</td>
<td style="padding: 10px 12px; text-align: right; color: #0A2540; font-weight: 600;">35.9</td>
<td style="padding: 10px 12px; text-align: right; color: #6B7B8D;">33.7</td>
<td style="padding: 10px 12px; text-align: right; color: #6B7B8D;">41.1</td>
<td style="padding: 10px 12px; text-align: right; color: #6B7B8D;">7.4</td>
<td style="padding: 10px 12px; text-align: right; color: #6B7B8D;">11</td>
</tr>
<tr style="border-bottom: 1px solid #eee; background: rgba(0,212,170,0.04);">
<td style="padding: 10px 12px; font-weight: 500; color: #0A2540;">Food Processing</td>
<td style="padding: 10px 12px; text-align: right; color: #0A2540; font-weight: 600;">35.4</td>
<td style="padding: 10px 12px; text-align: right; color: #6B7B8D;">29.2</td>
<td style="padding: 10px 12px; text-align: right; color: #6B7B8D;">37.9</td>
<td style="padding: 10px 12px; text-align: right; color: #6B7B8D;">8.7</td>
<td style="padding: 10px 12px; text-align: right; color: #6B7B8D;">5</td>
</tr>
<tr style="border-bottom: 1px solid #eee;">
<td style="padding: 10px 12px; font-weight: 500; color: #0A2540;">Utilities</td>
<td style="padding: 10px 12px; text-align: right; color: #0A2540; font-weight: 600;">34.4</td>
<td style="padding: 10px 12px; text-align: right; color: #6B7B8D;">32.0</td>
<td style="padding: 10px 12px; text-align: right; color: #6B7B8D;">40.6</td>
<td style="padding: 10px 12px; text-align: right; color: #6B7B8D;">8.6</td>
<td style="padding: 10px 12px; text-align: right; color: #6B7B8D;">10</td>
</tr>
<tr style="border-bottom: 1px solid #eee; background: rgba(0,212,170,0.04);">
<td style="padding: 10px 12px; font-weight: 500; color: #0A2540;">Environmental Services</td>
<td style="padding: 10px 12px; text-align: right; color: #0A2540; font-weight: 600;">34.3</td>
<td style="padding: 10px 12px; text-align: right; color: #6B7B8D;">31.7</td>
<td style="padding: 10px 12px; text-align: right; color: #6B7B8D;">37.2</td>
<td style="padding: 10px 12px; text-align: right; color: #6B7B8D;">5.5</td>
<td style="padding: 10px 12px; text-align: right; color: #6B7B8D;">5</td>
</tr>
<tr style="border-bottom: 1px solid #eee;">
<td style="padding: 10px 12px; font-weight: 500; color: #0A2540;">Agriculture</td>
<td style="padding: 10px 12px; text-align: right; color: #0A2540; font-weight: 600;">34.1</td>
<td style="padding: 10px 12px; text-align: right; color: #6B7B8D;">31.8</td>
<td style="padding: 10px 12px; text-align: right; color: #6B7B8D;">37.7</td>
<td style="padding: 10px 12px; text-align: right; color: #6B7B8D;">5.9</td>
<td style="padding: 10px 12px; text-align: right; color: #6B7B8D;">5</td>
</tr>
<tr style="border-bottom: 1px solid #eee; background: rgba(0,212,170,0.04);">
<td style="padding: 10px 12px; font-weight: 500; color: #0A2540;">Manufacturing</td>
<td style="padding: 10px 12px; text-align: right; color: #0A2540; font-weight: 600;">33.1</td>
<td style="padding: 10px 12px; text-align: right; color: #6B7B8D;">24.7</td>
<td style="padding: 10px 12px; text-align: right; color: #6B7B8D;">43.5</td>
<td style="padding: 10px 12px; text-align: right; color: #6B7B8D;">18.8</td>
<td style="padding: 10px 12px; text-align: right; color: #6B7B8D;">18</td>
</tr>
<tr style="border-bottom: 1px solid #eee;">
<td style="padding: 10px 12px; font-weight: 500; color: #0A2540;">Energy</td>
<td style="padding: 10px 12px; text-align: right; color: #0A2540; font-weight: 600;">32.8</td>
<td style="padding: 10px 12px; text-align: right; color: #6B7B8D;">28.4</td>
<td style="padding: 10px 12px; text-align: right; color: #6B7B8D;">36.6</td>
<td style="padding: 10px 12px; text-align: right; color: #6B7B8D;">8.2</td>
<td style="padding: 10px 12px; text-align: right; color: #6B7B8D;">10</td>
</tr>
<tr style="background: rgba(0,212,170,0.04);">
<td style="padding: 10px 12px; font-weight: 500; color: #0A2540;">Construction</td>
<td style="padding: 10px 12px; text-align: right; color: #0A2540; font-weight: 600;">31.5</td>
<td style="padding: 10px 12px; text-align: right; color: #6B7B8D;">25.6</td>
<td style="padding: 10px 12px; text-align: right; color: #6B7B8D;">36.0</td>
<td style="padding: 10px 12px; text-align: right; color: #6B7B8D;">10.4</td>
<td style="padding: 10px 12px; text-align: right; color: #6B7B8D;">5</td>
</tr>
</tbody>
</table>
</div>

The averages hide what matters. Financial services spans 50 points across its 237 companies. Healthcare spans 44.5. Consumer goods spans 7.4. The within-industry variation in financial services alone is three times larger than the gap between the financial services and construction industry averages (17.5 points).

Industries where AI touches consequential decisions -- lending, claims adjudication, hiring, prior authorization -- produce wide score dispersion. Industries where AI use is peripheral compress into narrow bands. The SIC code tells an underwriter the floor. It says nothing about where a specific company lands within that range.

## Healthcare dominates the top

Six of the top 10 companies by composite score are in healthcare. Expand to the top 20, and it's 12 of 20. Managed care companies account for most of them.

Part of the concentration reflects genuine exposure. AI-assisted claims denial is the most actively litigated area in AI liability right now. Several large health insurers face federal lawsuits alleging algorithmic coverage denials. CMS enforcement, state attorney general actions, and federal court dockets create a dense public record for managed care companies that the model picks up. FDA-regulated medical devices create a parallel audit trail -- the FDA's list of AI/ML-enabled devices now includes hundreds of cleared algorithms, and the MAUDE adverse event database captures the incidents.

Part of the concentration comes from the data model itself. Two of the 27 data sources -- FDA AI/ML device clearances and FDA MAUDE adverse events -- are healthcare-only. Those two sources contribute over 5 million data points that flow exclusively to roughly 10 companies. A bank denying a mortgage through an algorithm presents comparable liability risk to an insurer denying a claim through one. The public data on the insurer is just better documented.

The healthcare concentration is directionally correct. Managed care companies genuinely sit at the intersection of consequential AI decisions, vulnerable populations, and aggressive enforcement. But the degree of dominance in the rankings overstates the gap. Financial services companies with algorithmic lending and professional services firms with AI-driven hiring are under-represented in the top rankings relative to their actual exposure, because the public enforcement infrastructure around those decisions is less developed.

## Governance is binary

Of the five scoring dimensions, the governance gap produces the widest separation between companies that look similar on every other axis. The model checks for published AI ethics frameworks, board-level AI oversight disclosed in proxy statements, dedicated AI risk committees, and several other indicators in public filings.

The distribution is stark.

<div style="margin: 32px 0; padding: 28px; background: #f8faf9; border-radius: 10px;">
<div style="font-size: 13px; font-weight: 700; color: #0A2540; text-transform: uppercase; letter-spacing: 0.05em; margin-bottom: 20px;">Governance Indicator Distribution <span style="font-weight: 400; text-transform: none; color: #6B7B8D;">(% of 606 companies)</span></div>
<div style="display: flex; height: 36px; border-radius: 6px; overflow: hidden; margin-bottom: 16px;">
<div style="width: 37%; background: #0A2540; display: flex; align-items: center; justify-content: center; color: #fff; font-size: 13px; font-weight: 600;">37%</div>
<div style="width: 34%; background: #F59E0B; display: flex; align-items: center; justify-content: center; color: #0A2540; font-size: 13px; font-weight: 600;">34%</div>
<div style="width: 22%; background: #6B7B8D; display: flex; align-items: center; justify-content: center; color: #fff; font-size: 13px; font-weight: 600;">22%</div>
<div style="width: 7%; background: #00D4AA; display: flex; align-items: center; justify-content: center; color: #0A2540; font-size: 13px; font-weight: 600;">7%</div>
</div>
<div style="display: flex; font-size: 12px; color: #6B7B8D; line-height: 1.4;">
<div style="width: 37%; padding-right: 8px;"><span style="display: inline-block; width: 10px; height: 10px; background: #0A2540; border-radius: 2px; margin-right: 4px; vertical-align: middle;"></span>Zero indicators</div>
<div style="width: 34%; padding-right: 8px;"><span style="display: inline-block; width: 10px; height: 10px; background: #F59E0B; border-radius: 2px; margin-right: 4px; vertical-align: middle;"></span>One indicator</div>
<div style="width: 22%; padding-right: 8px;"><span style="display: inline-block; width: 10px; height: 10px; background: #6B7B8D; border-radius: 2px; margin-right: 4px; vertical-align: middle;"></span>Two indicators</div>
<div style="width: 7%;"><span style="display: inline-block; width: 10px; height: 10px; background: #00D4AA; border-radius: 2px; margin-right: 4px; vertical-align: middle;"></span>Three+</div>
</div>
</div>

37% of companies show zero detectable governance indicators. Another 34% show exactly one. 22% have two. Only 7% have three or more. The meaningful underwriting question here is binary: does the company have governance, or doesn't it? A company with one indicator and a company with four are both making visible efforts -- something addressable shows up in proxy statements or on their websites. A company with zero is a different risk category entirely.

Within financial services alone, governance gap scores range from under 20 to above 75. That spread across a single dimension is wider than the entire composite score range in most of the control industries. At the 20% composite weight, governance alone can shift a company's total score by up to 12 points -- enough to move it across risk tiers.

The strongest governance signals come from proxy statements: board committee disclosures, published frameworks, dedicated oversight language. 10-K governance mentions, by contrast, often amount to standard language about risk management without evidence of AI-specific programs. Companies that govern AI tend to say so in the proxy. Companies that don't tend to rely on boilerplate.

The important caveat, carried forward from the methodology article: a high governance gap score means the model can't find governance in public filings. It doesn't prove governance is absent internally. Some companies may have robust programs that aren't publicly disclosed. That matters for underwriting. If a company deploying AI in consequential decisions can't demonstrate governance in its public filings, that's a question the application needs to ask.

## The public loss record is denser than the market assumes

The loss history dimension draws on federal litigation dockets, enforcement databases, FDA MAUDE adverse events, CFPB complaints, state attorney general actions, and the AI Incident Database. Over 95% of companies in the dataset score above the structural baseline on this dimension, meaning documented signals exist beyond the industry-level prior the model assigns.

The claims aren't labeled "AI liability." That's part of why the market underestimates the existing record. They show up as EEOC enforcement actions for algorithmic hiring discrimination. CFPB complaints for automated lending decisions. FDA adverse event reports for clinical AI and diagnostic algorithms. State attorney general enforcement for claims denial systems. Each enforcement database tracks its own domain. Nobody is aggregating them into a unified loss signal for underwriting purposes.

The pattern worth watching is what I'd call latent risk: companies with high Decision Impact scores and limited loss history. The AI is deployed, the decisions are consequential, the regulatory surface exists, but the documented claims haven't materialized. Several large financial services and professional services firms sit in this space -- deploying AI in lending, hiring, and advisory decisions with meaningful regulatory exposure, while their loss history scores stay low because the enforcement and litigation record hasn't caught up yet.

That gap between exposure and documented loss is where the next wave of claims will originate.

## What this means for carriers writing casualty today

Industry classification is a starting point for AI liability risk segmentation, not an endpoint. A casualty underwriter using SIC code as a primary risk differentiator captures the floor but misses the within-industry variation that separates a 28 from a 78 in financial services.

Governance is the highest-leverage underwriting variable and the least commonly asked question on casualty applications. The binary distribution -- most companies either have visible governance or don't -- means even a simple yes/no question about board-level AI oversight would materially improve risk selection. The question barely costs anything to add. The separation it produces is larger than any industry-level adjustment.

The loss history already exists in public records. It's sitting in EEOC dockets, CFPB databases, FDA MAUDE, and state enforcement actions, waiting to be matched to policies. The search terms exist -- algorithmic, automated decision, AI-assisted, model output. Few if any carriers are running that query systematically against their casualty books.

And the companies in the high-exposure, low-loss-history quadrant are where the claims haven't arrived yet. They're deploying AI in consequential decisions today, in industries with active regulatory scrutiny, without the enforcement action or lawsuit that creates a claims file. When those claims arrive -- and the enforcement trajectory in algorithmic lending, AI hiring discrimination, and automated claims denial suggests they will -- the carriers that asked the governance questions early will have segmented their books before the loss development forces them to.

---

The AI Liability Score measures the gap between AI exposure and governance across 606 public companies. The data shows that gap varies enormously within industries, that governance is the strongest differentiator, and that the public loss record is denser than the casualty market has accounted for.

Closing the measurement gap between scoring and pricing requires developed loss data the market hasn't collected. The companies and enforcement records are public. The bridge between scoring and pricing is the work that comes next.

Individual scorecards at [score.breezyrisk.com](https://score.breezyrisk.com).

---

<p style="font-size: 14px; color: #6B7B8D; line-height: 1.6;"><strong style="color: #0A2540;">AI Liability Series</strong><br>Previous: <a href="/insights/ai-liability-risk-score/">Scoring AI Liability Risk</a> -- the methodology behind the AI Liability Score.</p>
