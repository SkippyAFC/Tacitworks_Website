---
layout: layouts/base.njk
title: Preview — Minimal
---

<style>
  /* Scope to this page only */
  #minimal { --hairline: rgba(15,23,42,.10); }
  #minimal .hero {
    grid-template-columns: 1fr;
    padding: clamp(2rem, 6vw, 4rem) 0 1rem 0;
  }
  #minimal .hero h1 {
    font-size: clamp(2.4rem, 6vw, 3.5rem);
    line-height: 1.15;
    letter-spacing: -0.01em;
    margin: 0 0 .5rem 0;
  }
  #minimal .hero .lead { font-size: 1.15rem; opacity: .92; max-width: 60ch; }
  #minimal .section { padding: 1rem 0; }
  #minimal .features {
    display: grid;
    grid-template-columns: repeat(3, minmax(0,1fr));
    gap: 1.25rem;
    margin-top: .75rem;
  }
  @media (max-width: 860px) {
    #minimal .features { grid-template-columns: 1fr; }
  }
  #minimal .features article {
    padding: .5rem 0 0 0;
    border-top: 1px solid var(--hairline);
  }
  #minimal .features h3 { margin: .25rem 0; }
  #minimal .divider { height: 1px; background: var(--hairline); margin: 1.25rem 0; }
</style>

<div id="minimal">
  <section class="hero">
    <div>
      <h1>Tools that strengthen your mind — not replace it.</h1>
      <p class="lead">A clear, editorial layout that puts ideas first. No boxes — just hierarchy, spacing, and focus.</p>
      <p><a class="btn" href="/contact/">Get in touch</a></p>
    </div>
  </section>

  <section class="section">
    <h2>What we build</h2>
    <div class="features">
      <article>
        <h3>Commonplace</h3>
        <p>Capture and connect ideas so patterns become visible and knowledge compounds.</p>
      </article>
      <article>
        <h3>Endeavor</h3>
        <p>Turn goals into learning by pairing progress with reflection.</p>
      </article>
      <article>
        <h3>Temper</h3>
        <p>Build habits with prompts that transform routine into understanding.</p>
      </article>
    </div>
  </section>

  <div class="divider"></div>

  <section class="section">
    <h2>Why this works</h2>
    <p>Deliberate, effortful processing creates deeper memory traces and flexible knowledge structures. Minimal UI reduces visual noise, keeping attention on meaning and flow.</p>
  </section>
</div>
