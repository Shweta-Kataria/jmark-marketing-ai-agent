# JMARK Marketing AI Command Center

> Built by Shweta Kataria | May 2026 | Portfolio Project

An AI-powered marketing automation tool built specifically for 
JMARK's Digital Marketing Strategist role. Demonstrates how a 
lean marketing team can use custom AI agents to automate 
repeatable tasks — content drafting, sentiment analysis, and 
campaign planning.

---

## 🎥 Demo

[Watch the demo on Loom](https://www.loom.com/share/41d3920554ec4f19939f3a26b1e836fc)

---

## The Business Problem

JMARK's job description calls for someone who can "develop and 
deploy a suite of custom AI agents designed to automate social 
media posting, sentiment analysis, and content drafting." 

This tool is a working prototype of exactly that — built before 
the interview to show what I'd actually build, not just describe.

---

## Three Tools, Three Problems Solved

### 1. Social Post Generator
**Problem:** Drafting LinkedIn posts from scratch is the biggest 
time sink in social media management.

**Solution:** Paste any topic or company update — get three 
LinkedIn post variations in JMARK's brand voice instantly. 
One educational, one conversational, one thought leadership.

**Time saved:** From 45 minutes of drafting to 10 seconds.

---

### 2. Sentiment Analyzer
**Problem:** As JMARK's digital presence grows, manually reading 
and responding to every comment and review doesn't scale.

**Solution:** Paste any comments or reviews — get sentiment 
categorization, key theme extraction, and a brand-appropriate 
draft response. Aligned to JMARK's six core values.

**Time saved:** Reputation management at scale without 
additional headcount.

---

### 3. Content Calendar Generator
**Problem:** Building a monthly content calendar manually takes 
hours and often lacks strategic structure.

**Solution:** Input a campaign focus and target audience — get 
a structured two-week LinkedIn content plan with content types, 
topics, and post ideas mapped to JMARK's industry verticals.

**Time saved:** From hours of planning to minutes.

---

## How It Works

Each tool sends two things to GPT-4o via the OpenAI API:

**System prompt** — invisible instructions that lock the model 
into JMARK's brand voice, core values, and industry context 
before generating anything.

**User prompt** — the marketer's actual input, combined with 
specific format instructions.

The quality of AI output is only as good as the instructions 
you give it. The strategic thinking is in the prompts — the 
code is just the container.

---

## Tech Stack

- OpenAI GPT-4o API
- HTML / CSS / JavaScript
- No frameworks, no installs — runs in any browser

---

## What I'd Build Next

If hired, this prototype would evolve into:

- Connected to JMARK's CRM — leads from social automatically captured
- Scheduled automation — posts drafted and queued without manual input
- Analytics layer — track which AI-drafted posts perform best and retrain prompts accordingly
- n8n or Make.com workflow — fully automated pipeline from trigger to published post

---

## Try It Live

[Launch the tool](https://shweta-kataria.github.io/jmark-marketing-ai-agent/jmark-ai-agent.html)

*You'll need your own OpenAI API key to generate outputs.*

---

## About

Built by **Shweta Kataria** as part of a job application audit 
for JMARK's Digital Marketing Strategist role.

[Portfolio](https://shweta-kataria.github.io) · 
[LinkedIn](https://www.linkedin.com/in/shwetakataria2510/) · 
[Email](mailto:kshwetakataria@gmail.com)
