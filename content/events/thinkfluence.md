---
title: ""
description: "A practical framework for deciding when AI belongs in a product, what role it should play, and when a simpler solution is better. Presented at Thinkfluence 2026."
slug: "thinkfluence"
showDate: false
showReadingTime: false
showWordCount: false
showTableOfContents: false
showAuthor: false
showBreadcrumbs: false
showPagination: false
type: page
---

<style>
  .tf-hero {
    text-align: center;
    padding: 4rem 1.5rem 3rem;
    max-width: 800px;
    margin: 0 auto;
  }
  .tf-hero h1 {
    font-size: clamp(2rem, 5vw, 3.5rem);
    line-height: 1.15;
    margin-bottom: 0.5rem;
    font-weight: 800;
  }
  .tf-hero .tf-subtitle {
    font-size: 1.25rem;
    color: var(--color-primary);
    font-weight: 600;
    margin-bottom: 1rem;
  }
  .tf-hero .tf-desc {
    font-size: 1.1rem;
    color: var(--colorsecondary, #555);
    line-height: 1.6;
    max-width: 600px;
    margin: 0 auto 2rem;
  }
  .tf-hero .tf-author {
    margin-top: 1.5rem;
    font-size: 0.95rem;
    color: #6b7280;
  }
  .tf-btn-primary {
    display: inline-block;
    background: var(--color-primary, #2563eb);
    color: #fff;
    padding: 0.85rem 2rem;
    border-radius: 8px;
    text-decoration: none;
    font-weight: 600;
    font-size: 1rem;
    transition: opacity 0.2s;
  }
  .tf-btn-primary:hover { opacity: 0.85; color: #fff; }
  .tf-btn-secondary {
    display: inline-block;
    border: 2px solid var(--color-primary, #2563eb);
    color: var(--color-primary, #2563eb);
    padding: 0.75rem 1.5rem;
    border-radius: 8px;
    text-decoration: none;
    font-weight: 600;
    font-size: 0.95rem;
    transition: background 0.2s, color 0.2s;
  }
  .tf-btn-secondary:hover {
    background: var(--color-primary, #2563eb);
    color: #fff;
  }
  .tf-small-note {
    display: block;
    margin-top: 0.75rem;
    font-size: 0.85rem;
    color: #6b7280;
  }
  .tf-section {
    max-width: 800px;
    margin: 0 auto;
    padding: 3rem 1.5rem;
  }
  .tf-section h2 {
    font-size: clamp(1.5rem, 3.5vw, 2.25rem);
    margin-bottom: 1.5rem;
    font-weight: 700;
  }
  .tf-section h3 {
    font-size: 1.25rem;
    margin-top: 2rem;
    margin-bottom: 0.75rem;
  }
  .tf-questions {
    list-style: none;
    padding: 0;
    counter-reset: tf-q;
  }
  .tf-questions li {
    counter-increment: tf-q;
    margin-bottom: 1.75rem;
    padding-left: 3rem;
    position: relative;
  }
  .tf-questions li::before {
    content: counter(tf-q);
    position: absolute;
    left: 0;
    top: 0;
    width: 2rem;
    height: 2rem;
    background: var(--color-primary, #2563eb);
    color: #fff;
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    font-weight: 700;
    font-size: 0.95rem;
  }
  .tf-questions li strong {
    display: block;
    font-size: 1.1rem;
    margin-bottom: 0.25rem;
  }
  .tf-questions li .tf-q-sub {
    color: #666;
    font-size: 0.95rem;
  }
  .tf-blockquote {
    border-left: 4px solid var(--color-primary, #2563eb);
    padding: 1rem 1.5rem;
    margin: 2rem 0;
    background: rgba(37, 99, 235, 0.05);
    border-radius: 0 8px 8px 0;
  }
  .tf-blockquote p {
    margin: 0.5rem 0;
    font-style: italic;
    font-size: 1.1rem;
  }
  .tf-example {
    background: #f8f9fa;
    border-radius: 12px;
    padding: 2rem;
    margin: 1.5rem 0;
  }
  .tf-example .tf-label {
    display: inline-block;
    font-size: 0.8rem;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.05em;
    padding: 0.25rem 0.75rem;
    border-radius: 4px;
    margin-bottom: 0.75rem;
  }
  .tf-example .tf-label-weak {
    background: #fee2e2;
    color: #dc2626;
  }
  .tf-example .tf-label-better {
    background: #dcfce7;
    color: #16a34a;
  }
  .tf-example .tf-label-takeaway {
    background: #dbeafe;
    color: #2563eb;
  }
  .tf-example-note {
    color: #6b7280;
    font-size: 0.95rem;
  }
  .tf-quiz-scenario {
    border: 1px solid #e5e7eb;
    border-radius: 12px;
    margin-bottom: 1rem;
    overflow: hidden;
  }
  .tf-quiz-scenario summary {
    padding: 1rem 1.25rem;
    cursor: pointer;
    font-weight: 600;
    font-size: 1rem;
    list-style: none;
    display: flex;
    align-items: center;
    gap: 0.75rem;
  }
  .tf-quiz-scenario summary::before {
    content: "▸";
    transition: transform 0.2s;
  }
  .tf-quiz-scenario[open] summary::before {
    transform: rotate(90deg);
  }
  .tf-quiz-scenario summary::-webkit-details-marker { display: none; }
  .tf-quiz-inner {
    padding: 0 1.25rem 1.25rem;
  }
  .tf-quiz-btns {
    display: flex;
    gap: 0.75rem;
    margin: 1rem 0;
    flex-wrap: wrap;
  }
  .tf-quiz-btn {
    padding: 0.75rem 1.25rem;
    border-radius: 8px;
    border: 2px solid #e5e7eb;
    background: #fff;
    color: #1f2937;
    font-weight: 600;
    cursor: pointer;
    font-size: 0.95rem;
    transition: border-color 0.2s, background 0.2s;
  }
  .tf-quiz-btn:hover {
    border-color: var(--color-primary, #2563eb);
  }
  .tf-quiz-btn:focus-visible {
    outline: 2px solid var(--color-primary, #2563eb);
    outline-offset: 2px;
  }
  .tf-quiz-btn.selected {
    background: var(--color-primary, #2563eb);
    color: #fff;
    border-color: var(--color-primary, #2563eb);
  }
  .tf-quiz-answer {
    display: none;
    padding: 1rem;
    border-radius: 8px;
    background: #f0fdf4;
    margin-top: 0.5rem;
    font-size: 0.95rem;
    line-height: 1.6;
  }
  .tf-quiz-answer.visible { display: block; }
  .tf-quiz-answer.tf-quiz-wrong {
    background: #fef2f2;
  }
  .tf-ladder {
    list-style: none;
    padding: 0;
    counter-reset: tf-ladder;
    max-width: 500px;
  }
  .tf-ladder li {
    counter-increment: tf-ladder;
    padding: 1rem 1rem 1rem 3.5rem;
    margin-bottom: 0.5rem;
    background: #f8f9fa;
    border-radius: 8px;
    font-weight: 500;
    position: relative;
    border-left: 4px solid transparent;
    transition: border-color 0.2s;
  }
  .tf-ladder li:nth-child(1) { border-left-color: #d1d5db; }
  .tf-ladder li:nth-child(2) { border-left-color: #93c5fd; }
  .tf-ladder li:nth-child(3) { border-left-color: #60a5fa; }
  .tf-ladder li:nth-child(4) { border-left-color: #3b82f6; }
  .tf-ladder li:nth-child(5) { border-left-color: #2563eb; }
  .tf-ladder li:nth-child(6) { border-left-color: #1d4ed8; }
  .tf-ladder li::before {
    content: counter(tf-ladder);
    position: absolute;
    left: 0.75rem;
    top: 50%;
    transform: translateY(-50%);
    font-weight: 700;
    color: #6b7280;
    font-size: 0.9rem;
  }
  .tf-cards-grid {
    display: grid;
    grid-template-columns: 1fr;
    gap: 1rem;
    margin: 1.5rem 0;
  }
  @media (min-width: 640px) {
    .tf-cards-grid { grid-template-columns: repeat(2, 1fr); gap: 1.25rem; }
  }
  @media (min-width: 1024px) {
    .tf-cards-grid { grid-template-columns: repeat(4, 1fr); gap: 1rem; }
  }
  .tf-card {
    border: 1px solid #e5e7eb;
    border-radius: 12px;
    padding: 1.25rem;
    display: flex;
    flex-direction: column;
    transition: border-color 0.2s, box-shadow 0.2s;
    background: #fff;
  }
  .tf-card:hover {
    border-color: var(--color-primary, #2563eb);
    box-shadow: 0 4px 12px rgba(37, 99, 235, 0.08);
  }
  .tf-card h3 {
    font-size: 1.15rem;
    margin: 0 0 0.2rem;
    font-weight: 700;
  }
  .tf-card .tf-card-sub {
    font-size: 0.75rem;
    color: #6b7280;
    margin-bottom: 0.5rem;
    text-transform: uppercase;
    letter-spacing: 0.03em;
    font-weight: 500;
  }
  .tf-card p {
    font-size: 0.875rem;
    color: #555;
    line-height: 1.5;
    flex: 1;
    margin: 0;
  }
  .tf-card .tf-card-cta {
    margin-top: 0.75rem;
  }
  .tf-card .tf-btn-secondary {
    font-size: 0.8rem;
    padding: 0.5rem 1rem;
    display: inline-block;
    width: 100%;
    text-align: center;
    box-sizing: border-box;
  }
  .tf-topics-grid {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 0.75rem;
    margin: 1.5rem 0;
  }
  @media (min-width: 640px) {
    .tf-topics-grid { grid-template-columns: repeat(3, 1fr); }
  }
  .tf-topic-tag {
    background: #f3f4f6;
    padding: 0.75rem 1rem;
    border-radius: 8px;
    font-size: 0.95rem;
    font-weight: 500;
    text-align: center;
  }
  .tf-form-group {
    margin-bottom: 1.25rem;
  }
  .tf-form-group label {
    display: block;
    font-weight: 600;
    margin-bottom: 0.4rem;
    font-size: 0.95rem;
  }
  .tf-form-group .tf-required {
    color: #dc2626;
  }
  .tf-form-group input,
  .tf-form-group textarea,
  .tf-form-group select {
    width: 100%;
    padding: 0.7rem 1rem;
    border: 1px solid #d1d5db;
    border-radius: 8px;
    font-size: 1rem;
    font-family: inherit;
    background: #fff;
    box-sizing: border-box;
  }
  .tf-form-group textarea {
    min-height: 100px;
    resize: vertical;
  }
  .tf-form-group input:focus,
  .tf-form-group textarea:focus,
  .tf-form-group select:focus {
    outline: 2px solid var(--color-primary, #2563eb);
    outline-offset: 1px;
    border-color: var(--color-primary, #2563eb);
  }
  .tf-form-group input::placeholder,
  .tf-form-group textarea::placeholder {
    color: #6b7280;
  }
  .tf-form-actions {
    display: flex;
    gap: 1rem;
    flex-wrap: wrap;
    margin-top: 1.5rem;
  }
  .tf-form-note {
    font-size: 0.85rem;
    color: #6b7280;
    margin-top: 0.75rem;
  }
  .tf-bio {
    display: flex;
    gap: 1.5rem;
    flex-wrap: wrap;
    align-items: flex-start;
  }
  .tf-bio-text { flex: 1; min-width: 280px; }
  .tf-work-list {
    list-style: none;
    padding: 0;
    margin: 1rem 0;
  }
  .tf-work-list li {
    padding: 0.35rem 0;
    font-size: 0.95rem;
  }
  .tf-work-list li::before {
    content: "→ ";
    color: var(--color-primary, #2563eb);
  }
  .tf-links-row {
    display: flex;
    gap: 1rem;
    flex-wrap: wrap;
    margin-top: 1rem;
  }
  .tf-links-row a {
    font-size: 0.95rem;
    font-weight: 500;
  }
  .tf-topics-list {
    list-style: none;
    padding: 0;
    display: flex;
    flex-wrap: wrap;
    gap: 0.5rem;
    margin: 1rem 0;
  }
  .tf-topics-list li {
    background: #f3f4f6;
    padding: 0.5rem 1rem;
    border-radius: 20px;
    font-size: 0.9rem;
    font-weight: 500;
  }
  .tf-divider {
    border: none;
    border-top: 1px solid #e5e7eb;
    margin: 0;
  }

  /* ── Dark mode ── */
  .dark .tf-hero .tf-desc { color: #d1d5db; }
  .dark .tf-hero .tf-author { color: #9ca3af; }
  .dark .tf-small-note { color: #9ca3af; }
  .dark .tf-questions li .tf-q-sub { color: #d1d5db; }
  .dark .tf-example { background: #1f2937; }
  .dark .tf-quiz-scenario { border-color: #374151; }
  .dark .tf-quiz-scenario summary { color: #e5e7eb; }
  .dark .tf-quiz-btn { border-color: #374151; background: #111827; color: #e5e7eb; }
  .dark .tf-quiz-answer { background: #064e3b; color: #d1d5db; }
  .dark .tf-quiz-answer.tf-quiz-wrong { background: #450a0a; color: #d1d5db; }
  .dark .tf-ladder li { background: #1f2937; color: #e5e7eb; }
  .dark .tf-ladder li::before { color: #6b7280; }
  .dark .tf-card { border-color: #374151; background: #111827; }
  .dark .tf-card:hover { box-shadow: 0 4px 12px rgba(37, 99, 235, 0.15); }
  .dark .tf-card h3 { color: #f3f4f6; }
  .dark .tf-card .tf-card-sub { color: #9ca3af; }
  .dark .tf-card p { color: #d1d5db; }
  .dark .tf-topic-tag { background: #374151; color: #e5e7eb; }
  .dark .tf-form-group label { color: #e5e7eb; }
  .dark .tf-form-group input,
  .dark .tf-form-group textarea,
  .dark .tf-form-group select {
    border-color: #4b5563;
    background: #111827;
    color: #e5e7eb;
  }
  .dark .tf-form-group select option { background: #111827; color: #e5e7eb; }
  .dark .tf-form-note { color: #9ca3af; }
  .dark .tf-topics-list li { background: #374151; color: #e5e7eb; }
  .dark .tf-divider { border-top-color: #374151; }
  .dark .tf-blockquote { background: rgba(37, 99, 235, 0.1); }
</style>

<!-- SECTION 1 — Hero -->
<section class="tf-hero" aria-label="Event introduction">
  <h1>How NOT to Add AI to Your Product</h1>
  <p class="tf-subtitle">Thinkfluence 2026</p>
  <p class="tf-desc">A practical product-building framework for deciding: whether AI belongs in your product, where it should be used, and how much responsibility it should have.</p>
  <a href="#framework" class="tf-btn-primary">Get the framework ↓</a>
  <span class="tf-small-note">No signup required.</span>
  <p class="tf-author">Kshitij Aggarwal — Product · Engineering · AI</p>
</section>

<hr class="tf-divider">

<!-- SECTION 2 — The Five Questions -->
<section id="framework" class="tf-section" aria-label="The Five Questions framework">
  <h2>Before You Add AI, Ask These 5 Questions</h2>
  <ol class="tf-questions">
    <li>
      <strong>What problem are we actually solving?</strong>
      <span class="tf-q-sub">Can the problem be explained without mentioning AI?</span>
    </li>
    <li>
      <strong>What gets better for the user?</strong>
      <span class="tf-q-sub">Does the experience become: faster, easier, cheaper, more personalised, more accessible, more accurate, or newly possible?</span>
    </li>
    <li>
      <strong>Why AI?</strong>
      <span class="tf-q-sub">Could this be solved better with: a button, search, filters, rules, traditional automation, better information architecture, better UX?</span>
    </li>
    <li>
      <strong>What happens when AI gets it wrong?</strong>
      <span class="tf-q-sub">Consider: detection, correction, reversibility, human review, cost of failure, trust.</span>
    </li>
    <li>
      <strong>Is the extra complexity worth it?</strong>
      <span class="tf-q-sub">AI may introduce: latency, cost, unpredictability, privacy considerations, monitoring, failure handling, provider/model dependencies.</span>
    </li>
  </ol>

  <div class="tf-blockquote" role="note">
    <p>Don't start with AI. Start with the product.</p>
    <p>Use as much AI as the problem deserves.</p>
  </div>
</section>



<hr class="tf-divider">

<!-- SECTION 4 — Expense Example -->
<section class="tf-section" aria-label="Expense assistant example">
  <h2>AI Expense Assistant vs Better Expense Product</h2>

  <p style="font-size:1.05rem; margin-bottom:1.5rem;">The starting requirement sounds reasonable: <em>"We need an AI Expense Assistant."</em></p>

  <div class="tf-example">
    <span class="tf-label tf-label-weak">Weak approach</span>
    <p>Build a chatbot that asks the user: How much? What category? Which merchant? What date?</p>
    <p class="tf-example-note">The user still does all the work. The AI just asks questions.</p>
  </div>

  <div class="tf-example">
    <span class="tf-label tf-label-better">Better product</span>
    <p><strong>Actual user problem:</strong> "Users hate manually copying information from receipts."</p>
    <p style="margin-top:0.75rem;"><strong>Better flow:</strong> Take a photo → AI extracts merchant, date, amount, tax, category → User reviews → Confirm.</p>
  </div>

  <div class="tf-example">
    <span class="tf-label tf-label-takeaway">Key takeaway</span>
    <p style="font-weight:600;">The feature isn't "AI receipt understanding." The feature is "Submit an expense in seconds."</p>
  </div>
</section>

<hr class="tf-divider">

<!-- SECTION 5 — Interactive AI Quiz -->
<section id="ai-quiz" class="tf-section" aria-label="AI quiz">
  <h2>Does This Need AI?</h2>
  <p>Test your instincts. Pick a side for each scenario, then reveal the answer.</p>

  <div class="tf-quiz-scenario">
    <summary>A. "Users keep forgetting where Dark Mode is."</summary>
    <div class="tf-quiz-inner">
      <div class="tf-quiz-btns" role="radiogroup" aria-label="Your answer for scenario A">
        <button class="tf-quiz-btn" data-scenario="a" data-pick="ai" type="button">AI</button>
        <button class="tf-quiz-btn" data-scenario="a" data-pick="no" type="button">Probably not</button>
      </div>
      <div class="tf-quiz-answer" id="answer-a" role="region" aria-live="polite">
        <strong>Probably not.</strong> This is a navigation, search, and information architecture problem. Users can't find it. Surface it better. AI adds nothing here.
      </div>
    </div>
  </div>

  <div class="tf-quiz-scenario">
    <summary>B. "Summarise recurring complaints from 600 customer reviews."</summary>
    <div class="tf-quiz-inner">
      <div class="tf-quiz-btns" role="radiogroup" aria-label="Your answer for scenario B">
        <button class="tf-quiz-btn" data-scenario="b" data-pick="ai" type="button">AI</button>
        <button class="tf-quiz-btn" data-scenario="b" data-pick="no" type="button">Probably not</button>
      </div>
      <div class="tf-quiz-answer" id="answer-b" role="region" aria-live="polite">
        <strong>Strong AI candidate.</strong> Large volume, unstructured text, summarisation. This is exactly what language models are good at.
      </div>
    </div>
  </div>

  <div class="tf-quiz-scenario">
    <summary>C. "Find black running shoes, size 9, under ₹5,000."</summary>
    <div class="tf-quiz-inner">
      <div class="tf-quiz-btns" role="radiogroup" aria-label="Your answer for scenario C">
        <button class="tf-quiz-btn" data-scenario="c" data-pick="ai" type="button">AI</button>
        <button class="tf-quiz-btn" data-scenario="c" data-pick="no" type="button">Probably not</button>
      </div>
      <div class="tf-quiz-answer" id="answer-c" role="region" aria-live="polite">
        <strong>Maybe both.</strong> AI can handle natural-language input ("find me…"). But traditional filters and comparison UI are better for browsing, comparing, and deciding. Use each where it's strongest.
      </div>
    </div>
  </div>

  <div class="tf-quiz-scenario">
    <summary>D. "Automatically reject an employee's expense because AI thinks it looks suspicious."</summary>
    <div class="tf-quiz-inner">
      <div class="tf-quiz-btns" role="radiogroup" aria-label="Your answer for scenario D">
        <button class="tf-quiz-btn" data-scenario="d" data-pick="ai" type="button">AI</button>
        <button class="tf-quiz-btn" data-scenario="d" data-pick="no" type="button">Probably not</button>
      </div>
      <div class="tf-quiz-answer" id="answer-d" role="region" aria-live="polite">
        <strong>Requires deeper thought.</strong> Consider the cost of being wrong. An employee gets wrongly flagged, their expense is rejected, and trust erodes. Should AI <em>recommend</em> a review, or should it <em>decide</em>? Usually, recommend.
      </div>
    </div>
  </div>
</section>

<hr class="tf-divider">

<!-- SECTION 6 — AI Autonomy Ladder -->
<section id="autonomy-ladder" class="tf-section" aria-label="AI autonomy ladder">
  <h2>How Much Should AI Do?</h2>
  <p>Not every problem needs the same level of AI involvement. Think of autonomy as a ladder. Start at the bottom.</p>

  <ol class="tf-ladder">
    <li>No AI</li>
    <li>AI suggests</li>
    <li>AI assists</li>
    <li>AI prepares an action</li>
    <li>AI acts after confirmation</li>
    <li>AI acts autonomously</li>
  </ol>

  <div class="tf-blockquote" role="note">
    <p>More capability does not automatically justify more autonomy.</p>
  </div>
</section>

<hr class="tf-divider">

<!-- SECTION 7 — Continue the Conversation -->
<section id="connect" class="tf-section" aria-label="Connect and continue the conversation">
  <h2>Continue the Conversation</h2>
  <p>Choose whichever way you prefer to stay connected.</p>

  <div class="tf-cards-grid">
    <div class="tf-card">
      <h3>LinkedIn</h3>
      <p class="tf-card-sub">Professional network</p>
      <p>Talks, product thinking, engineering leadership, events and industry conversations.</p>
      <div class="tf-card-cta">
        <a href="https://www.linkedin.com/in/kshitij-aggarwal/" class="tf-btn-secondary" target="_blank" rel="noopener">Connect on LinkedIn</a>
      </div>
    </div>
    <div class="tf-card">
      <h3>YouTube</h3>
      <p class="tf-card-sub">Go deeper</p>
      <p>Practical product building, AI engineering, Android, Kotlin and lessons from building real products.</p>
      <div class="tf-card-cta">
        <a href="https://www.youtube.com/@AICodingWithK" class="tf-btn-secondary" target="_blank" rel="noopener">Watch on YouTube</a>
      </div>
    </div>
    <div class="tf-card">
      <h3>Discord</h3>
      <p class="tf-card-sub">Build with the community</p>
      <p>Discuss vision, ask questions, share what you're building and participate in product/engineering conversations.</p>
      <div class="tf-card-cta">
        <a href="https://discord.gg/DE9xUZr7pZ" class="tf-btn-secondary" target="_blank" rel="noopener">Join Discord</a>
      </div>
    </div>
    <div class="tf-card">
      <h3>Instagram</h3>
      <p class="tf-card-sub">Short form content</p>
      <p>Quick takes on product building, engineering decisions, and lessons from shipping real software.</p>
      <div class="tf-card-cta">
        <a href="https://instagram.com/aicodingwithk" class="tf-btn-secondary" target="_blank" rel="noopener">Follow on Instagram</a>
      </div>
    </div>
  </div>
</section>



<!-- SECTION 9 — Consulting CTA -->
<section id="consulting" class="tf-section" aria-label="Consulting">
  <h2>Building a Real Product?</h2>
  <p>I work with teams on Product development, Engineering, AI Decisions and Agentic workflows, from figuring out whether AI belongs in a workflow to designing and building the right implementation.</p>

  <div class="tf-topics-grid" role="list">
    <div class="tf-topic-tag" role="listitem">AI Product Fit</div>
    <div class="tf-topic-tag" role="listitem">Product &amp; UX</div>
    <div class="tf-topic-tag" role="listitem">Agentic Workflows</div>
    <div class="tf-topic-tag" role="listitem">MVP Architecture</div>
    <div class="tf-topic-tag" role="listitem">Mobile Engineering</div>
    <div class="tf-topic-tag" role="listitem">Accessibility</div>
  </div>

  <div style="display:flex; gap:1rem; flex-wrap:wrap; margin-top:1.5rem;">
    <a href="/contact/" class="tf-btn-primary">Discuss Your Vision</a>
    <a href="/contact/" class="tf-btn-secondary">Learn about consulting</a>
  </div>
</section>



<!-- SECTION 11 — Community -->
<section id="community" class="tf-section" aria-label="Join the community">
  <h2>Want More Product-Building Notes?</h2>
  <p>Occasional notes on AI products, engineering and lessons from building real software — shared in the Discord community.</p>
  <a href="https://discord.gg/DE9xUZr7pZ" class="tf-btn-primary" target="_blank" rel="noopener" style="margin-top:1rem;">Join the Discord</a>
</section>

<hr class="tf-divider">

<!-- SECTION 12 — About Kshitij -->
<section id="about" class="tf-section" aria-label="About Kshitij">
  <h2>About Me</h2>
  <div class="tf-bio">
    <div class="tf-bio-text">
      <p>I'm a product and engineering leader focused on building real-world software at the intersection of AI, product design and engineering.</p>
      <p style="font-weight:600; margin-top:1.5rem; margin-bottom:0.5rem;">Work spans</p>
      <ul class="tf-work-list">
        <li>Product building</li>
        <li>Agentic Workflows</li>
        <li>AI-enabled products</li>
        <li>Engineering leadership</li>
        <li>Android / Kotlin / KMP</li>
        <li>Consulting</li>
        <li>Developer education</li>
        <li>Speaking and community work</li>
      </ul>
      <div class="tf-links-row">
        <a href="https://www.linkedin.com/in/kshitij-aggarwal/" target="_blank" rel="noopener">LinkedIn</a>
        <a href="https://www.youtube.com/@AICodingWithK" target="_blank" rel="noopener">YouTube</a>
        <a href="https://discord.gg/DE9xUZr7pZ" target="_blank" rel="noopener">Discord</a>
        <a href="/">funkyidol</a>
      </div>
    </div>
  </div>
</section>

<hr class="tf-divider">

<!-- SECTION 13 — Speaking -->
<section id="speaking" class="tf-section" aria-label="Speaking enquiries">
  <h2>Invite Me to Speak</h2>
  <p>Topics I speak about:</p>
  <ul class="tf-topics-list">
    <li>AI product building</li>
    <li>AI-native engineering</li>
    <li>Engineering leadership</li>
    <li>Android / Kotlin / KMP</li>
    <li>Accessibility</li>
    <li>Developer productivity</li>
  </ul>
  <a href="/contact/" class="tf-btn-secondary" style="margin-top:1rem;">Speaking enquiries</a>
</section>

<script>
(function() {
  // Quiz buttons
  var quizBtns = document.querySelectorAll('.tf-quiz-btn');
  quizBtns.forEach(function(btn) {
    btn.addEventListener('click', function() {
      var scenario = btn.getAttribute('data-scenario');
      var answer = document.getElementById('answer-' + scenario);
      // Mark all buttons in this group
      var siblings = btn.parentElement.querySelectorAll('.tf-quiz-btn');
      siblings.forEach(function(s) { s.classList.remove('selected'); });
      btn.classList.add('selected');
      // Show answer
      if (answer) {
        answer.classList.add('visible');
        if (btn.getAttribute('data-pick') === 'ai') {
          answer.classList.add('tf-quiz-wrong');
        } else {
          answer.classList.remove('tf-quiz-wrong');
        }
      }
    });
  });
})();
</script>
