---
layout: post
title: "How an Industrial Engineering Grad Making SKT Shopping APIs Stumbled into LLMs"
category: done
lang: en
ref: text-embedding
---

My team lead once said: 40% of job satisfaction comes from salary, 30% from the work itself, and 30% from your colleagues.

None of those 4:3:3 was particularly great for me — until suddenly, that 30% from work got filled by LLM.

All thanks to GPT bursting onto the scene. (After studying it, I realized it had been growing steadily all along — it just wasn't visible to me.)

# How It Started

"Let's try something with OpenAI" — the CEO's words were passed down through the chain until they reached me, a junior developer. And so one day I built and launched a service using the OpenAI API.

Data provided: Meta advertising guidelines
Implementation: Meta Q&A + document crawling → KoBERT embedding → Pinecone upload → Semantic search + basic Prompt Engineering with GPT-3.5

# Development

The company split. I moved to the new entity.

Got familiar with these keywords, making active use of a local server that could run koalpaca 8-bit:
- LLM: Vector Embedding, Chat Creation
- Vector DB, Cosine Similarity, Prompt Engineering

To become "the team that knows what they're doing" in the ChatGPT market, we needed to research:
- LLM selection
- Fine-tuning / Prompt tuning
- Optimal parameters for Semantic Search and Hybrid Search in Vector DBs

Recent experiments conducted over the past month (see diagram).

# Challenges

#### #1
After studying one thing, I don't gain "1 unit of knowledge" — I discover "10 more things I don't know."
This probably wouldn't change even if I studied 100 things.
Out of existential crisis, I took a career aptitude test and a free personality assessment.
Apparently "developer" is one of my recommended careers. Funny, since "I don't think I'm cut out for dev" has been my go-to line.
The fact that I'm doing this kind of thing while supposedly busy tells me I'm not actually that busy.

#### #2
Met lawyers who are just as passionate about this business as the CEO.
Signed a cooperation agreement with a law firm.
Hard to believe someone as peripheral as me was in the room for that.

#### #3
Thinking about what kind of developer this company actually needs.
Lots of things I want to build and internal tools we need.
I planned two backend products and drafted user flows:
```
#1 LLMOps — Admin dashboard for managing growing config history
#2 Query engine — Basic index/insert/search operations
```
Also defined what's needed at service launch:
```
#1 System monitoring dashboard — CPU usage, traffic, token I/O visualization
```
This felt doable quickly, so I built it without a formal spec.
Set up Grafana + Prometheus attached to the existing FastAPI server.
Visualized real-time token counts and FastAPI metrics.
After building it, I thought: there should be a Prometheus package or API for OpenAI by now. If there isn't, maybe I'll build it.
