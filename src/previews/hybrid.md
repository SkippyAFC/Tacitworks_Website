---
layout: layouts/base.njk
title: Preview — Hybrid
---

<style>
  /* Scope to this page only */
  #hybrid .panel { background: #fff; } /* hero tile stays white, shadow from global .panel.raised */
  #hybrid .card {
    background: #fff;
    border: 1px solid rgba(15,23,42,.08);
    border-radius: .75rem;
    padding: 1rem 1.25rem;
    box-shadow: 0 1px 2px rgba(15,23,42,.03);
  }
  #hybrid .card h3 { margin-top: .25rem; margin-bottom: .25rem; }
  #hybrid .spaced { padding: clamp(1rem, 2vw, 1.5rem) 0; }
  #hybrid .hero { align-items: stretch; }
  #hybrid .hero .hero-content { display: grid; gap: .75rem; }
</style>

<div id="hybrid">
  <section class="hero spaced">
    <div class="hero-content panel raised">
      <h1>Tools that strengthen your mind — not replace it.</h1>
      <p class="lead">Research‑backed apps that help you think more clearly, learn more deeply, and grow more intentionally. Crafted for thinkers and doers.</p>
      <p><a class="btn" href="/contact/">Get in touch</a></p>
    </div>
    <div>
      <img class="hero-image" src="{{ site.hero.image }}" alt="{{ site.hero.alt }}">
    </div>
  </section>

  <section class="spaced">
    <h2>What we build</h2>
    <div class="feature-grid">
      <article class="card">
        <h3>Commonplace</h3>
        <p>Capture and connect ideas so patterns become visible and knowledge compounds.</p>
      </article>
      <article class="card">
        <h3>Endeavor</h3>
        <p>Turn goals into learning by pairing progress with reflection.</p>
      </article>
      <article class="card">
        <h3>Temper</h3>
        <p>Build habits with prompts that transform routine into understanding.</p>
      </article>
    </div>
  </section>

  <section class="spaced">
    <h2>Why this works</h2>
    <div class="card">
      <ul>
        <li>Manual organization creates stronger retention and deeper insights than automation.</li>
        <li>Reflective writing drives self‑directed neuroplasticity for clearer thinking under stress.</li>
        <li>Beneficial friction builds durable knowledge architectures and better transfer.</li>
      </ul>
    </div>
  </section>
</div>
