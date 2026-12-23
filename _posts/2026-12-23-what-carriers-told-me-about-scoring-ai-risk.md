---
layout: post
published: false
title: "What Carriers Told Me About Scoring AI Risk"
description: "After showing the AI Liability Score to carriers and brokers, I restructured it around the three questions underwriters actually ask: how exposed, how prepared, what's happened."
date: 2026-12-23
author: Joerg Proeve
category: "AI & Emerging Risks"
tags: [ai-liability, underwriting, methodology]
read_time: "3 min read"
permalink: /insights/what-carriers-told-me-about-scoring-ai-risk/
image: /assets/images/Blog-AI-Liability-Risk-Score.webp
image_alt: "AI Liability Score methodology update"
---

I spent the past several weeks showing the [AI Liability Score](https://score.breezyrisk.com) to carriers, brokers, and reinsurers. The data resonated. The structure didn't.

The original model scored companies on five dimensions: Decision Impact, Regulatory Surface, Governance Gap, Loss History, and Disclosure Posture. Technically sound, but every conversation hit the same wall. When I explained the five sub-scores, underwriters listened politely. When I showed them a company and said "here's why this one is risky," they leaned in. The framework was getting in the way of the signal.

## What underwriters actually want to know

Every underwriter I spoke to, whether evaluating D&O, E&O, or EPL, comes back to three questions:

1. **How exposed is this company?** What's the structural risk position -- industry, deployment, regulatory environment?
2. **Are they managing it?** Does governance match the exposure? Are they disclosing AI risk to investors?
3. **Has anything already gone wrong?** Litigation, enforcement actions, incidents?

That's exposure, controls, and loss history. It's how every underwriting framework works. Five dimensions were technically precise but communicated poorly.

## What changed

The AI Liability Score now uses three scores:

**Exposure (35%)** combines what used to be two separate dimensions: how consequential a company's AI decisions are (industry context, deployment scale, FDA devices) and how exposed they are to regulation (state AI laws, regulatory heat). These are both structural -- they describe the risk environment, not the company's behavior.

**Preparedness (40%)** is the core differentiator. It measures the gap between a company's AI exposure and its observable governance and disclosure. A hospital deploying AI for prior authorization with no board-level AI oversight is a different risk than one with a responsible AI program, governance committee, and transparent disclosure. Same exposure, different preparedness. This is the signal an underwriter uses for pricing differentiation -- and no competitor replicates it.

**Track Record (25%)** captures what has already happened: lawsuits, enforcement actions, FDA adverse events, incident database entries, CourtListener federal dockets. Enforcement actions moved here from the old Regulatory Surface score, eliminating a double-counting problem identified during review.

## What didn't change

The underlying data is identical -- same 27 public sources, same [1,057 companies](https://score.breezyrisk.com), same collectors. Company rankings are largely preserved (Spearman correlation 0.964 between old and new). The governance-relative-to-exposure insight that makes the model unique is preserved and elevated: Preparedness carries the highest weight at 40%.

The restructure solves two problems at once. A methodology issue (industry classification was counted three times through cascading sub-score dependencies, explaining over half of score variance) and a communication issue (five dimensions don't match how buyers think).

## Why this matters

If you're an underwriter evaluating AI risk in your book, you need a framework you can explain in one sentence: *how exposed, how prepared, what's happened*. The score now maps directly to that.

Individual company scorecards, methodology details, and the full company universe are at [score.breezyrisk.com](https://score.breezyrisk.com). The [methodology page](https://score.breezyrisk.com/methodology/) documents the current scoring approach, data sources, and version history.

If you've looked at the Score before, it's worth a fresh look.
