# Marketing AI Command Center

> Built by Shweta Kataria | May 2026

An AI-powered marketing automation tool that demonstrates how 
lean marketing teams can use custom AI agents to automate 
repeatable tasks — content drafting, sentiment analysis, and 
campaign planning.

---

## 🎥 Demo

[Watch the demo on Loom](https://www.loom.com/share/41d3920554ec4f19939f3a26b1e836fc)

---

## The Problem

Marketing teams spend hours every week on repeatable tasks —
drafting social posts, responding to comments, building content 
calendars. These tasks don't require creative judgment every 
single time. They're perfect candidates for AI automation.

This tool demonstrates what that automation looks like in 
practice for a B2B managed IT services brand.

---

## Three Tools, Three Problems Solved

### 1. Social Post Generator
**Problem:** Drafting LinkedIn posts from scratch is the biggest 
time sink in social media management.

**Solution:** Paste any topic or company update — get three 
LinkedIn post variations in the brand voice instantly. One 
educational, one conversational, one thought leadership.

**Impact:** From 45 minutes of drafting to 10 seconds.

---

### 2. Sentiment Analyzer
**Problem:** As a brand's digital presence grows, manually 
reading and responding to every comment doesn't scale.

**Solution:** Paste any comments or reviews — get sentiment 
categorization, key theme extraction, and a brand-appropriate 
draft response aligned to company values.

**Impact:** Reputation management at scale without 
additional headcount.

---

### 3. Content Calendar Generator
**Problem:** Building a monthly content calendar manually 
takes hours and often lacks strategic structure.

**Solution:** Input a campaign focus and target audience — 
get a structured two-week LinkedIn content plan with content 
types, topics, and post ideas mapped to specific industry 
verticals.

**Impact:** From hours of planning to minutes.

---

## How It Works

Each tool sends two things to GPT-4o via the OpenAI API:

**System prompt** — invisible instructions that lock the model 
into the brand voice, core values, and industry context before 
generating anything.

**User prompt** — the marketer's actual input, combined with 
specific format instructions.

The quality of AI output is only as good as the instructions 
you give it. The strategic thinking lives in the prompts — 
the code is the container.

---

## Key Design Decisions

**Why brand voice in the system prompt?**
Generic AI output sounds generic. Encoding the brand's 
personality, values, and tone directly into the system prompt 
means every output is shaped by who the company actually is — 
not a template.

**Why three separate tools instead of one?**
Each task has a different input, output, and use case. Keeping 
them separate makes the tool faster and easier to use — a 
social media manager can go straight to what they need without 
navigating irrelevant features.

**Why vanilla JS and no framework?**
Portability. A single HTML file runs in any browser, deploys 
instantly to GitHub Pages, and requires zero setup. The goal 
was a working demo, not a production app.

---

## What a Production Version Would Include

- CRM integration — leads from social automatically captured
- Scheduled automation — posts drafted and queued without 
  manual input
- Analytics layer — track which AI-drafted posts perform best 
  and retrain prompts accordingly
- n8n or Make.com workflow — fully automated pipeline from 
  trigger to published post
- Multi-brand support — manage multiple company voices 
  from one dashboard

---

## Tech Stack

- OpenAI GPT-4o API
- HTML / CSS / JavaScript
- No frameworks, no installs — runs in any browser

---

## Try It Live

[Launch the tool](https://shweta-kataria.github.io/jmark-marketing-ai-agent/jmark-ai-agent.html)

*You'll need your own OpenAI API key to generate outputs.*

---

## About

Built by **Shweta Kataria**

[Portfolio](https://shweta-kataria.github.io) · 
[LinkedIn](https://www.linkedin.com/in/shwetakataria2510/) · 
[Email](mailto:kshwetakataria@gmail.com)
