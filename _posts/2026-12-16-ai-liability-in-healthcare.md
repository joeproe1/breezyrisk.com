---
layout: post
published: false
title: "AI Liability in Healthcare: Where Exposure Concentrates"
description: "Healthcare scores second-highest for AI liability, but the 41-point spread between companies matters more than the industry average. Segment-level differences an underwriter can act on."
date: 2026-12-16
author: Joerg Proeve
category: "AI & Emerging Risks"
tags: [ai-liability, healthcare, underwriting]
read_time: "6 min read"
permalink: /insights/ai-liability-in-healthcare/
image: /assets/images/Blog-AI-Liability-Healthcare.webp
image_alt: "AI liability risk across healthcare segments"
---

<div style="background: #F0F7FF; border-left: 3px solid #3B82F6; padding: 14px 18px; border-radius: 0 8px 8px 0; margin-bottom: 24px; font-size: 14px; color: #1E3A5F; line-height: 1.6;">
<strong>Methodology updated, December 2026.</strong> Following feedback from carriers and brokers, I simplified the AI Liability Score to three dimensions — Exposure, Preparedness, and Track Record. Healthcare findings below remain directionally valid; specific score values may differ under the current model. <a href="https://score.breezyrisk.com/methodology/" style="color: #2563EB; font-weight: 600;">Current methodology &rarr;</a>
</div>

Healthcare companies are deploying AI in decisions that affect patient treatment, insurance coverage, and clinical operations. For an underwriter, the question is where in healthcare the liability exposure actually sits -- because "healthcare" covers everything from managed care companies using algorithms to adjudicate claims to medical device manufacturers embedding AI in diagnostic products.

I scored 139 publicly listed healthcare companies as part of the [AI Liability Score](https://score.breezyrisk.com), which covers 674 US-listed companies across 27 public data sources. Healthcare's mean score (48) trails only financial services (50), on a 0-100 scale where higher means greater AI exposure. But the industry average hides the more important finding: the 41-point spread between individual companies is wider than in most other industries, and the segment a company operates in explains much of that variation.

The [AI Liability Score](https://score.breezyrisk.com/methodology/) measures the gap between a company's AI exposure and its observable governance from public sources. High governance gap means nothing shows up in filings an underwriter can verify, not that governance is absent internally.

## The spread across healthcare

Healthcare includes 18 segments in the model. The scores aren't random -- they cluster around the type of AI decisions each segment involves and how much governance is visible in public filings.

<style>
.hc-bar-row { display: flex; align-items: center; gap: 10px; margin-bottom: 5px; }
.hc-bar-name { font-size: 13px; color: #0A2540; min-width: 150px; white-space: nowrap; }
.hc-bar-name-bold { font-weight: 600; }
.hc-bar-track { flex: 1; height: 16px; background: #f0eeeb; border-radius: 4px; position: relative; }
.hc-bar-fill { height: 100%; border-radius: 4px; }
.hc-bar-score { font-size: 13px; font-weight: 600; color: #6B7B8D; min-width: 28px; text-align: right; }
@media (max-width: 768px) { .hc-bar-name { min-width: 120px; font-size: 12px; } }
</style>
<div style="margin: 32px 0; padding: 24px 28px; background: #f8faf9; border-radius: 10px;">
<div style="font-size: 13px; font-weight: 700; color: #0A2540; text-transform: uppercase; letter-spacing: 0.05em; margin-bottom: 16px;">Mean AI Liability Score by Healthcare Segment</div>
<div class="hc-bar-row"><span class="hc-bar-name hc-bar-name-bold">Hospital Systems</span><div class="hc-bar-track"><div class="hc-bar-fill" style="width: 88%; background: #DC2626; opacity: 0.75;"></div></div><span class="hc-bar-score" style="color: #DC2626;">60</span></div>
<div class="hc-bar-row"><span class="hc-bar-name hc-bar-name-bold">Managed Care</span><div class="hc-bar-track"><div class="hc-bar-fill" style="width: 78%; background: #F59E0B; opacity: 0.75;"></div></div><span class="hc-bar-score" style="color: #F59E0B;">56</span></div>
<div class="hc-bar-row"><span class="hc-bar-name">Specialty Care</span><div class="hc-bar-track"><div class="hc-bar-fill" style="width: 75%; background: #F59E0B; opacity: 0.55;"></div></div><span class="hc-bar-score">55</span></div>
<div class="hc-bar-row"><span class="hc-bar-name">Health Services</span><div class="hc-bar-track"><div class="hc-bar-fill" style="width: 73%; background: #F59E0B; opacity: 0.55;"></div></div><span class="hc-bar-score">54</span></div>
<div class="hc-bar-row"><span class="hc-bar-name">Home Health</span><div class="hc-bar-track"><div class="hc-bar-fill" style="width: 70%; background: #F59E0B; opacity: 0.55;"></div></div><span class="hc-bar-score">53</span></div>
<div class="hc-bar-row"><span class="hc-bar-name">Medical Devices</span><div class="hc-bar-track"><div class="hc-bar-fill" style="width: 68%; background: #F59E0B; opacity: 0.55;"></div></div><span class="hc-bar-score">52</span></div>
<div class="hc-bar-row"><span class="hc-bar-name">Diagnostics/Lab</span><div class="hc-bar-track"><div class="hc-bar-fill" style="width: 65%; background: #F59E0B; opacity: 0.55;"></div></div><span class="hc-bar-score">51</span></div>
<div class="hc-bar-row"><span class="hc-bar-name">Clinical AI/Genomics</span><div class="hc-bar-track"><div class="hc-bar-fill" style="width: 60%; background: #0A2540; opacity: 0.55;"></div></div><span class="hc-bar-score">49</span></div>
<div class="hc-bar-row"><span class="hc-bar-name hc-bar-name-bold">Pharmaceuticals</span><div class="hc-bar-track"><div class="hc-bar-fill" style="width: 45%; background: #0A2540; opacity: 0.75;"></div></div><span class="hc-bar-score" style="color: #0A2540;">43</span></div>
<div class="hc-bar-row"><span class="hc-bar-name">Health IT</span><div class="hc-bar-track"><div class="hc-bar-fill" style="width: 25%; background: #00D4AA; opacity: 0.55;"></div></div><span class="hc-bar-score">35</span></div>
<div style="margin-top: 10px; font-size: 11px; color: #aaa; font-style: italic;">114 companies across 10 segments shown (of 139 total). 8 segments with fewer than 5 companies omitted. Scores rounded to nearest integer. Full data at <a href="https://score.breezyrisk.com/industry/healthcare/" style="color: #aaa;">score.breezyrisk.com</a>.</div>
</div>

The highest-scoring segments each get there differently. Hospital Systems leads because of a governance gap -- AI is deployed widely, but oversight is barely visible in public filings. Managed Care scores high because of active litigation and enforcement. Health Services and Specialty Care sit in the middle, driven by a combination of consequential AI use in patient-facing decisions and limited governance disclosure. Home Health has a high governance gap similar to Hospital Systems but a smaller company footprint. Medical Devices carries a product liability surface through FDA clearances and adverse event reporting that doesn't exist for payers or hospital operators.

Pharmaceuticals sits 17 points below Hospital Systems despite comparable AI use in drug development and clinical trials. The difference is governance. The FDA's established regulatory framework likely drives stronger disclosure, and pharma companies show it in their filings.

## Hospital systems: the governance gap

The 8 Hospital Systems companies have the highest mean AI Liability Score in healthcare at 60 -- but not because of losses. The gap between how much AI they deploy and how little governance they disclose is the widest of any healthcare segment.

<div style="margin: 32px 0; display: flex; gap: 16px; flex-wrap: wrap;">
<div style="flex: 1; min-width: 140px; padding: 24px; background: #0A2540; border-radius: 10px; text-align: center;">
<div style="font-size: 44px; font-weight: 700; color: #F59E0B; line-height: 1.1;">67</div>
<div style="font-size: 13px; color: rgba(255,255,255,0.6); margin-top: 6px;">Hospital Systems<br>mean governance gap</div>
</div>
<div style="flex: 1; min-width: 140px; padding: 24px; background: #f8faf9; border: 1px solid #eee; border-radius: 10px; text-align: center;">
<div style="font-size: 44px; font-weight: 700; color: #00D4AA; line-height: 1.1;">31</div>
<div style="font-size: 13px; color: #6B7B8D; margin-top: 6px;">Pharmaceuticals<br>mean governance gap</div>
</div>
</div>

The mean governance gap for Hospital Systems (67) is more than double that of Pharmaceuticals (31). Universal Health Services (69, Critical tier) has one governance indicator out of twelve and zero AI risk mentions in its 10-K. HCA Healthcare (64, Critical) shows three of twelve governance indicators but no board-level AI oversight in its proxy filings. Tenet Healthcare (62, Critical) has one. The gap is systemic across this segment, not company-specific.

This doesn't mean hospital systems aren't governing AI internally. It means an underwriter working from public filings has nothing to work with. That's the question worth asking at renewal.

## Managed care: litigation already underway

This is the healthcare segment where AI liability has moved from emerging risk to active litigation.

The 10 managed care companies in the model have a mean AI Liability Score of 56 and a mean loss history sub-score of 23 -- four times the next-highest healthcare segment. Most healthcare segments score in single digits on loss history because AI-specific litigation is still early. Managed care is the exception.

The cases are specific. UnitedHealthcare's nH Predict and Cigna's PxDx are both subjects of litigation alleging algorithmic coverage denials -- nH Predict in a class action over Medicare Advantage post-acute care, PxDx over allegedly processing 300,000+ claim determinations without individual physician review. A 2024 Senate investigation documented rising denial rates alongside expanded automated authorization, and multiple state insurance commissioners have opened investigations.

<div style="margin: 32px 0; display: flex; gap: 16px; flex-wrap: wrap;">
<div style="flex: 1; min-width: 200px; padding: 24px; background: #0A2540; border-radius: 10px;">
<div style="font-size: 13px; font-weight: 600; color: rgba(255,255,255,0.5); margin-bottom: 8px;">UnitedHealth Group (High)</div>
<div style="font-size: 44px; font-weight: 700; color: #fff; line-height: 1.1;">62</div>
<div style="font-size: 12px; color: rgba(255,255,255,0.5); margin-top: 4px;">Loss History: 56 · Regulatory Surface: 73</div>
</div>
<div style="flex: 1; min-width: 200px; padding: 24px; background: #f8faf9; border: 1px solid #eee; border-radius: 10px;">
<div style="font-size: 13px; font-weight: 600; color: #6B7B8D; margin-bottom: 8px;">Elevance Health (High)</div>
<div style="font-size: 44px; font-weight: 700; color: #0A2540; line-height: 1.1;">55</div>
<div style="font-size: 12px; color: #6B7B8D; margin-top: 4px;">Loss History: 36 · Regulatory Surface: 57</div>
</div>
</div>

Both deploy AI in coverage decisions at similar scale -- decision impact scores of 90 and 87. The 7-point composite gap comes from differences in loss accumulation and regulatory exposure. UnitedHealth has six enforcement actions, three AI-related lawsuits, and three documented AI incidents. Elevance has one enforcement action and one incident. The loss history is what separates otherwise similar companies. (UnitedHealth rounds to 62 as High tier; Tenet Healthcare also rounds to 62 but scores slightly higher before rounding and falls into Critical. Scores on the site are shown to full precision.)

## What healthcare underwriters should watch

Hospital systems and managed care are at different stages of what appears to be the same trajectory. Managed care is further along: active litigation, regulatory enforcement, congressional scrutiny. Hospital systems have the largest governance gap but haven't generated comparable litigation yet. Medical devices (mean score 52, the largest segment with 32 companies) carry a different kind of exposure through FDA clearances and the MAUDE adverse event database -- a product liability surface worth watching separately. Based on current trends, each segment is moving toward more enforcement and more litigation at different speeds. Two trends are driving that.

**The litigation pipeline is filling.** Managed care already has active class actions, enforcement investigations, and congressional scrutiny. Hospital systems are behind. Coordinated state insurance commissioner activity around AI-driven claims denials is the kind of regulatory action that generates follow-on private litigation.

**The regulatory forcing function hasn't arrived yet for most of healthcare.** Pharma already has one through the FDA -- the FDA's established expectations for AI in drug development likely explain why pharma's mean governance gap (31) is less than half that of hospital systems (67). Managed care is getting one through state insurance commissioners. Hospital systems largely don't have one yet. When it arrives, the companies with the widest governance gaps face the most expensive compliance adjustment.

For underwriters, the segment matters more than the industry label. Universal Health Services with a governance gap of 77 and a pharma company with a governance gap of 31 sit in the same industry but represent very different risks. The AI Liability Score makes those differences visible -- as a starting point for investigation, not a substitute for underwriting judgment.

---

Individual healthcare scorecards at [score.breezyrisk.com](https://score.breezyrisk.com/industry/healthcare/).

*The AI Liability Score measures observable public-disclosure exposure across US-listed companies. It does not predict losses or reflect internal governance programs. The author developed the score; Breezy Risk Advisors is exploring its commercialization.*

---

<p style="font-size: 14px; color: #6B7B8D; line-height: 1.6;"><strong style="color: #0A2540;">AI Liability Series</strong><br>Previous: <a href="/insights/fifty-thousand-policies-and-one-question/">Fifty Thousand Policies and One Question</a> -- why insurers need to measure AI exposure across their existing book, not just one account at a time.</p>
