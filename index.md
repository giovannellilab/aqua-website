---
layout: default
title: Home
description: AQUA investigates how microbial hydrogen oxidation modulates hydrogen escape and the long-term fate of planetary water.
---

<section class="hero hero--poster">
  <div class="hero__content">
    <p class="eyebrow">ERC-funded planetary microbiology</p>
    <h1>
      <span>Planets</span>
      <span>have a</span>
      <span>water</span>
      <span>problem.</span>
    </h1>
    <p class="tagline">Microbes might be part of the solution. Or at least part of the accounting, which is usually where nature hides the knife.</p>
    <div class="hero__actions" aria-label="Featured site sections">
      <a class="button button--primary" href="{{ '/science/' | relative_url }}">Read the science</a>
      <a class="button button--ghost" href="{{ '/fieldwork/' | relative_url }}">Follow the fieldwork</a>
    </div>
    <aside class="hero__ribbon">
      <strong>Possibly a bad idea.</strong>
      <span>Definitely worth testing.</span>
    </aside>
  </div>

  <div class="hero__visual" aria-label="Placeholder illustration: planet, ocean, subsurface hydrogen, and microbial life">
    <div class="planet" aria-hidden="true"></div>
    <div class="moon moon--yellow" aria-hidden="true"></div>
    <div class="moon moon--red" aria-hidden="true"></div>
    <div class="ocean" aria-hidden="true"></div>
    <div class="subsurface" aria-hidden="true"></div>
    <div class="vent" aria-hidden="true"></div>
    <div class="microbe-lens" aria-hidden="true">
      <span class="microbe microbe--one"></span>
      <span class="microbe microbe--two"></span>
      <span class="microbe microbe--three"></span>
    </div>
    <p class="hero__label hero__label--top">H2 escape is not a decorative arrow.</p>
    <p class="hero__label hero__label--bottom">TODO: Replace this CSS placeholder with final AQUA illustration.</p>
  </div>

  <div class="hero__stats" aria-label="Project framing">
    <div>
      <span class="stat-icon stat-icon--globe" aria-hidden="true"></span>
      <strong>H2</strong>
      <span>Hydrogen escape</span>
    </div>
    <div>
      <span class="stat-icon stat-icon--flask" aria-hidden="true"></span>
      <strong>Microbes</strong>
      <span>Interference welcome</span>
    </div>
    <div>
      <span class="stat-icon stat-icon--drop" aria-hidden="true"></span>
      <strong>Water</strong>
      <span>Planetary accounting</span>
    </div>
    <div>
      <span class="stat-icon stat-icon--burst" aria-hidden="true"></span>
      <strong>No shortcuts</strong>
      <span>Annoying, but scientific</span>
    </div>
  </div>
</section>

<section class="intro-band">
  <div class="intro-band__text">
    <p class="eyebrow">Mission</p>
    <h2>Water loss is chemistry, physics, and biology arguing in the same room.</h2>
    <p>
      AQUA investigates how microbial hydrogen oxidation can alter the availability
      of hydrogen for atmospheric escape. That matters because hydrogen escape is
      one of the routes by which planets lose water over geological time. The
      project links microbial metabolism, geochemical gradients, atmospheric
      processes, and planetary habitability without sanding off the difficult
      edges.
    </p>
  </div>
  <div class="intro-band__note">
    <p>TODO: Add a precise one-sentence ERC project summary once final grant wording is approved.</p>
  </div>
</section>

<section class="cards poster-panels" aria-label="AQUA research themes">
  <a class="card interactive-panel card--red" href="{{ '/science/' | relative_url }}">
    <p class="card__label">01</p>
    <h2>Hypothesis</h2>
    <p>
      Microbes might modulate escape fluxes before anyone gets sentimental about
      habitability. TODO: Replace with the confirmed AQUA hypothesis text.
    </p>
  </a>
  <a class="card interactive-panel card--blue" href="{{ '/expeditions/' | relative_url }}">
    <p class="card__label">02</p>
    <h2>Expeditions</h2>
    <p>
      Fieldwork goes where hydrogen, water, rock, and microbial metabolism refuse
      to stay in separate conceptual boxes. TODO: Add confirmed sites.
    </p>
  </a>
  <a class="card interactive-panel card--yellow" href="{{ '/approach/' | relative_url }}">
    <p class="card__label">03</p>
    <h2>Approach</h2>
    <p>
      From microbial hydrogen oxidation to planetary water budgets, with the
      inconvenient middle scales left in. TODO: Add methods and models.
    </p>
  </a>
  <a class="card interactive-panel card--red" href="{{ '/team/' | relative_url }}">
    <p class="card__label">04</p>
    <h2>Team</h2>
    <p>
      Scientists, fieldworkers, model builders, and collaborators working across
      microbial metabolism, geochemistry, and planetary escape. TODO: Add people.
    </p>
  </a>
</section>

<section class="split-section" aria-label="AQUA dispatches and opportunities">
  <article class="split-panel split-panel--dispatches">
    <p class="eyebrow">Dispatches</p>
    <h2>Dispatches from the Hydrogen Frontier</h2>
    {% assign latest_dispatches = site.dispatches | sort: "date" | reverse %}
    <div class="dispatch-grid dispatch-grid--home" aria-label="Latest AQUA dispatches">
      {% for dispatch in latest_dispatches limit: 3 %}
        {% include dispatch-card.html dispatch=dispatch compact=true %}
      {% endfor %}
    </div>
    <p><a href="{{ '/dispatches/' | relative_url }}">All dispatches</a></p>
  </article>
  <article class="split-panel split-panel--join">
    <p class="eyebrow">Join</p>
    <h2>The Hydrogen Frontier Needs You</h2>
    <p>
      TODO: Add openings, collaboration calls, student opportunities, and contact
      details for people who enjoy difficult gradients and honest uncertainty.
    </p>
    <p><a href="{{ '/join/' | relative_url }}">Join the team!</a></p>
  </article>
</section>
