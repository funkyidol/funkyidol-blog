---
title: "Stay connected"
description: "Keep learning, building and sharing with Kshitij Aggarwal across WhatsApp, YouTube, LinkedIn and Instagram."
slug: "connect"
showDate: false
showReadingTime: false
showWordCount: false
showTableOfContents: false
showAuthor: false
showBreadcrumbs: false
showPagination: false
type: page
layout: simple
---

<style>
  .connect-page {
    color: var(--fi-connect-ink);
    background: var(--fi-connect-paper);
    border-radius: 1.5rem;
    overflow: hidden;
    margin: 0 auto;
    max-width: 72rem;
    min-width: 0;
    width: 100%;
    box-sizing: border-box;
    container-type: inline-size;
  }

  .connect-page *,
  .connect-page *::before,
  .connect-page *::after { box-sizing: border-box; }

  .connect-page a { color: inherit; }

  .connect-hero {
    display: grid;
    gap: 2.5rem;
    grid-template-columns: minmax(0, 1fr);
    padding: clamp(2rem, 6vw, 5.5rem) clamp(1.25rem, 6vw, 5rem);
    background: var(--fi-connect-accent);
  }

  .connect-kicker,
  .connect-eyebrow {
    font-size: .75rem;
    font-weight: 800;
    letter-spacing: .14em;
    line-height: 1.3;
    text-transform: uppercase;
  }

  .connect-kicker { color: var(--fi-connect-kicker); margin: 0 0 1.25rem; overflow-wrap: anywhere; }

  .connect-hero h2 {
    font-size: clamp(2.75rem, 5.5vw, 5.2rem);
    letter-spacing: -.065em;
    line-height: .94;
    margin: 0;
    max-width: 9ch;
    overflow-wrap: break-word;
    text-wrap: balance;
  }

  .connect-hero-copy {
    align-self: end;
    max-width: 29rem;
    min-width: 0;
  }

  .connect-hero > *,
  .connect-feature > *,
  .connect-bio > * { min-width: 0; }

  .connect-hero-copy p {
    font-size: clamp(1.08rem, 2vw, 1.35rem);
    line-height: 1.5;
    margin: 0 0 1.5rem;
    overflow-wrap: anywhere;
  }

  .connect-hero-note {
    color: var(--fi-connect-kicker);
    display: block;
    font-size: .9rem;
    margin-top: .8rem;
  }

  .connect-actions,
  .connect-inline-actions {
    display: flex;
    flex-wrap: wrap;
    gap: .75rem;
  }

  .connect-button {
    align-items: center;
    background: var(--fi-connect-surface);
    border: 2px solid var(--fi-connect-surface);
    border-radius: .7rem;
    color: var(--fi-connect-surface-text) !important;
    display: inline-flex;
    font-size: .95rem;
    font-weight: 800;
    justify-content: center;
    min-height: 3rem;
    padding: .7rem 1.1rem;
    text-decoration: none;
    transition: transform .18s ease, box-shadow .18s ease, background-color .18s ease;
  }

  .connect-button:hover,
  .connect-button:focus-visible {
    background: var(--fi-connect-surface-hover);
    box-shadow: 0 .35rem 0 color-mix(in oklch, var(--fi-connect-ink) 22%, transparent);
    transform: translateY(-2px);
  }

  .connect-button:focus-visible,
  .connect-link:focus-visible {
    outline: 3px solid var(--fi-connect-blue);
    outline-offset: 3px;
  }

  .connect-button--quiet {
    background: transparent;
    color: var(--fi-connect-ink) !important;
  }

  .connect-button--quiet:hover,
  .connect-button--quiet:focus-visible { background: color-mix(in oklch, var(--fi-connect-panel) 35%, transparent); }

  .connect-section {
    padding: clamp(2.5rem, 6vw, 5rem) clamp(1.25rem, 6vw, 5rem);
  }

  .connect-section + .connect-section { border-top: 1px solid var(--fi-connect-line); }

  .connect-section h2 {
    font-size: clamp(1.9rem, 4vw, 3.2rem);
    letter-spacing: -.045em;
    line-height: 1;
    margin: .5rem 0 1rem;
  }

  .connect-section > p,
  .connect-section .connect-lead {
    color: var(--fi-connect-muted);
    font-size: 1.08rem;
    line-height: 1.65;
    max-width: 42rem;
  }

  .connect-channel-grid {
    display: grid;
    gap: 1rem;
    grid-template-columns: repeat(auto-fit, minmax(14rem, 1fr));
    margin-top: 2rem;
  }

  .connect-channel {
    background: var(--fi-connect-panel);
    border: 1px solid var(--fi-connect-line);
    border-radius: 1rem;
    display: flex;
    flex-direction: column;
    min-height: 14rem;
    padding: 1.35rem;
    transition: border-color .18s ease, box-shadow .18s ease, transform .18s ease;
  }

  .connect-channel:hover { border-color: var(--fi-connect-ink); box-shadow: 0 .7rem 1.5rem var(--fi-connect-shadow); transform: translateY(-3px); }

  .connect-channel h3 { font-size: 1.35rem; letter-spacing: -.02em; margin: 0 0 .25rem; }
  .connect-channel-label { color: var(--fi-connect-muted); font-size: .8rem; font-weight: 800; letter-spacing: .08em; text-transform: uppercase; }
  .connect-channel p { color: var(--fi-connect-muted); font-size: .95rem; line-height: 1.55; margin: .9rem 0 1.2rem; }
  .connect-link { align-items: center; color: var(--fi-connect-blue) !important; display: inline-flex; font-size: .95rem; font-weight: 800; margin-top: auto; min-height: 2.75rem; padding: .55rem 0; text-decoration-thickness: .12em; text-underline-offset: .2em; }

  .connect-channel--featured { background: var(--fi-connect-accent); border-color: var(--fi-connect-accent-strong); color: var(--fi-connect-hero-ink); }
  .connect-channel--featured p,
  .connect-channel--featured .connect-channel-label { color: color-mix(in oklch, var(--fi-connect-hero-ink) 72%, transparent); }
  .connect-channel--featured .connect-link { color: var(--fi-connect-hero-ink) !important; }

  .connect-feature {
    background: var(--fi-connect-surface);
    color: var(--fi-connect-surface-text);
    display: grid;
    gap: 2rem;
    grid-template-columns: 1fr;
  }

  .connect-feature .connect-eyebrow { color: var(--fi-connect-accent); }
  .connect-feature h2 { max-width: 14ch; }
  .connect-feature p { color: var(--fi-connect-feature-muted); }
  .connect-feature .connect-button { background: var(--fi-connect-accent); border-color: var(--fi-connect-accent); color: var(--fi-connect-hero-ink) !important; }
  .connect-feature .connect-button:hover,
  .connect-feature .connect-button:focus-visible { background: var(--fi-connect-accent); }

  .connect-topics-grid {
    display: grid;
    gap: .65rem;
    grid-template-columns: repeat(auto-fit, minmax(10rem, 1fr));
    margin: 1.5rem 0 2rem;
  }

  .connect-topic {
    background: var(--fi-connect-topic);
    border-radius: .55rem;
    color: var(--fi-connect-ink);
    font-size: .9rem;
    font-weight: 750;
    padding: .85rem 1rem;
  }

  .connect-bio { display: grid; gap: 2rem; grid-template-columns: 1fr; }
  .connect-bio p { line-height: 1.65; }
  .connect-work-list { list-style: none; margin: 1rem 0 0; padding: 0; }
  .connect-work-list li { border-top: 1px solid var(--fi-connect-line); padding: .65rem 0; }
  .connect-work-list li::before { color: var(--fi-connect-accent-strong); content: "↗"; font-weight: 900; margin-right: .65rem; }
  .connect-links-row { display: flex; flex-wrap: wrap; gap: 1rem 1.25rem; margin-top: 1.5rem; }
  .connect-links-row a { color: var(--fi-connect-blue) !important; font-size: .95rem; font-weight: 800; }
  .connect-topics-list { display: flex; flex-wrap: wrap; gap: .55rem; list-style: none; margin: 1.5rem 0 2rem; padding: 0; }
  .connect-topics-list li { border: 1px solid var(--fi-connect-line); border-radius: 99px; color: var(--fi-connect-muted); font-size: .9rem; padding: .5rem .85rem; }

  .connect-hero { color: var(--fi-connect-hero-ink); }
  .connect-hero .connect-button { background: var(--fi-connect-hero-ink); border-color: var(--fi-connect-hero-ink); color: var(--fi-connect-feature-text) !important; }
  .connect-hero .connect-button--quiet { background: transparent; color: var(--fi-connect-hero-ink) !important; }
  .connect-button--quiet { color: var(--fi-connect-ink) !important; }
  .connect-feature .connect-button { color: var(--fi-connect-hero-ink) !important; }

  @container (min-width: 900px) {
    .connect-hero { grid-template-columns: minmax(0, 1.05fr) minmax(0, .95fr); min-height: 32rem; }
    .connect-feature { grid-template-columns: 1.1fr .9fr; }
    .connect-bio { grid-template-columns: 1.1fr .9fr; }
  }

  @media (min-width: 640px) and (max-width: 1023px) {
    body:has(.connect-page) > header > nav { flex-wrap: wrap; gap: 1rem 2rem; }
    body:has(.connect-page) > header > nav > ul { flex-wrap: wrap; gap: .5rem 1rem; justify-content: flex-end; }
    body:has(.connect-page) > header > nav > ul > li { margin-inline-end: 0; }
  }

  @media (prefers-reduced-motion: reduce) {
    .connect-button, .connect-channel { transition: none; }
  }
</style>

<div class="connect-page">
  <section class="connect-hero" aria-labelledby="connect-title">
    <div>
      <p class="connect-kicker">Kshitij Aggarwal / product · engineering · AI</p>
      <h2 id="connect-title">Keep the conversation going.</h2>
    </div>
    <div class="connect-hero-copy">
      <p>Join the places where I share practical product thinking, AI engineering, and lessons from building real software.</p>
      <div class="connect-actions">
        <a class="connect-button" href="https://chat.whatsapp.com/G1QcCgDVFEV8sAinl3MKwV" target="_blank" rel="noopener">Join the WhatsApp community</a>
        <a class="connect-button connect-button--quiet" href="https://www.youtube.com/@AICodingWithK" target="_blank" rel="noopener">Subscribe on YouTube</a>
      </div>
      <span class="connect-hero-note">Start with one channel. Stay for the ideas, questions and people.</span>
    </div>
  </section>

  <section id="connect" class="connect-section" aria-labelledby="connect-heading">
    <p class="connect-eyebrow">Choose your next step</p>
    <h2 id="connect-heading">Continue the conversation</h2>
    <p class="connect-lead">Choose whichever way you prefer to stay connected. Each channel has a different kind of conversation.</p>
    <div class="connect-channel-grid">
      <article class="connect-channel connect-channel--featured">
        <span class="connect-channel-label">Professional network</span>
        <h3>LinkedIn</h3>
        <p>Talks, product thinking, engineering leadership, events and industry conversations.</p>
        <a class="connect-link" href="https://www.linkedin.com/in/kshitij-aggarwal/" target="_blank" rel="noopener">Connect on LinkedIn ↗</a>
      </article>
      <article class="connect-channel">
        <span class="connect-channel-label">Go deeper</span>
        <h3>YouTube</h3>
        <p>Practical product building, AI engineering, Android, Kotlin and lessons from building real products.</p>
        <a class="connect-link" href="https://www.youtube.com/@AICodingWithK" target="_blank" rel="noopener">Watch on YouTube ↗</a>
      </article>
      <article class="connect-channel">
        <span class="connect-channel-label">Build with the community</span>
        <h3>WhatsApp</h3>
        <p>Discuss vision, ask questions, share what you are building and participate in product and engineering conversations.</p>
        <a class="connect-link" href="https://chat.whatsapp.com/G1QcCgDVFEV8sAinl3MKwV" target="_blank" rel="noopener">Join the WhatsApp community ↗</a>
      </article>
      <article class="connect-channel">
        <span class="connect-channel-label">Short-form ideas</span>
        <h3>Instagram</h3>
        <p>Quick takes on product building, engineering decisions, and lessons from shipping real software.</p>
        <a class="connect-link" href="https://instagram.com/aicodingwithk" target="_blank" rel="noopener">Follow on Instagram ↗</a>
      </article>
    </div>
  </section>

  <section id="consulting" class="connect-section connect-feature" aria-labelledby="consulting-heading">
    <div>
      <p class="connect-eyebrow">For teams building a real product</p>
      <h2 id="consulting-heading">Make the product decision before the AI decision.</h2>
      <p>I work with teams on product development, engineering, AI decisions and agentic workflows, from figuring out whether AI belongs in a workflow to designing and building the right implementation.</p>
    </div>
    <div>
      <div class="connect-topics-grid" role="list">
        <div class="connect-topic" role="listitem">AI Product Fit</div>
        <div class="connect-topic" role="listitem">Product &amp; UX</div>
        <div class="connect-topic" role="listitem">Agentic Workflows</div>
        <div class="connect-topic" role="listitem">MVP Architecture</div>
        <div class="connect-topic" role="listitem">Mobile Engineering</div>
        <div class="connect-topic" role="listitem">Accessibility</div>
      </div>
      <div class="connect-inline-actions">
        <a class="connect-button" href="/contact/contact/">Discuss your vision</a>
        <a class="connect-button connect-button--quiet" href="/contact/contact/">Learn about consulting</a>
      </div>
    </div>
  </section>

  <section id="community" class="connect-section" aria-labelledby="community-heading">
    <p class="connect-eyebrow">A place to keep learning</p>
    <h2 id="community-heading">Want more product-building notes?</h2>
    <p>Occasional notes on AI products, engineering and lessons from building real software, shared in the WhatsApp community.</p>
    <a class="connect-button" href="https://chat.whatsapp.com/G1QcCgDVFEV8sAinl3MKwV" target="_blank" rel="noopener">Join the community</a>
  </section>

  <section id="about" class="connect-section" aria-labelledby="about-heading">
    <p class="connect-eyebrow">A little context</p>
    <h2 id="about-heading">About me</h2>
    <div class="connect-bio">
      <div>
        <p>I am a product and engineering leader focused on building real-world software at the intersection of AI, product design and engineering.</p>
        <p style="font-weight: 800; margin-bottom: .5rem;">Work spans</p>
        <ul class="connect-work-list">
          <li>Product building</li>
          <li>Agentic workflows</li>
          <li>AI-enabled products</li>
          <li>Engineering leadership</li>
          <li>Android / Kotlin / KMP</li>
          <li>Consulting</li>
          <li>Developer education</li>
          <li>Speaking and community work</li>
        </ul>
      </div>
      <div>
        <p>Find the longer version of my work and thinking here:</p>
        <div class="connect-links-row">
          <a href="https://www.linkedin.com/in/kshitij-aggarwal/" target="_blank" rel="noopener">LinkedIn ↗</a>
          <a href="https://www.youtube.com/@AICodingWithK" target="_blank" rel="noopener">YouTube ↗</a>
          <a href="https://chat.whatsapp.com/G1QcCgDVFEV8sAinl3MKwV" target="_blank" rel="noopener">WhatsApp ↗</a>
          <a href="https://instagram.com/aicodingwithk" target="_blank" rel="noopener">Instagram ↗</a>
          <a href="/">funkyidol ↗</a>
        </div>
      </div>
    </div>
  </section>

  <section id="speaking" class="connect-section" aria-labelledby="speaking-heading">
    <p class="connect-eyebrow">For your next event</p>
    <h2 id="speaking-heading">Invite me to speak</h2>
    <p>Topics I speak about:</p>
    <ul class="connect-topics-list">
      <li>AI product building</li>
      <li>AI-native engineering</li>
      <li>Engineering leadership</li>
      <li>Android / Kotlin / KMP</li>
      <li>Accessibility</li>
      <li>Developer productivity</li>
    </ul>
    <a class="connect-button" href="/contact/contact/">Speaking enquiries</a>
  </section>
</div>
