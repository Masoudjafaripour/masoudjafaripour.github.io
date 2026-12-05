---
layout: homepage
hero: true
---

<div class="hero" id="about">
  <div class="hero-text">
    <h1 class="hero-name">{{ site.title }}</h1>
    <p class="hero-position">{{ site.position }} at {{ site.affiliation }}</p>

    <p>I'm an M.Sc. student in Computing Science at the <b>University of Alberta</b>, supervised by <a href="https://webdocs.cs.ualberta.ca/~zaiane/">Prof. Osmar Zaiane</a> and collaborating with <a href="https://drmatttaylor.net/">Prof. Matt Taylor</a>.</p>

    <p>My research focuses on empowering multimodal LLM agents with <b>spatial understanding</b> and <b>action prediction</b> by extending inference and context, in particular through test-time scaling, memory-augmented retrieval and token compression.</p>

    <p>I've also studied <a href="https://arxiv.org/abs/2610.19108">dataset-building and curation approaches</a> for fine-tuning VLMs for spatial reasoning, and <a href="https://openreview.net/forum?id=M4rLudFbT2">feedback-based in-context learning for LLM agents</a>.</p>

    <p>I'm also a Research Scientist Intern at <b>Electronic Arts (EA)</b>, training small language models for long-horizon, multi-turn agentic tasks in real-time gameplay.</p>

  </div>
  <div class="hero-side">
    <img class="hero-photo" src="{{ site.avatar | remove_first: './' | relative_url }}" alt="{{ site.title }}" />
    <div class="social-icons">
      <a href="{{ site.google_scholar }}" aria-label="Google Scholar"><i class="ai ai-google-scholar" style="font-size:1.2rem"></i></a>
      <a href="{{ site.github_link }}" aria-label="GitHub"><i class="fab fa-github"></i></a>
      <a href="{{ site.linkedin }}" aria-label="LinkedIn"><i class="fab fa-linkedin"></i></a>
      <a href="{{ site.twitter }}" aria-label="X"><i class="fab fa-x-twitter"></i></a>
      <button class="theme-toggle" type="button" aria-label="Toggle dark mode" title="Toggle dark mode"><i class="fas fa-moon"></i><i class="fas fa-sun"></i></button>
    </div>
  </div>
</div>

<details class="more-about-me">
  <summary>More about me</summary>
  <p>Before moving to Computing Science, I was a Ph.D. student in Electrical &amp; Computer Engineering at the University of Alberta, where I worked on robotics. I have 3+ years of academic and industry experience building and deploying deep learning systems. I have also worked on multimodal retrieval (visual RAG, geometric retrieval), visual-tabular representation learning, 3D CAD generation, uncertainty quantification in LLMs, and deep RL for continuous control.</p>
</details>

<hr class="section-divider" />

{% include_relative _includes/news.md %}

<hr class="section-divider" />

{% include_relative _includes/experience.md %}

<hr class="section-divider" />

{% include_relative _includes/publications.md %}

<hr class="section-divider" />

{% include_relative _includes/projects.md %}
