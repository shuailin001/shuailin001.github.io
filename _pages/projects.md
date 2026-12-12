---
layout: single
permalink: /projects/
title: "Selected Projects"
seo_title: "Projects | Shuailin Tao"
description: "Projects in semantic search, embedding evaluation, behavioral data analysis, and representation learning by Shuailin Tao."
excerpt: "These projects explore how to infer intent from user behavior, evaluate search models, and preserve information in time-series data."
author_profile: true
---

<p>These projects explore how to infer intent from user behavior, evaluate search models, and preserve information in time-series data.</p>

<article id="behavioral-query-understanding" class="project-entry">
  <h2 class="project-entry__title">Inferring Search Intent from Click Data</h2>
  <p class="entry-context">Huawei AppGallery | Data analysis and method development</p>
  <p>When people search for an app, do they have one particular app in mind? I studied how clicks were distributed across apps for each query. Some queries led most people to the same app, while others spread clicks across many alternatives.</p>
  <p>To estimate how much a word mattered, I compared queries that differed by one deleted or replaced word. I used Jensen–Shannon distance to measure how much the distribution of clicks changed.</p>
  <p>A large difference can arise by chance when there are few clicks. I required a minimum number of observations and compared estimates across data segments to check their stability.</p>
  <p class="method-tags">Behavioral data · Query representations · Distribution analysis · Signal reliability</p>
</article>

<article id="embedding-evaluation" class="project-entry">
  <h2 class="project-entry__title">Evaluating Embedding Quality</h2>
  <p class="entry-context">Huawei AppGallery | Offline evaluation</p>
  <p>An embedding model can separate relevant apps from unrelated ones and still rank the best result too low. I built an evaluation workflow to measure both aspects of search quality.</p>
  <p>I used a large language model to help label query–app pairs on a three-level relevance scale. I measured discrimination with AUC, then used Precision@10, NDCG@10, and MRR to examine the order and relevance of retrieved apps.</p>
  <p>I compared different ways of representing queries and reviewed individual failures to understand where the rankings differed.</p>
  <p class="method-tags">Relevance evaluation · LLM-assisted labeling · Ranking metrics · Error analysis</p>
</article>

<article id="semantic-retrieval" class="project-entry">
  <h2 class="project-entry__title">Semantic Retrieval for App Search</h2>
  <p class="entry-context">Huawei AppGallery | Production retrieval and online evaluation</p>
  <p>People often describe what they want an app to do without naming it. I used pretrained embeddings to match short queries to app names, categories, and descriptions, even when they shared few words.</p>
  <p>I compared embeddings of the original queries with embeddings that included an explicit description of the inferred intent. After evaluating retrieval quality offline, I worked with engineers to integrate semantic retrieval into AppGallery and test it in live A/B experiments.</p>
  <p class="method-tags">Semantic search · Embeddings · Query understanding · Online evaluation</p>
</article>

<article id="representation-learning" class="project-entry">
  <h2 class="project-entry__title">Representation Learning for Time-Series Data</h2>
  <p class="entry-context">Nanyang Technological University | Doctoral research</p>
  <p>How much can a physiological recording be compressed while preserving the shape of the signal? At NTU, I trained autoencoders with attention mechanisms and evaluated the trade-off between compression and reconstruction quality on respiratory and motion data.</p>
  <p>I also studied how models combine different sensor signals for tasks such as sleep staging and activity recognition, including settings with limited labels or uneven class frequencies.</p>
  <p class="method-tags">Representation learning · Autoencoders · Attention · Multimodal learning</p>
  <p><a href="/publications/">Related publications</a></p>
</article>
