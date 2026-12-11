---
layout: post
published: true
title: "Fifty Thousand Policies and One Question"
card_title: "Fifty Thousand Policies"
description: "Why insurers need to measure AI exposure across their existing book, not just underwrite it one account at a time. A portfolio segmentation framework built from data carriers already have."
date: 2026-12-11
author: Joerg Proeve
category: "AI & Emerging Risks"
tags: [ai-liability, reinsurance, underwriting]
read_time: "8 min read"
permalink: /insights/fifty-thousand-policies-and-one-question/
image: /assets/images/Blog-Fifty-Thousand-Policies.png
image_alt: "AI liability portfolio segmentation framework for insurance carriers"
faq:
  - question: "How can insurance carriers measure AI liability exposure across an existing book?"
    answer: "Carriers can segment their portfolio along three dimensions using data they already have: industry and function (which insureds operate in sectors where AI affects consequential decisions), deployment intensity (company size and technology spend as proxies for AI adoption), and AI governance relative to exposure (public signals like board oversight, audit committee disclosures, and regulatory actions). This produces a directional portfolio triage, not an actuarial-grade score, but enough to identify where AI exposure concentrates."
  - question: "Why can't individual risk assessment solve the portfolio-level AI exposure problem?"
    answer: "Individual underwriting works for new and renewal business, but a carrier with 50,000 professional liability policies in force cannot re-underwrite each one for AI risk. Most policies were bound before AI deployment was widespread, and the underwriting files contain industry classification and financials but nothing about AI tools, oversight, or governance. Self-reported AI data also faces credibility challenges — the Cloud Security Alliance found that 45% of employees use undeclared AI on corporate devices."
  - question: "What is the reinsurer question on AI liability that carriers need to prepare for?"
    answer: "Reinsurers are beginning to ask carriers what percentage of their professional liability and E&O book involves insureds that use AI in consequential decisions — clinical decisions in healthcare, credit decisioning in financial services, legal research at law firms. For a carrier with $400M in professional liability premium, if 15% involves consequential AI use, that is $60M in premium where AI loss exposure is completely unquantified. The cyber insurance market went through the same progression: reinsurers asked about silent cyber exposure, then added data requirements to treaty renewals."
---

A chief risk officer at a carrier gets a call from his reinsurer ahead of the January treaty renewal. This question is new: what percentage of your professional liability and E&O book involves insureds that use AI in consequential decisions?

The CRO's first instinct is to treat this as a binary question. Which companies in his portfolio use AI, and which don't? But binary is too simplistic. AI use is becoming so widespread across professional services: law firms use it for research and document drafting, accounting firms run it on audits and tax filings, financial advisors rely on it for portfolio analysis. The question that matters is whether the insured uses AI in ways that change his liability profile, and if so, by how much.

It is a portfolio differentiation problem, and -- as of today -- most carriers have no systematic way to measure it across their books.

## Why individual risk assessment doesn't solve the portfolio problem

Carriers are good at assessing the risk of an individual company. The underwriting process is optimized around it. Add questions to the application, require attestations, review governance documents, check third-party data sources, ...

For AI, the equivalent would be to ask which tools are deployed in which functions, with what oversight, what training data, and what output verification processes.

Cyber did it that way. Now, cyber questionnaires easily run 50 or even 100 questions. This process works because the underwriter is evaluating one risk at a time, with the insured's and the broker's cooperation, using data the insured can provide at bind.

The chief risk officer's problem, however, is different: the carrier has 50,000 professional liability policies in force. Most of these policies were bound five or even ten years ago, before AI was a thing. The underwriting files contain industry classification, revenue, employee count, loss runs, and some financial data. They certainly don't contain which AI tools the insured deployed, in which functions, and with what oversight.

Self-reporting this data has a problem. In cyber insurance, I learned that there is often a significant gap between the cyber application and what the company actually does in practice. Back in 2022, Travelers sued an insured for allegedly misrepresenting its use of MFA on the application; the parties later agreed to rescind the policy. My take is that AI governance self-reporting would face similar credibility challenges, possibly worse. Why? AI use is much harder to audit than MFA deployment. Many companies don't even have centralized visibility into which AI tools their employees use. (The Cloud Security Alliance's ["AI Insurability Gap" report](https://labs.cloudsecurityalliance.org/research/csa-research-note-ai-insurability-gap-20260930-csa-styled/) (September 2026) found that 45% of employees use undeclared AI on corporate devices, and two-thirds of that usage goes through personal accounts invisible to IT.)

<div style="border-left: 4px solid #00D4AA; padding: 24px 28px; background: rgba(0, 212, 170, 0.06); border-radius: 0 8px 8px 0; margin: 40px 0;">
<div style="font-size: 20px; font-weight: 600; line-height: 1.5; color: #0A2540;">The per-firm approach is necessary for underwriting individual risks going forward. For the portfolio question the CRO needs to answer before the January renewal, it is insufficient.</div>
</div>

## What the portfolio question actually looks like

First, let me clarify something. The goal of this framework is to build a directional view of where AI exposure concentrates in an existing portfolio, identify the segments with the highest probable AI exposure, and prioritize where the carrier needs more information. That is a different problem than scoring individual firms, and so it requires different tools. I am not claiming you can produce an actuarial-grade AI risk score from public data alone. However, you can produce a portfolio triage that tells you where to look first.

To understand the AI exposure concentration across the book, a carrier needs to segment along at least the following three dimensions:

<div style="margin: 32px 0; display: grid; grid-template-columns: repeat(3, 1fr); gap: 20px;" class="dim-grid-50k">
<style>.dim-grid-50k { grid-template-columns: repeat(3, 1fr) !important; } @media (max-width: 768px) { .dim-grid-50k { grid-template-columns: 1fr !important; } }</style>
<div style="border: 1px solid #e5e7eb; border-radius: 8px; overflow: hidden;">
<div style="padding: 14px 18px 10px; display: flex; align-items: center; gap: 10px;">
<div style="width: 36px; height: 36px; border-radius: 8px; background: #ECFDF5; color: #059669; display: flex; align-items: center; justify-content: center; font-size: 18px; flex-shrink: 0;">&#9881;</div>
<div style="font-size: 14px; font-weight: 700; color: #0A2540; line-height: 1.3;">Industry &amp; Function</div>
</div>
<div style="padding: 0 18px 16px;">
<div style="font-size: 12.5px; color: #6B7B8D; font-style: italic; margin-bottom: 12px; line-height: 1.4;">Where does AI use create third-party liability?</div>
<div style="font-size: 12.5px; color: #374151; line-height: 1.6;">Healthcare: diagnostics, treatment recommendations. Legal: research, document drafting, due diligence. Financial services: credit decisioning, portfolio analysis. HR/staffing: candidate screening, resume filtering.</div>
</div>
</div>
<div style="border: 1px solid #e5e7eb; border-radius: 8px; overflow: hidden;">
<div style="padding: 14px 18px 10px; display: flex; align-items: center; gap: 10px;">
<div style="width: 36px; height: 36px; border-radius: 8px; background: #EFF6FF; color: #2563EB; display: flex; align-items: center; justify-content: center; font-size: 18px; flex-shrink: 0;">&#9650;</div>
<div style="font-size: 14px; font-weight: 700; color: #0A2540; line-height: 1.3;">Deployment Intensity</div>
</div>
<div style="padding: 0 18px 16px;">
<div style="font-size: 12.5px; color: #6B7B8D; font-style: italic; margin-bottom: 12px; line-height: 1.4;">How much AI sits between the professional and the client?</div>
<div style="font-size: 12.5px; color: #374151; line-height: 1.6;">Employee count, revenue as rough proxies. Tech spending in SEC filings. Industry adoption surveys. Separates 10,000-person firm from 50-person practice.</div>
</div>
</div>
<div style="border: 1px solid #e5e7eb; border-radius: 8px; overflow: hidden;">
<div style="padding: 14px 18px 10px; display: flex; align-items: center; gap: 10px;">
<div style="width: 36px; height: 36px; border-radius: 8px; background: #FFF7ED; color: #D97706; display: flex; align-items: center; justify-content: center; font-size: 18px; flex-shrink: 0;">&#9632;</div>
<div style="font-size: 14px; font-weight: 700; color: #0A2540; line-height: 1.3;">AI Governance Relative to Exposure</div>
</div>
<div style="padding: 0 18px 16px;">
<div style="font-size: 12.5px; color: #6B7B8D; font-style: italic; margin-bottom: 12px; line-height: 1.4;">Is oversight proportionate to deployment?</div>
<div style="font-size: 12.5px; color: #374151; line-height: 1.6;">AI policies, output verification processes. Incident tracking, board oversight. Public cos.: SEC filings, proxy statements. Mid-market: available only at renewal.</div>
</div>
</div>
</div>

<div style="display: grid; grid-template-columns: repeat(3, 1fr); gap: 16px; margin: 0 0 32px;" class="avail-grid-50k">
<style>.avail-grid-50k { grid-template-columns: repeat(3, 1fr) !important; } @media (max-width: 768px) { .avail-grid-50k { grid-template-columns: 1fr !important; } }</style>
<div style="padding: 10px 16px; border-radius: 6px; font-size: 12px; line-height: 1.4; background: #F0FDF4; color: #166534; border: 1px solid #BBF7D0;"><strong style="display: block; margin-bottom: 2px;">Available today</strong>Industry classification and company size already in underwriting files. No new data needed.</div>
<div style="padding: 10px 16px; border-radius: 6px; font-size: 12px; line-height: 1.4; background: #FFF7ED; color: #92400E; border: 1px solid #FED7AA;"><strong style="display: block; margin-bottom: 2px;">Directional signals</strong>SEC filings and industry surveys provide rough deployment proxies for larger accounts.</div>
<div style="padding: 10px 16px; border-radius: 6px; font-size: 12px; line-height: 1.4; background: #FEF2F2; color: #991B1B; border: 1px solid #FECACA;"><strong style="display: block; margin-bottom: 2px;">Hardest to get</strong>Governance data for private and mid-market companies. Comes through renewal applications over time.</div>
</div>

**Industry and function.** A law firm using AI for legal research has a very different exposure profile than a hospital system using AI for diagnostic support or a financial services firm using AI for credit decisioning. All three sit in the carrier's casualty book. The AI-augmented failure mode is different for each.

The law firm's risk is fabricated output (the hallucinated case citation that leads to sanctions).

The hospital's risk is a clinical decision influenced by a flawed algorithm.

The financial services firm's risk is systematic bias in lending or underwriting decisions that triggers regulatory enforcement.

Same peril code in the claims system, but a very different underlying exposure.

Industry classification codes don't tell you which business functions use AI, and a "financial services" classification covers everything from hedge funds to community banks. But industry classification is the most available segmentation tool, and it already exists in the underwriting data. The carrier doesn't need to collect new data to start. It needs to map out which industry segments are deploying AI in functions that create third-party liability.

**Deployment intensity.** Two companies in the same industry may use AI at very different scales. A 500-person law firm that has rolled out AI-assisted research tools to every associate has a different exposure than a 500-person firm where three partners occasionally use a chatbot for brainstorming. How many client-facing or patient-facing decisions involve AI output, and how much human oversight sits between the AI output and the final work product? Those are the variables that matter.

Deployment intensity is the hardest dimension to measure from the outside, but it isn't invisible. Employee count and revenue are rough proxies. Technology spending disclosures in SEC filings provide signals for public companies. Some industry surveys publish adoption rates by sector. None of this tells you exactly which AI tools a specific company uses. All of it together is directional enough to separate a 10,000-employee financial services firm from a 50-person accounting practice.

**AI governance relative to exposure.** A company using AI heavily with solid governance (e.g., documented policies, output verification requirements, incident tracking, board-level oversight) is a very different risk than a company using AI moderately with no governance at all.

When a new technology risk appears, the underwriting instinct is to penalize its use broadly. Exclude it, or surcharge for it. Cyber taught us a different lesson: you need to differentiate between governed and ungoverned deployment. The insured with a tested cyber incident response plan and segmented networks was a much better risk than the insured without, regardless of industry. The same logic applies to AI. The company that can demonstrate credible oversight is a better risk than the company that can't, even if both deploy AI at comparable scale.

Governance is the dimension that matters most for individual risk differentiation. For portfolio segmentation, though, it's the hardest to get. Public companies disclose governance posture in SEC filings and proxy statements. For the mid-market and private companies that make up most of a carrier's professional liability book, that data doesn't exist in public form. For those companies, it only comes in through the application at renewal -- which is why the per-firm questionnaire still matters for enriching the portfolio view over time, even though it can't solve the portfolio problem retroactively.

## The portfolio view in practice

The three dimensions above translate into a segmentation that a carrier can build from existing data. Take a professional liability book and sort it by industry, company size, and whatever governance or litigation signals are available:

<style>
.seg-tbl-50k { width: 100%; border-collapse: collapse; margin: 28px 0 0 !important; }
.seg-tbl-50k thead th { font-size: 14px; font-weight: 700; text-transform: uppercase; letter-spacing: 0.05em; color: #fff; text-align: left; padding: 12px 14px; background: #0A2540; border-bottom: none; }
.seg-tbl-50k thead th:first-child { width: 22%; }
.seg-tbl-50k thead th:nth-child(2) { width: 44%; }
.seg-tbl-50k thead th:nth-child(3) { width: 34%; }
.seg-tbl-50k tbody tr { border-bottom: 1px solid #e5e7eb; }
.seg-tbl-50k tbody tr:last-child { border-bottom: none; }
.seg-tbl-50k tbody td { font-size: 14px; color: #555; line-height: 1.5; padding: 12px 14px; vertical-align: top; }
.seg-tbl-50k .seg-name { font-weight: 600; color: #0A2540; }
.seg-tbl-50k .priority-high { border-left: 3px solid #EF4444; }
.seg-tbl-50k .priority-med { border-left: 3px solid #F59E0B; }
.seg-tbl-50k .priority-low { border-left: 3px solid #00D4AA; }
</style>
<table class="seg-tbl-50k">
<thead><tr><th>Segment</th><th>AI Exposure Indicators</th><th>Carrier Response</th></tr></thead>
<tbody>
<tr class="priority-high"><td><span class="seg-name">Healthcare</span><br>(large, 1,000+ employees)</td><td>Clinical decision support, diagnostic tools, treatment recommendations. Active FDA guidance.</td><td>Highest priority for exposure review. Assess AI deployment at next renewal.</td></tr>
<tr class="priority-high"><td><span class="seg-name">Legal services</span><br>(large and mid-sized firms)</td><td>Research, document drafting, due diligence. Hallucination incidents already in case law.</td><td>Review professional liability terms. Add AI governance questions at renewal.</td></tr>
<tr class="priority-med"><td><span class="seg-name">Financial services</span><br>(banks, wealth managers, lenders)</td><td>Credit decisioning, portfolio analysis, customer advice. Regulatory scrutiny of algorithmic decision-making (SR 11-7).</td><td>Examine algorithmic decision oversight. Monitor regulatory enforcement.</td></tr>
<tr class="priority-med"><td><span class="seg-name">HR technology &amp; staffing</span></td><td>Candidate screening, resume filtering. EEOC and state AG enforcement actions in progress.</td><td>Monitor EPL book. Flag accounts with AI-screening vendor relationships.</td></tr>
<tr class="priority-low"><td><span class="seg-name">Lower-exposure industries</span></td><td>Limited evidence of consequential AI deployment in client-facing or regulated functions.</td><td>Monitor adoption trends. Revisit at next annual portfolio review.</td></tr>
</tbody>
</table>
<p style="margin-top: 6px !important; margin-bottom: 24px !important;">This table is illustrative. Every carrier's book is different.</p>
<p style="margin-bottom: 10px !important;">This segmentation exercise serves four different functions within the carrier:</p>
<ul style="margin-top: 0 !important; line-height: 1.5;">
<li style="margin-bottom: 4px;"><strong>Underwriting:</strong> Identify which accounts need additional AI-related questions at renewal.</li>
<li style="margin-bottom: 4px;"><strong>Actuarial:</strong> Know which segments to monitor for emerging claims frequency and severity.</li>
<li style="margin-bottom: 4px;"><strong>Portfolio management:</strong> Estimate exposure concentration and accumulation risk.</li>
<li style="margin-bottom: 0;"><strong>Reinsurance:</strong> Communicate to the treaty reinsurer what the carrier knows, what it's measuring, and where the remaining uncertainty sits.</li>
</ul>

## A portfolio governance parallel

When I designed the governance framework for a large carrier's technology portfolio, the structural problem was similar. You cannot evaluate over 100 technology initiatives, one by one, with equal rigor. The portfolio is too large and the information too unevenly distributed. What you need here is a prioritization framework: criteria that sort initiatives into tiers based on how much risk and capital they carry. The high-risk, high-spend initiatives get the deepest review. The smaller, well-understood, low-risk initiatives get a lighter touch.

The same logic applies for AI liability. The carrier that knows which 5,000 of its 50,000 policies sit in the highest AI-exposure segment is in a fundamentally better position than the carrier that treats the entire book as undifferentiated.

## How cyber carriers got here first

Cyber went through this already. AI is at an earlier stage of the same progression.

For cyber, the first step was industry and size segmentation. Healthcare and financial services were higher-exposure industries. Larger companies had more attack surface and more sensitive data. This obviously crude segmentation drove initial pricing differentiation years before any external risk scoring tools even existed. A healthcare system paid more for cyber coverage than a manufacturing company simply because of industry classification.

Then came external risk scoring. BitSight and SecurityScorecard, both founded in the 2011-2013 period, gave carriers a way to differentiate cyber risk within segments. Two healthcare companies of similar size might have very different security postures visible from outside: open ports, patch cadence, email authentication, compromised credentials. The external score filled the within-segment gap that industry classification left open.

<div style="border-left: 4px solid #00D4AA; padding: 24px 28px; background: rgba(0, 212, 170, 0.06); border-radius: 0 8px 8px 0; margin: 40px 0;">
<div style="font-size: 20px; font-weight: 600; line-height: 1.5; color: #0A2540;">Segment first, then score.</div>
</div>

That's the sequence. No carrier started by scoring every individual policy. The carrier needed to know which segment of the book to look at before it made sense to invest in granular risk assessment.

Pressure from reinsurers accelerated both steps. They started asking about cyber exposure in the GL and property books around 2017. I watched this play out first from the carrier and then from the MGA side. This question was uncomfortable because it revealed a data gap, but -- initially -- it didn't carry any consequences. Several renewal cycles later, some reinsurers added data fields to bordereaux reporting: flag any claim involving a cyber event. By the early 2020s, reinsurer demands had escalated to requiring external risk scores for larger accounts and evidence of aggregation modeling. BitSight and SecurityScorecard scaled on the back of those treaty requirements. The reinsurer demand is what built the commercial market for external cyber scoring.

The progression from cyber maps onto AI liability:

<style>
.cyber-ai-tbl { width: 100%; border-collapse: collapse; margin: 28px 0; }
.cyber-ai-tbl thead th { font-size: 14px; font-weight: 700; text-transform: uppercase; letter-spacing: 0.05em; text-align: left; padding: 12px 14px; border-bottom: 2px solid #0A2540; background: #0A2540; }
.cyber-ai-tbl .col-stage { width: 28%; color: #fff; }
.cyber-ai-tbl .col-cyber { width: 36%; color: #00D4AA; }
.cyber-ai-tbl .col-ai { width: 36%; color: #F59E0B; }
.cyber-ai-tbl tbody tr { border-bottom: 1px solid #e5e7eb; }
.cyber-ai-tbl tbody tr:last-child { border-bottom: none; }
.cyber-ai-tbl tbody td { font-size: 14px; line-height: 1.5; padding: 14px; vertical-align: top; }
.cyber-ai-tbl tbody td:first-child { font-weight: 600; color: #0A2540; }
.cyber-ai-tbl .td-cyber { background: rgba(0, 212, 170, 0.04); color: #374151; }
.cyber-ai-tbl .td-ai { background: rgba(245, 158, 11, 0.04); color: #374151; }
.cyber-ai-tbl .current-tag { display: inline-block; background: #F59E0B; color: #fff; font-size: 10px; font-weight: 700; padding: 2px 7px; border-radius: 3px; text-transform: uppercase; letter-spacing: 0.5px; margin-left: 4px; vertical-align: middle; }
</style>
<table class="cyber-ai-tbl">
<thead><tr><th class="col-stage">Stage</th><th class="col-cyber">Cyber</th><th class="col-ai">AI Liability</th></tr></thead>
<tbody>
<tr><td>1. Portfolio segmentation by industry &amp; size</td><td class="td-cyber">Healthcare and financial services flagged as higher-exposure. Drove initial pricing differentiation.</td><td class="td-ai"><strong>Industry classification and company size already in underwriting files.</strong> No new data needed to start. <span class="current-tag">Current Stage</span></td></tr>
<tr><td>2. External risk scoring</td><td class="td-cyber">BitSight, SecurityScorecard filled within-segment gaps using outside-in data.</td><td class="td-ai">Nascent. Early-stage firms building models from public data. No market standard.</td></tr>
<tr><td>3. Reinsurer questions</td><td class="td-cyber">~2017: "What is your cyber exposure in GL and property?" Revealed a data gap most carriers couldn't answer.</td><td class="td-ai">Starting. Expect within 1&ndash;2 renewal cycles: "What % of your E&amp;O book involves AI-using insureds?"</td></tr>
<tr><td>4. Treaty requirements formalized</td><td class="td-cyber">Early 2020s: external scores required for larger accounts. Aggregation modeling mandated.</td><td class="td-ai">Not yet. Questions to requirements was a short step in cyber.</td></tr>
</tbody>
</table>

AI is at the first inning of this sequence. Industry-level segmentation data exists today. External scoring tools are nascent. Reinsurer questions will start very soon. My bet: carriers that build the segmentation framework now will be better positioned when the reinsurer demands escalate. And based on how fast the reinsurance market moved after silent cyber, the escalation won't take five years this time.

## The math that makes this urgent

A carrier writes $400M in professional liability premium. If just 15% of that book involves insureds deploying AI in functions that could generate third-party liability, that's $60M in premium where the AI loss exposure is completely unquantified.

<div style="margin: 32px 0; padding: 28px; background: #f8faf9; border-radius: 10px;">
<div style="display: flex; align-items: center; justify-content: center; gap: 0; margin-bottom: 28px; flex-wrap: wrap;">
<div style="text-align: center; padding: 20px 24px; border-radius: 8px; background: #F3F4F6; border: 1px solid #D1D5DB; min-width: 150px;">
<div style="font-size: 32px; font-weight: 700; color: #0A2540; line-height: 1.1;">$400M</div>
<div style="font-size: 12px; color: #6B7B8D; margin-top: 4px; line-height: 1.35;">Professional liability<br>premium</div>
</div>
<div style="font-size: 24px; color: #9CA3AF; padding: 0 12px;">&rarr;</div>
<div style="text-align: center; padding: 20px 24px; border-radius: 8px; background: #FFF7ED; border: 1px solid #FED7AA; min-width: 150px;">
<div style="font-size: 32px; font-weight: 700; color: #D97706; line-height: 1.1;">15%</div>
<div style="font-size: 12px; color: #92400E; margin-top: 4px; line-height: 1.35;">Insureds with<br>consequential AI use</div>
</div>
<div style="font-size: 24px; color: #9CA3AF; padding: 0 12px;">&rarr;</div>
<div style="text-align: center; padding: 20px 24px; border-radius: 8px; background: #FEF2F2; border: 1px solid #FECACA; min-width: 150px;">
<div style="font-size: 32px; font-weight: 700; color: #DC2626; line-height: 1.1;">$60M</div>
<div style="font-size: 12px; color: #991B1B; margin-top: 4px; line-height: 1.35;">Premium with<br>unquantified AI exposure</div>
</div>
</div>
<div style="background: #0A2540; border-radius: 8px; padding: 24px 28px; margin-bottom: 20px;">
<div style="font-size: 13px; font-weight: 700; color: #00D4AA; text-transform: uppercase; letter-spacing: 0.8px; margin-bottom: 14px;">What this means at treaty renewal</div>
<div style="display: grid; grid-template-columns: repeat(3, 1fr); gap: 16px;" class="cons-grid-50k">
<style>.cons-grid-50k { grid-template-columns: repeat(3, 1fr) !important; } @media (max-width: 768px) { .cons-grid-50k { grid-template-columns: 1fr !important; } }</style>
<div><div style="display: flex; gap: 8px; font-size: 13px; color: #E5E7EB; line-height: 1.4;"><span style="color: #EF4444; flex-shrink: 0; font-weight: 700;">&#10005;</span><div><strong style="color: #fff;">No separate reserve</strong><br>AI losses sit inside existing triangles, invisible</div></div></div>
<div><div style="display: flex; gap: 8px; font-size: 13px; color: #E5E7EB; line-height: 1.4;"><span style="color: #EF4444; flex-shrink: 0; font-weight: 700;">&#10005;</span><div><strong style="color: #fff;">No differentiated pricing</strong><br>AI-heavy and AI-light accounts priced the same</div></div></div>
<div><div style="display: flex; gap: 8px; font-size: 13px; color: #E5E7EB; line-height: 1.4;"><span style="color: #EF4444; flex-shrink: 0; font-weight: 700;">&#10005;</span><div><strong style="color: #fff;">Reinsurer leverage</strong><br>Exclude it, sublimit it, increase the rate, or decline the treaty</div></div></div>
</div>
</div>
<div style="display: flex; align-items: center; gap: 12px; padding: 14px 20px; background: #F0FDF4; border: 1px solid #BBF7D0; border-radius: 8px;">
<div style="font-size: 20px; color: #059669; flex-shrink: 0;">&#10003;</div>
<div style="font-size: 13px; color: #166534; line-height: 1.4;"><strong>The carrier that can show its reinsurer a segmented book</strong> is better positioned than the carrier that cannot.</div>
</div>
</div>

## Who builds the segmentation framework

The most defensible approach is for carriers to build it themselves, using their own underwriting data combined with public signals. The carrier can link the segmentation to its own claims experience. The barrier is institutional willingness to quantify a problem that is still politically uncomfortable. Telling the board "we estimate 15% of our professional liability book has elevated AI exposure" creates questions nobody has prepared answers for.

A second path runs through external scoring firms that estimate AI exposure from public data and sell the analysis to carriers for portfolio management. The challenge: demonstrating that the scores correlate with actual claims experience. That validation requires carrier claims data that nobody is sharing yet. Without the claims link, the scores are directional estimates, useful for portfolio triage but not actuarially validated.

The candidate with the most leverage is the reinsurer. A reinsurer that develops a credible AI exposure segmentation model can require cedants to adopt the framework as a condition of renewal. And reinsurers see claims data across multiple cedants, which means they can build a broader actuarial base than any single carrier.

I expect the reinsurer moves first, the external scoring firms respond to the demand, and carriers adopt whatever framework the reinsurer validates. Swiss Re, Munich Re, and Allianz are already publishing research on AI liability accumulation risk. The step from published research to treaty-level data requirements can happen quickly.

## What carriers should take from this

Most of the industry conversation about AI liability is currently focused on new products (standalone AI liability policies) and new exclusions (the ISO AI endorsements). Those matter for new business and renewals.

However, the larger AI exposure sits on the existing book. Professional liability, E&O, D&O, and EPL policies covering activities that now involve AI-augmented decisions. That exposure is priced without AI risk differentiation, reserved without an AI loss component, and invisible in the claims data.

A carrier doesn't need perfect data to start. It needs a directional framework built from what it already has: industry classification, company size, public governance signals, litigation trends.

<div style="border-left: 4px solid #00D4AA; padding: 24px 28px; background: rgba(0, 212, 170, 0.06); border-radius: 0 8px 8px 0; margin: 40px 0;">
<div style="font-size: 20px; font-weight: 600; line-height: 1.5; color: #0A2540;">An imprecise but directional framework beats no framework.</div>
</div>

The carrier that can show its reinsurer a segmented book, with identified concentrations and a plan for filling the data gaps, is in a much better position than the carrier still working on figuring it out.

---

<p style="font-size: 14px; color: #6B7B8D; line-height: 1.6;"><strong style="color: #0A2540;">AI Liability Series</strong><br>Previous: <a href="/insights/what-ai-liability-scores-reveal/">What 600+ AI Liability Scores Reveal</a> - AI governance, not industry classification, is the strongest differentiator for AI liability risk.</p>
