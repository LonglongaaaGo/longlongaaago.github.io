---
permalink: /
title: "Wanglong Lu"
excerpt: ""
author_profile: false
redirect_from:
  - /about/
  - /about.html
---

<style>
  :root {
    --wl-ink: #20221f;
    --wl-muted: #626a64;
    --wl-soft: #f5f6f1;
    --wl-panel: #ffffff;
    --wl-border: #d9ded5;
    --wl-blue: #2c638f;
    --wl-green: #55766a;
    --wl-gold: #a8752a;
    --wl-red: #a15045;
  }

  body {
    background: var(--wl-soft);
  }

  #main {
    max-width: 1180px;
    padding-left: 18px;
    padding-right: 18px;
  }

  #main .page {
    float: none;
    width: 100%;
    padding-right: 0;
  }

  #main .page__inner-wrap {
    float: none;
    width: 100%;
  }

  #main .page__title,
  #main .page__meta {
    display: none;
  }

  #main .page__content {
    font-size: 1rem;
    line-height: 1.68;
  }

  .wl-home,
  .wl-home * {
    box-sizing: border-box;
  }

  .wl-home {
    color: var(--wl-ink);
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Helvetica, Arial, sans-serif;
    margin: 0 auto 48px;
  }

  .wl-home a {
    color: var(--wl-blue);
    text-decoration: none;
  }

  .wl-home a:hover {
    color: var(--wl-red);
    text-decoration: underline;
  }

  .wl-shell {
    align-items: center;
    background: #1f2825;
    border: 1px solid #151c1a;
    border-radius: 8px;
    color: #f0f4ee;
    display: flex;
    gap: 18px;
    justify-content: space-between;
    margin: 10px 0 28px;
    min-height: 56px;
    padding: 12px 16px;
  }

  .wl-prompt {
    color: #dce7dd;
    font-family: "SFMono-Regular", Consolas, "Liberation Mono", Menlo, monospace;
    font-size: 0.92rem;
    overflow-wrap: anywhere;
  }

  .wl-prompt strong {
    color: #f7c870;
    font-weight: 700;
  }

  .wl-nav {
    align-items: center;
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
    justify-content: flex-end;
  }

  .wl-nav a,
  .wl-button {
    align-items: center;
    border: 1px solid var(--wl-border);
    border-radius: 8px;
    display: inline-flex;
    gap: 7px;
    min-height: 34px;
    padding: 6px 10px;
    white-space: nowrap;
  }

  .wl-nav a {
    border-color: rgba(240, 244, 238, 0.24);
    color: #f0f4ee;
    font-size: 0.84rem;
  }

  .wl-nav a:hover {
    background: rgba(240, 244, 238, 0.12);
    color: #ffffff;
    text-decoration: none;
  }

  .wl-hero {
    display: grid;
    gap: 28px;
    grid-template-columns: minmax(230px, 310px) minmax(0, 1fr);
    margin-bottom: 38px;
  }

  .wl-identity {
    align-self: start;
    background: var(--wl-panel);
    border: 1px solid var(--wl-border);
    border-radius: 8px;
    padding: 16px;
  }

  .wl-portrait {
    aspect-ratio: 1 / 1;
    border-radius: 8px;
    display: block;
    height: auto;
    object-fit: cover;
    width: 100%;
  }

  .wl-name {
    font-size: clamp(1.65rem, 2vw, 2rem);
    line-height: 1.12;
    margin: 16px 0 4px;
  }

  .wl-role {
    color: var(--wl-muted);
    font-size: 0.96rem;
    margin: 0 0 14px;
  }

  .wl-contact {
    color: var(--wl-muted);
    display: grid;
    font-size: 0.88rem;
    gap: 6px;
    margin: 14px 0 0;
    overflow-wrap: anywhere;
  }

  .wl-links {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
    margin-top: 16px;
  }

  .wl-button {
    background: #f8faf6;
    color: var(--wl-ink);
    font-size: 0.84rem;
  }

  .wl-button:hover {
    border-color: #bfc8bd;
    color: var(--wl-blue);
    text-decoration: none;
  }

  .wl-intro {
    min-width: 0;
    padding-top: 6px;
  }

  .wl-kicker {
    color: var(--wl-green);
    font-family: "SFMono-Regular", Consolas, "Liberation Mono", Menlo, monospace;
    font-size: 0.9rem;
    font-weight: 700;
    margin: 0 0 12px;
  }

  .wl-headline {
    font-size: clamp(2rem, 4vw, 4.1rem);
    line-height: 1.04;
    margin: 0 0 18px;
    max-width: 860px;
  }

  .wl-lead {
    color: #3f4842;
    font-size: clamp(1.02rem, 1.45vw, 1.2rem);
    line-height: 1.72;
    margin: 0 0 16px;
    max-width: 860px;
  }

  .wl-focus {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
    margin: 20px 0 0;
  }

  .wl-chip {
    background: #e8eee7;
    border: 1px solid #d4ddd2;
    border-radius: 8px;
    color: #34423b;
    display: inline-flex;
    font-size: 0.84rem;
    font-weight: 650;
    line-height: 1.2;
    padding: 7px 10px;
  }

  .wl-chip.is-blue {
    background: #e6eef4;
    border-color: #cddbe5;
    color: #264d68;
  }

  .wl-chip.is-gold {
    background: #f4ecdc;
    border-color: #e4d2ad;
    color: #684a1d;
  }

  .wl-section {
    margin-top: 42px;
  }

  .wl-section-head {
    align-items: end;
    border-bottom: 1px solid var(--wl-border);
    display: flex;
    gap: 14px;
    justify-content: space-between;
    margin-bottom: 18px;
    padding-bottom: 10px;
  }

  .wl-section h2 {
    font-family: "SFMono-Regular", Consolas, "Liberation Mono", Menlo, monospace;
    font-size: 1rem;
    line-height: 1.3;
    margin: 0;
  }

  .wl-section-link {
    font-size: 0.88rem;
    white-space: nowrap;
  }

  .wl-grid {
    display: grid;
    gap: 14px;
  }

  .wl-grid.two {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }

  .wl-grid.three {
    grid-template-columns: repeat(3, minmax(0, 1fr));
  }

  .wl-item {
    background: var(--wl-panel);
    border: 1px solid var(--wl-border);
    border-radius: 8px;
    min-width: 0;
    padding: 16px;
  }

  .wl-item h3,
  .wl-paper h3 {
    font-size: 1.02rem;
    line-height: 1.35;
    margin: 0 0 6px;
  }

  .wl-meta {
    color: var(--wl-muted);
    font-size: 0.88rem;
    line-height: 1.45;
    margin: 0;
  }

  .wl-item p {
    color: #465049;
    font-size: 0.94rem;
    margin: 10px 0 0;
  }

  .wl-overview {
    display: grid;
    gap: 18px;
    grid-template-columns: minmax(0, 1.05fr) minmax(240px, 0.95fr);
  }

  .wl-overview-copy {
    color: #3f4842;
    font-size: 1.02rem;
    line-height: 1.72;
    margin: 0;
  }

  .wl-overview-visual {
    appearance: none;
    background: #f7f8f3;
    border: 1px solid var(--wl-border);
    border-radius: 8px;
    color: inherit;
    cursor: zoom-in;
    display: block;
    font: inherit;
    min-height: 280px;
    overflow: hidden;
    padding: 0;
    position: relative;
    text-align: left;
    width: 100%;
  }

  .wl-overview-visual:focus {
    box-shadow: 0 0 0 3px rgba(44, 99, 143, 0.22);
    outline: none;
  }

  .wl-overview-visual:hover {
    text-decoration: none;
  }

  .wl-overview-visual img {
    display: block;
    height: 100%;
    min-height: 280px;
    object-fit: contain;
    padding: 0;
    width: 100%;
  }

  .wl-zoom-icon {
    background: rgba(255, 255, 255, 0.92);
    border: 1px solid var(--wl-border);
    border-radius: 8px;
    bottom: 12px;
    box-shadow: 0 8px 24px rgba(32, 34, 31, 0.12);
    height: 34px;
    position: absolute;
    right: 12px;
    width: 34px;
  }

  .wl-zoom-icon::before {
    border: 2px solid var(--wl-blue);
    border-radius: 50%;
    content: "";
    height: 12px;
    left: 8px;
    position: absolute;
    top: 7px;
    width: 12px;
  }

  .wl-zoom-icon::after {
    background: var(--wl-blue);
    content: "";
    height: 2px;
    left: 19px;
    position: absolute;
    top: 21px;
    transform: rotate(45deg);
    transform-origin: left center;
    width: 9px;
  }

  .wl-lightbox {
    align-items: center;
    background: rgba(20, 24, 22, 0.82);
    display: flex;
    inset: 0;
    justify-content: center;
    opacity: 0;
    padding: 28px;
    pointer-events: none;
    position: fixed;
    transition: opacity 160ms ease;
    z-index: 10000;
  }

  .wl-lightbox[hidden] {
    display: none;
  }

  .wl-lightbox.is-open {
    opacity: 1;
    pointer-events: auto;
  }

  .wl-lightbox-lock {
    overflow: hidden;
  }

  .wl-lightbox-backdrop {
    appearance: none;
    background: transparent;
    border: 0;
    cursor: zoom-out;
    inset: 0;
    padding: 0;
    position: absolute;
  }

  .wl-lightbox-frame {
    background: #f7f8f3;
    border: 1px solid var(--wl-border);
    border-radius: 8px;
    box-shadow: 0 22px 70px rgba(0, 0, 0, 0.34);
    max-height: 88vh;
    max-width: min(1120px, 94vw);
    padding: 14px;
    position: relative;
    z-index: 1;
  }

  .wl-lightbox-frame img {
    display: block;
    max-height: calc(88vh - 28px);
    max-width: 100%;
    object-fit: contain;
  }

  .wl-lightbox-close {
    align-items: center;
    appearance: none;
    background: #ffffff;
    border: 1px solid var(--wl-border);
    border-radius: 8px;
    color: var(--wl-ink);
    cursor: pointer;
    display: inline-flex;
    font-size: 1rem;
    font-weight: 800;
    height: 34px;
    justify-content: center;
    line-height: 1;
    position: absolute;
    right: 18px;
    text-decoration: none;
    top: 18px;
    width: 34px;
    z-index: 2;
  }

  .wl-lightbox-close:hover {
    color: var(--wl-red);
    text-decoration: none;
  }

  .wl-papers {
    display: grid;
    gap: 16px;
  }

  .wl-paper {
    background: var(--wl-panel);
    border: 1px solid var(--wl-border);
    border-radius: 8px;
    display: grid;
    gap: 16px;
    grid-template-columns: 240px minmax(0, 1fr);
    overflow: hidden;
  }

  .wl-paper-media {
    background: #eef2ef;
    min-height: 154px;
    position: relative;
  }

  .wl-paper-media img {
    display: block;
    height: 100%;
    object-fit: contain;
    padding: 10px;
    width: 100%;
  }

  .wl-badge {
    background: var(--wl-blue);
    border-radius: 8px;
    color: #ffffff;
    font-size: 0.76rem;
    font-weight: 700;
    left: 10px;
    line-height: 1;
    padding: 6px 8px;
    position: absolute;
    top: 10px;
  }

  .wl-badge.green {
    background: var(--wl-green);
  }

  .wl-badge.gold {
    background: var(--wl-gold);
  }

  .wl-badge.red {
    background: var(--wl-red);
  }

  .wl-paper-body {
    min-width: 0;
    padding: 16px 16px 16px 0;
  }

  .wl-authors {
    color: #465049;
    font-size: 0.9rem;
    line-height: 1.48;
    margin: 0 0 6px;
  }

  .wl-venue {
    color: var(--wl-muted);
    font-size: 0.88rem;
    line-height: 1.45;
    margin: 0 0 10px;
  }

  .wl-desc {
    color: #3f4842;
    font-size: 0.94rem;
    line-height: 1.58;
    margin: 0 0 12px;
  }

  .wl-paper-links {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
  }

  .wl-paper-links a {
    border: 1px solid var(--wl-border);
    border-radius: 8px;
    color: var(--wl-ink);
    font-size: 0.82rem;
    padding: 5px 9px;
  }

  .wl-paper-links a:hover {
    border-color: #bfc8bd;
    color: var(--wl-blue);
    text-decoration: none;
  }

  .wl-systems {
    display: grid;
    gap: 14px;
    grid-template-columns: repeat(3, minmax(0, 1fr));
  }

  .wl-system {
    background: var(--wl-panel);
    border: 1px solid var(--wl-border);
    border-radius: 8px;
    display: flex;
    flex-direction: column;
    min-width: 0;
    overflow: hidden;
  }

  .wl-system-media {
    align-items: center;
    background: #eef2ef;
    display: flex;
    height: 164px;
    justify-content: center;
    overflow: hidden;
  }

  .wl-system-media img {
    display: block;
    height: 100%;
    object-fit: contain;
    padding: 10px;
    width: 100%;
  }

  .wl-system-terminal {
    align-items: flex-start;
    background: #1f2825;
    color: #dce7dd;
    flex-direction: column;
    font-family: "SFMono-Regular", Consolas, "Liberation Mono", Menlo, monospace;
    gap: 8px;
    padding: 22px;
  }

  .wl-system-terminal strong {
    color: #f7c870;
    font-size: 1rem;
  }

  .wl-system-terminal span {
    font-size: 0.78rem;
    line-height: 1.45;
  }

  .wl-system-body {
    display: flex;
    flex: 1;
    flex-direction: column;
    padding: 16px;
  }

  .wl-system-body h3 {
    font-size: 1rem;
    line-height: 1.35;
    margin: 0 0 8px;
  }

  .wl-system-body p {
    color: #465049;
    font-size: 0.9rem;
    line-height: 1.55;
    margin: 0 0 14px;
  }

  .wl-evidence,
  .wl-paper-signals {
    display: flex;
    flex-wrap: wrap;
    gap: 6px;
  }

  .wl-evidence {
    margin-top: auto;
  }

  .wl-evidence span,
  .wl-paper-signals span {
    background: #f3f6f2;
    border: 1px solid var(--wl-border);
    border-radius: 8px;
    color: #465049;
    font-family: "SFMono-Regular", Consolas, "Liberation Mono", Menlo, monospace;
    font-size: 0.7rem;
    font-weight: 700;
    line-height: 1.2;
    padding: 5px 7px;
  }

  .wl-system-links {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
    margin-top: 14px;
  }

  .wl-system-links a {
    color: var(--wl-blue);
    font-size: 0.82rem;
    font-weight: 700;
  }

  .wl-paper-signals {
    margin: 0 0 12px;
  }

  .wl-news {
    display: grid;
    gap: 10px;
    margin: 0;
    padding: 0;
  }

  .wl-news li {
    background: var(--wl-panel);
    border: 1px solid var(--wl-border);
    border-radius: 8px;
    display: grid;
    gap: 8px;
    grid-template-columns: 88px minmax(0, 1fr);
    list-style: none;
    padding: 12px 14px;
  }

  .wl-news time {
    color: var(--wl-green);
    font-family: "SFMono-Regular", Consolas, "Liberation Mono", Menlo, monospace;
    font-size: 0.82rem;
    font-weight: 700;
  }

  .wl-news span {
    color: #3f4842;
    font-size: 0.94rem;
    line-height: 1.55;
  }

  .wl-details {
    background: var(--wl-panel);
    border: 1px solid var(--wl-border);
    border-radius: 8px;
    margin-top: 12px;
    padding: 0;
  }

  .wl-details summary {
    cursor: pointer;
    font-weight: 700;
    list-style-position: inside;
    padding: 13px 15px;
  }

  .wl-details ol {
    margin: 0;
    padding: 0 18px 16px 34px;
  }

  .wl-details li {
    color: #3f4842;
    font-size: 0.93rem;
    line-height: 1.58;
    margin: 9px 0;
  }

  .wl-service-list {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
    margin: 0;
    padding: 0;
  }

  .wl-service-list li {
    list-style: none;
  }

  .wl-service-list a,
  .wl-service-list span {
    background: #f8faf6;
    border: 1px solid var(--wl-border);
    border-radius: 8px;
    color: var(--wl-ink);
    display: inline-flex;
    font-size: 0.86rem;
    line-height: 1.2;
    padding: 7px 10px;
  }

  .wl-footer {
    border-top: 1px solid var(--wl-border);
    color: var(--wl-muted);
    font-size: 0.84rem;
    margin-top: 44px;
    padding-top: 18px;
  }

  @media (max-width: 900px) {
    .wl-shell,
    .wl-section-head {
      align-items: flex-start;
      flex-direction: column;
    }

    .wl-nav {
      justify-content: flex-start;
    }

    .wl-hero,
    .wl-overview,
    .wl-systems,
    .wl-grid.two,
    .wl-grid.three {
      grid-template-columns: 1fr;
    }

    .wl-system {
      display: grid;
      grid-template-columns: 220px minmax(0, 1fr);
    }

    .wl-system-media {
      height: 100%;
      min-height: 176px;
    }

    .wl-identity {
      max-width: 340px;
    }

    .wl-paper {
      grid-template-columns: 1fr;
    }

    .wl-paper-media {
      min-height: 210px;
    }

    .wl-paper-body {
      padding: 0 16px 16px;
    }
  }

  @media (max-width: 540px) {
    #main {
      padding-left: 12px;
      padding-right: 12px;
    }

    .wl-shell,
    .wl-identity,
    .wl-item,
    .wl-news li,
    .wl-details {
      border-radius: 8px;
    }

    .wl-news li {
      grid-template-columns: 1fr;
    }

    .wl-system {
      display: flex;
    }

    .wl-system-media {
      height: 180px;
    }

    .wl-nav a,
    .wl-button {
      white-space: normal;
    }

    .wl-lightbox {
      padding: 12px;
    }

    .wl-lightbox-frame {
      max-width: 96vw;
      padding: 8px;
    }

    .wl-lightbox-frame img {
      max-height: calc(88vh - 16px);
    }
  }
</style>

<div class="wl-home">
  <nav class="wl-shell" aria-label="Home shortcuts">
    <div class="wl-prompt"><strong>WanglongLu@Nasdaq</strong>:~$ open profile</div>
    <div class="wl-nav">
      <a href="{{ '/' | relative_url }}">Home</a>
      <a href="{{ '/book/' | relative_url }}">Books</a>
      <a href="{{ '/publications/' | relative_url }}">Publications</a>
      <a href="{{ '/videos/' | relative_url }}">Videos</a>
      <a href="{{ '/cv/' | relative_url }}">CV</a>
      <a href="{{ '/cv-pdf/' | relative_url }}">PDF Resume</a>
      <a href="{{ '/chinese_cv/' | relative_url }}">中文简历</a>
      <a href="https://scholar.google.com/citations?user=TuxCf4UAAAAJ&amp;hl=en&amp;authuser=1">Scholar</a>
    </div>
  </nav>

  <section class="wl-hero" aria-label="Profile">
    <aside class="wl-identity">
      <img class="wl-portrait" src="{{ '/images/profile-wanglong2.png' | relative_url }}" alt="Wanglong Lu">
      <h1 class="wl-name">Wanglong Lu</h1>
      <p class="wl-role">Senior Data Scientist, AI/Analytics, Nasdaq Canada</p>
      <div class="wl-links" aria-label="Profile links">
        <a class="wl-button" href="mailto:wanglong.lu@nasdaq.com"><i class="fas fa-envelope" aria-hidden="true"></i>Email</a>
        <a class="wl-button" href="https://scholar.google.com/citations?user=TuxCf4UAAAAJ&amp;hl=en&amp;authuser=1"><i class="fas fa-graduation-cap" aria-hidden="true"></i>Scholar</a>
        <a class="wl-button" href="https://github.com/Longlongaaago"><i class="fab fa-github" aria-hidden="true"></i>GitHub</a>
        <a class="wl-button" href="https://www.linkedin.com/in/wanglong-lu-8a98b6235/"><i class="fab fa-linkedin" aria-hidden="true"></i>LinkedIn</a>
        <a class="wl-button" href="https://orcid.org/0000-0001-7956-4084"><i class="fab fa-orcid" aria-hidden="true"></i>ORCID</a>
      </div>
      <div class="wl-contact">
        <span>wanglong.lu@nasdaq.com</span>
        <span>lwlxhl@gmail.com</span>
        <span>wanglongl@mun.ca</span>
        <span>St. John's, NL, Canada</span>
      </div>
    </aside>

    <div class="wl-intro">
      <p class="wl-kicker">// multimodal intelligence · generative vision · production AI</p>
      <h2 class="wl-headline">Applied multimodal intelligence for generative vision and production AI systems.</h2>
      <p class="wl-lead">I develop multimodal and generative AI methods for high-resolution visual computing, efficient model adaptation, and reliable real-world deployment.</p>
      <p class="wl-lead">At Nasdaq, I build production machine learning systems for financial applications. My research spans generative image editing, restoration, super-resolution, multimodal learning, and parameter-efficient fine-tuning.</p>
      <p>My research output includes {{ site.data.research_profile.publication_total }} scholarly works overall, with {{ site.data.research_profile.published_first_author }} published first-author papers, co-first-authored DocPure, and corresponding-authored EchoSR and CMRC. I am also a co-inventor on {{ site.data.patents.patents | size }} granted Chinese invention patents assigned to Wenzhou University at grant.</p>
      <div class="wl-focus" aria-label="Research focus">
        <span class="wl-chip">Multimodal Intelligence</span>
        <span class="wl-chip is-blue">Generative AI</span>
        <span class="wl-chip is-gold">High-Resolution Vision</span>
        <span class="wl-chip">Efficient Adaptation</span>
        <span class="wl-chip is-blue">Production ML Systems</span>
      </div>
    </div>
  </section>

  <section class="wl-section" aria-labelledby="books">
    <div class="wl-section-head">
      <h2 id="books">// books</h2>
      <a class="wl-section-link" href="{{ '/book/' | relative_url }}">view books →</a>
    </div>
    <article class="wl-item">
      <h3><a href="{{ '/book/from-the-first-token/' | relative_url }}">From the First Token</a></h3>
      <p class="wl-meta">Building Language Models from Scratch · Free reading edition</p>
      <p>Start with text and token IDs, then work through prediction, gradients, attention and training. The book includes 70 exercises, runnable examples and teaching data.</p>
      <p><a class="wl-button" href="{{ '/book/from-the-first-token/' | relative_url }}">Read, download &amp; practice</a> · <a href="{{ '/book/from-the-first-token/' | relative_url }}?lang=zh#read-online" lang="zh-CN">中文</a> · <a href="https://leanpub.com/from-the-first-token">Support on Leanpub</a></p>
    </article>
  </section>

  <section class="wl-section" aria-labelledby="experience">
    <div class="wl-section-head">
      <h2 id="experience">// experience</h2>
    </div>
    <div class="wl-grid three">
      <article class="wl-item">
        <h3>Nasdaq</h3>
        <p class="wl-meta">Senior Data Scientist, AI/Analytics · 2025 - Present</p>
        <p>Financial ML, CUDA-accelerated feature engineering, and internal MLP deployment: SageMaker workspace integration, application services, and job-submission tooling.</p>
      </article>
      <article class="wl-item">
        <h3>Nasdaq</h3>
        <p class="wl-meta">AI Algorithm Intern · 2024 - 2025</p>
        <p>Designed TextDoctor for high-resolution document inpainting; presented applied vision research to cross-functional audiences during both placements.</p>
      </article>
      <article class="wl-item">
        <h3>Research Collaboration</h3>
        <p class="wl-meta">Memorial University of Newfoundland · Wenzhou University</p>
        <p>Mentored 12 master's and Ph.D. students in generative vision and applied ML, supporting method design, experiments and paper writing. Related work led to peer-reviewed publications; collaborating with Prof. Xianta Jiang and Prof. Hanli Zhao.</p>
      </article>
    </div>
  </section>

  <section class="wl-section" aria-labelledby="education">
    <div class="wl-section-head">
      <h2 id="education">// education</h2>
    </div>
    <div class="wl-grid three">
      <article class="wl-item">
        <h3>Memorial University of Newfoundland</h3>
        <p class="wl-meta">Ph.D. in Computer Science · 2025</p>
      </article>
      <article class="wl-item">
        <h3>Wenzhou University</h3>
        <p class="wl-meta">M.Eng. in Computer Software and Theory · 2021</p>
      </article>
      <article class="wl-item">
        <h3>Communication University of Zhejiang</h3>
        <p class="wl-meta">B.Eng. in Digital Media Technology · 2018</p>
      </article>
    </div>
  </section>

  <section class="wl-section" aria-labelledby="overview">
    <div class="wl-section-head">
      <h2 id="overview">// research overview</h2>
    </div>
    <div class="wl-overview">
      <p class="wl-overview-copy">My work develops applied multimodal intelligence across generative image editing, document restoration, image restoration, super-resolution, efficient adaptation, few-shot verification, anomaly detection, assistive vision, and production machine learning. The unifying goal is to build models that preserve structure, remain controllable at high resolution, adapt efficiently, and operate reliably under real system constraints.</p>
      <button class="wl-overview-visual" type="button" data-overview-zoom-open aria-controls="research-overview-expanded" aria-expanded="false" aria-label="Open research overview image in a larger view">
        <img src="{{ '/images/research-overview.svg' | relative_url }}" alt="Research overview across generative editing, restoration, efficient adaptation, verification and anomaly detection, assistive vision, and applied ML systems">
        <span class="wl-zoom-icon" aria-hidden="true"></span>
      </button>
      <div id="research-overview-expanded" class="wl-lightbox" role="dialog" aria-modal="true" aria-label="Enlarged research overview image" hidden>
        <button class="wl-lightbox-backdrop" type="button" data-overview-zoom-close aria-label="Close enlarged research overview image"></button>
        <div class="wl-lightbox-frame">
          <img src="{{ '/images/research-overview.svg' | relative_url }}" alt="Research overview across generative editing, restoration, efficient adaptation, verification and anomaly detection, assistive vision, and applied ML systems">
        </div>
        <button class="wl-lightbox-close" type="button" data-overview-zoom-close aria-label="Close enlarged research overview image">x</button>
      </div>
    </div>
  </section>

  <section class="wl-section" aria-labelledby="featured-systems">
    <div class="wl-section-head">
      <h2 id="featured-systems">// featured systems</h2>
      <a class="wl-section-link" href="https://github.com/Longlongaaago">view GitHub →</a>
    </div>
    <div class="wl-systems">
      <article class="wl-system">
        <div class="wl-system-media">
          <img src="{{ '/images/publications/ultradiffedit_pipeline.png' | relative_url }}" alt="UltraDiffEdit high-resolution editing pipeline">
        </div>
        <div class="wl-system-body">
          <h3>UltraDiffEdit</h3>
          <p>Tuning-free real-image editing with pretrained latent diffusion models, designed to preserve unedited content while scaling generation to ultra-high resolutions.</p>
          <div class="wl-evidence" aria-label="UltraDiffEdit evidence">
            <span>8K EDITING</span><span>TUNING-FREE</span><span>TNNLS</span>
          </div>
          <div class="wl-system-links">
            <a href="{{ '/publication/tuning_free_latent_diffusion_editing' | relative_url }}">Details</a>
            <a href="{{ '/videos/#publication-tuning-free-latent-diffusion-editing' | relative_url }}">Video</a>
            <a href="https://github.com/LonglongaaaGo/UltraDiffEdit">Code</a>
          </div>
        </div>
      </article>

      <article class="wl-system">
        <div class="wl-system-media">
          <img src="{{ '/images/publications/adamss_framework.png' | relative_url }}" alt="AdaMSS multi-subspace adaptation framework">
        </div>
        <div class="wl-system-body">
          <h3>AdaMSS</h3>
          <p>An adaptive multi-subspace approach for parameter-efficient fine-tuning, translated from a NeurIPS contribution into the Hugging Face PEFT ecosystem.</p>
          <div class="wl-evidence" aria-label="AdaMSS evidence">
            <span>NEURIPS</span><span>PEFT</span><span>OPEN SOURCE</span>
          </div>
          <div class="wl-system-links">
            <a href="{{ '/publication/adamss_parameter_efficient_finetuning' | relative_url }}">Details</a>
            <a href="https://github.com/huggingface/peft/tree/main/examples/adamss_finetuning">Hugging Face</a>
          </div>
        </div>
      </article>

      <article class="wl-system">
        <div class="wl-system-media wl-system-terminal" aria-label="Production ML system priorities">
          <strong>PRODUCTION_ML</strong>
          <span>robust models / evaluation / reliable deployment</span>
          <span>financial AI systems @ Nasdaq</span>
        </div>
        <div class="wl-system-body">
          <h3>Production Financial AI</h3>
          <p>CUDA-accelerated feature engineering with AUROC screening and AI semantic checks. Internal MLP deployment integrates an existing cross-team UI/backend into a SageMaker workspace, with PostgreSQL state, FastAPI/Mangum on Lambda, and SageMaker Job Submitter.</p>
          <div class="wl-evidence" aria-label="Production ML evidence">
            <span>APPLIED ML</span><span>FINANCIAL AI</span><span>RELIABILITY</span>
          </div>
          <div class="wl-system-links">
            <a href="#experience">Experience</a>
            <a href="{{ '/cv/' | relative_url }}">CV</a>
          </div>
        </div>
      </article>
    </div>
  </section>

  <section class="wl-section" aria-labelledby="selected-work">
    <div class="wl-section-head">
      <h2 id="selected-work">// selected publications</h2>
      <a class="wl-section-link" href="{{ '/publications/' | relative_url }}">view all publications →</a>
    </div>

    {% assign selected_publications = site.publications | where_exp: "publication", "publication.selection_score" | sort: "selection_score" | reverse %}
    <div class="wl-papers">
      {% for publication in selected_publications limit: 6 %}
        <article class="wl-paper">
          <div class="wl-paper-media">
            {% if publication.teaser contains '://' %}
              <img src="{{ publication.teaser }}" alt="{{ publication.title | strip_html }}">
            {% else %}
              <img src="{{ publication.teaser | prepend: '/images/' | relative_url }}" alt="{{ publication.title | strip_html }}">
            {% endif %}
            {% if publication.selected_badge %}<span class="wl-badge{% if publication.selected_badge_style %} {{ publication.selected_badge_style }}{% endif %}">{{ publication.selected_badge }}</span>{% endif %}
          </div>
          <div class="wl-paper-body">
            <h3><a href="{{ publication.url | relative_url }}">{{ publication.title }}</a></h3>
            <p class="wl-authors">{{ publication.excerpt | markdownify | remove: '<p>' | remove: '</p>' }}</p>
            <p class="wl-venue">{% include publication-venue.html publication=publication %}{% if publication.author_role %} · {{ publication.author_role }}{% endif %}</p>
            {% if publication.description %}<p class="wl-desc">{{ publication.description }}</p>{% endif %}
            {% if publication.selected_signals %}
              <div class="wl-paper-signals" aria-label="Publication highlights">
                {% for signal in publication.selected_signals %}<span>{{ signal }}</span>{% endfor %}
              </div>
            {% endif %}
            <div class="wl-paper-links">
              <a href="{{ publication.url | relative_url }}">Details</a>
              {% if publication.paperurl %}<a href="{{ publication.paperurl }}">Paper</a>{% endif %}
              {% if publication.code %}<a href="{{ publication.code }}">Code</a>{% endif %}
              {% if publication.video %}<a href="{{ publication.video }}">Video</a>{% endif %}
              {% if publication.project_page %}<a href="{{ publication.project_page }}">{% if publication.selected_project_label %}{{ publication.selected_project_label }}{% else %}Project{% endif %}</a>{% endif %}
            </div>
          </div>
        </article>
      {% endfor %}
    </div>
  </section>

  <section class="wl-section" aria-labelledby="impact">
    <div class="wl-section-head">
      <h2 id="impact">// open source, impact & talks</h2>
    </div>
    <div class="wl-grid three">
      <article class="wl-item">
        <h3>Research to Open Source</h3>
        <p class="wl-meta">AdaMSS · Hugging Face PEFT</p>
        <p>A parameter-efficient fine-tuning contribution integrated into a widely used open-source machine learning ecosystem.</p>
      </article>
      <article class="wl-item">
        <h3>Reproducible Vision Systems</h3>
        <p class="wl-meta">UltraDiffEdit · UHDRes · EchoSR</p>
        <p>Public implementations and project resources that connect research contributions with usable technical systems.</p>
      </article>
      <article class="wl-item">
        <h3>Technical Communication</h3>
        <p class="wl-meta">IEEE invited talk · Guest lecture · CBC coverage</p>
        <p>Communicating generative AI and assistive vision research across academic, industry, and public audiences.</p>
      </article>
    </div>
  </section>

  <section class="wl-section" aria-labelledby="news">
    <div class="wl-section-head">
      <h2 id="news">// current news</h2>
    </div>
    <ul class="wl-news">
      <li>
        <time>Now</time>
        <span>I am currently working at Nasdaq as a Senior Data Scientist.</span>
      </li>
      <li>
        <time datetime="2026-12-05">Dec. 2026</time>
        <span>Our paper "<a href="{{ '/publication/plaid_few_shot_biometric_verification' | relative_url }}">PLAID: Patch Gaussian Latent Discriminant Modeling for Few-Shot Biometric Image Verification</a>" is available on <a href="https://arxiv.org/abs/2612.08487">arXiv</a>, with the implementation available on <a href="https://github.com/LonglongaaaGo/PLAID">GitHub</a>.</span>
      </li>
      <li>
        <time datetime="2026-12-01">Dec. 2026</time>
        <span>Our paper "<a href="{{ '/publication/cmrc_zero_shot_anomaly_detection' | relative_url }}">CMRC: Consistent Multi-Level Representation Calibration for Cross-Domain Zero-Shot Anomaly Detection</a>" has been published in Neurocomputing. The paper is available on <a href="https://doi.org/10.1016/j.neucom.2026.135866">ScienceDirect</a>.</span>
      </li>
      <li>
        <time datetime="2026-11-12">Nov. 2026</time>
        <span>I attended <a href="https://necec.ieeenl.ca/">NECEC 2026</a> in St. John's as an invited representative of Nasdaq Verafin. I also supported presentations by students from Prof. Xianta Jiang's group at Memorial University, where I collaborate on robotics research. <a href="https://www.linkedin.com/feed/update/urn:li:ugcPost:7527759451609735168/">LinkedIn</a></span>
      </li>
      <li>
        <time>Oct. 2026</time>
        <span>I've put together <a href="{{ '/book/from-the-first-token/' | relative_url }}">From the First Token</a>, a free book on building language models from scratch. It comes with exercises, runnable examples and teaching data.</span>
      </li>
      <!-- September 2026 ESI report: Engineering table, item 182; data updated 2026-09-23. -->
      <li>
        <time>Sep. 2026</time>
        <span>Our paper "<a href="{{ '/publication/vsp_face_restoration' | relative_url }}">Visual Style Prompt Learning Using Diffusion Models for Blind Face Restoration</a>" (Pattern Recognition, 2025) was listed as an <a href="https://esi.help.clarivate.com/Content/overview.htm">ESI Highly Cited Paper</a> (Engineering) in Wenzhou University's September 2026 report. <a href="https://www.sohu.com/a/1082273594_121106994">Report (repost)</a></span>
      </li>
      <li>
        <time>Sep. 2026</time>
        <span>I began mentoring Daniel, a Mitacs student, on graph neural networks (GNNs) for crime-ring detection.</span>
      </li>
      <li>
        <time>Aug. 2026</time>
        <span>Our paper "<a href="{{ '/publication/docpure_unified_document_restoration' | relative_url }}">DocPure: Prompt-Free Unified Document Restoration via Degradation-Aware Structure-Guided Wavelet Modulation</a>" has been published in IEEE Transactions on Circuits and Systems for Video Technology. The paper is available on <a href="https://ieeexplore.ieee.org/document/11643289">IEEE Xplore</a> and <a href="https://arxiv.org/abs/2608.09536">arXiv</a>, with the implementation available on <a href="https://github.com/LingmingSSS/DocPure">GitHub</a>.</span>
      </li>
      <li>
        <time>Jul. 2026</time>
        <span>I presented our work on cross-scale ensemble feature selection to an audience of more than 60 attendees. We introduced a new feature selection algorithm that achieved competitive performance on the CFML dataset while removing 77.2% of the input features.</span>
      </li>
      <li>
        <time>Jul. 2026</time>
        <span>Our paper "<a href="{{ '/publication/tuning_free_latent_diffusion_editing' | relative_url }}">Tuning-Free Latent Diffusion Models for Ultrahigh-Resolution Image Editing</a>" has been published in IEEE Transactions on Neural Networks and Learning Systems, 1-15. Source code is available on <a href="https://github.com/LonglongaaaGo/UltraDiffEdit">GitHub</a>.</span>
      </li>
      <li>
        <time>Jul. 2026</time>
        <span>Our paper "<a href="{{ '/publication/uhdres_dual_domain_restoration' | relative_url }}">UHDRes: Ultra-High-Definition Image Restoration via Dual-Domain Decoupled Spectral Modulation</a>" has been published in IEEE Transactions on Circuits and Systems for Video Technology. Congratulations to Shihao. Source code is available on <a href="https://github.com/Zhao0100/UHDRes">GitHub</a>.</span>
      </li>
      <li>
        <time>Jun. 2026</time>
        <span>I began mentoring Seeam, a work-term student, on an input payload checker.</span>
      </li>
      <li>
        <time>Jun. 2026</time>
        <span>Our paper "<a href="https://scholar.google.com/citations?view_op=view_citation&amp;hl=en&amp;user=TuxCf4UAAAAJ&amp;sortby=pubdate&amp;citation_for_view=TuxCf4UAAAAJ:_kc_bZDykSQC">Simulation-Driven Imitation Learning for Biosignals-Free Shared-Autonomy Prosthetic Grasping</a>" was released as an arXiv preprint, arXiv:2606.07389. Congratulations to Kaijie.</span>
      </li>
      <li>
        <time>May 2026</time>
        <span>Our paper "<a href="{{ '/publication/echosr_lightweight_image_super_resolution' | relative_url }}">EchoSR: Efficient Context Harnessing for Lightweight Image Super-Resolution</a>" has been published in Information Fusion, 104471. Cheers to Binhao. Source code is available on <a href="https://github.com/funnyWang-Echoes/EchoSR">GitHub</a>.</span>
      </li>
      <li>
        <time>Apr. 2026</time>
        <span><a href="{{ '/publication/adamss_parameter_efficient_finetuning' | relative_url }}">AdaMSS</a> has been integrated into the Hugging Face PEFT package. <a href="https://github.com/huggingface/peft/tree/main/examples/adamss_finetuning">GitHub</a></span>
      </li>
      <li>
        <time>Mar. 2026</time>
        <span>I was invited as a guest speaker at the IEEE Newfoundland and Labrador Section's 2025-2026 AGM and gave a talk titled "Generative Models for Semantic Image Editing: Multimodal Approaches" at Memorial University.</span>
      </li>
    </ul>

    <details class="wl-details">
      <summary>More News (2025)</summary>
      <ol>
        <li>On Dec. 4, 2025, our paper "<a href="{{ '/publication/adamss_parameter_efficient_finetuning' | relative_url }}">AdaMSS: Adaptive Multi-Subspace Approach for Parameter-Efficient Fine-Tuning</a>" has been presented at NeurIPS 2025. <a href="https://github.com/jzheng20/AdaMSS">GitHub</a></li>
        <li>Our paper "<a href="{{ '/publication/biosignals_free_hand_control' | relative_url }}">Toward Biosignals-Free Autonomous Prosthetic Hand Control via Imitation Learning</a>" has been published in IEEE Transactions on Neural Systems and Rehabilitation Engineering, 33:3544-3554. Congratulations to Kaijie. This project was also interviewed by the CBC. Check the <a href="https://sites.google.com/view/autonomous-prosthetic-hand">main page</a> for more information.</li>
        <li>On April 26, 2025, our paper "<a href="https://link.springer.com/chapter/10.1007/978-981-96-5809-1_13">Degradation-Aware Frequency-Separated Transformer for Blind Super-Resolution</a>" was successfully published at the Computational Visual Media Conference. Congratulations to Binhao Wang.</li>
        <li>On March 6, 2025, our paper "<a href="https://arxiv.org/abs/2503.04021">TextDoctor: Unified Document Image Inpainting via Patch Pyramid Diffusion Models</a>" was released.</li>
        <li>On Feb. 15, 2025, our paper "<a href="https://www.sciencedirect.com/science/article/abs/pii/S0031320325001001">Real-time dual-eye collaborative eyeblink detection with contrastive learning</a>" has been successfully published in Pattern Recognition. Congratulations to Yu Wang.</li>
        <li>On Feb. 05, 2025, I served as a guest lecturer for Bio-Inspired Robotics (ENGI 9986), delivering a 150-minute course on "Deep Generative Models and Applications" to 10 graduate students. I am grateful to Dr. Ting Zou for the invitation.</li>
        <li>On Jan. 31, 2025, I completed my internship at Nasdaq and delivered a presentation on our recent progress in image verification to an audience of 39 attendees.</li>
      </ol>
    </details>

    <details class="wl-details">
      <summary>More News (2024)</summary>
      <ol>
        <li>On Dec. 29, 2024, our paper Visual Style Prompt Learning Using Diffusion Models for Blind Face Restoration was published at Pattern Recognition. <a href="https://github.com/LonglongaaaGo/VSPBFR">Page</a></li>
        <li>On November 28, 2024, our paper has been published in Neurocomputing after a three-year review process. It was the starting point of my research and was finally accepted on the morning of my thesis defense.</li>
        <li>On November 21, 2024, I successfully defended my Ph.D. thesis. I am deeply grateful to my supervisors, Dr. Xianta Jiang, Dr. Hanli Zhao, and Dr. Yuanzhu Chen, and to my committee members, collaborators, and peers at Memorial University of Newfoundland, Wenzhou University, and Nasdaq.</li>
        <li>On Nov. 14, 2024, I gave an oral presentation at the 33rd <a href="https://necec.ieeenl.ca/">NECEC</a> conference for our recent document image restoration algorithm, with an audience of 30 attendees.</li>
        <li>On Sep. 23, 2024, I gave a talk to share my experience in university and postgraduate study life at Digital Media Technology, Communication University of Zhejiang, with an audience of 120 attendees.</li>
        <li>On August 30, 2024, I gave a talk on our recent work in text document restoration at Nasdaq, with an audience of 45 attendees.</li>
        <li>On July 11, 2024, our paper titled "Handling The Non-Smooth Challenge in Tensor SVD: A Multi-Objective Tensor Recovery Framework" was accepted at ECCV.</li>
      </ol>
    </details>
  </section>

  <section class="wl-section" aria-labelledby="service">
    <div class="wl-section-head">
      <h2 id="service">// academic service</h2>
    </div>
    <article class="wl-item">
      <h3>Invited Reviewer</h3>
      <p class="wl-meta">2026</p>
      <ul class="wl-service-list" aria-label="Reviewer venues in 2026">
        <li><a href="https://www.computer.org/csdl/journal/tp">IEEE TPAMI</a></li>
        <li><a href="https://ieeexplore.ieee.org/xpl/RecentIssue.jsp?punumber=5962385">IEEE Transactions on Neural Networks and Learning Systems</a></li>
        <li><a href="https://ieeexplore.ieee.org/xpl/RecentIssue.jsp?punumber=6046">IEEE Transactions on Multimedia</a></li>
        <li><a href="https://www.embs.org/jbhi/articles/jbhi/">IEEE Journal of Biomedical and Health Informatics</a></li>
        <li><a href="https://www.sciencedirect.com/journal/pattern-recognition">Pattern Recognition</a></li>
        <li><a href="https://www.sciencedirect.com/journal/applied-soft-computing">Applied Soft Computing</a></li>
        <li><a href="https://www.sciencedirect.com/journal/engineering-applications-of-artificial-intelligence">Engineering Applications of Artificial Intelligence</a></li>
        <li><a href="https://www.nature.com/srep/">Scientific Reports</a></li>
        <li><a href="https://www.sciencedirect.com/journal/neurocomputing">Neurocomputing</a></li>
        <li><a href="https://www.sciencedirect.com/journal/knowledge-based-systems">Knowledge-Based Systems</a></li>
        <li><a href="https://cvpr.thecvf.com/">CVPR</a></li>
        <li><a href="https://eccv.ecva.net/Conferences/2026">ECCV 2026</a></li>
      </ul>
    </article>

    <details class="wl-details">
      <summary>Invited Reviewer</summary>
      <ol>
        <li>2026: <a href="https://www.computer.org/csdl/journal/tp">IEEE TPAMI</a>, <a href="https://ieeexplore.ieee.org/xpl/RecentIssue.jsp?punumber=5962385">TNNLS</a>, <a href="https://ieeexplore.ieee.org/xpl/RecentIssue.jsp?punumber=6046">TMM</a>, <a href="https://www.embs.org/jbhi/articles/jbhi/">IEEE JBHI</a>, <a href="https://www.sciencedirect.com/journal/pattern-recognition">Pattern Recognition</a>, <a href="https://www.sciencedirect.com/journal/applied-soft-computing">Applied Soft Computing</a>, <a href="https://www.sciencedirect.com/journal/engineering-applications-of-artificial-intelligence">EAAI</a>, <a href="https://www.nature.com/srep/">Scientific Reports</a>, <a href="https://www.sciencedirect.com/journal/neurocomputing">Neurocomputing</a>, <a href="https://www.sciencedirect.com/journal/knowledge-based-systems">KBS</a>, <a href="https://cvpr.thecvf.com/">CVPR</a>, <a href="https://eccv.ecva.net/Conferences/2026">ECCV 2026</a></li>
        <li>2025: <a href="https://ieeexplore.ieee.org/xpl/RecentIssue.jsp?punumber=83">TIP</a>, <a href="https://ieeexplore.ieee.org/xpl/RecentIssue.jsp?punumber=6046">TMM</a>, <a href="https://www.sciencedirect.com/journal/pattern-recognition">Pattern Recognition</a>, <a href="https://www.sciencedirect.com/journal/neurocomputing">Neurocomputing</a>, <a href="http://solidmodeling.org/call-for-papers-cad-graphics-2025/">CAD/Graphics 2025</a>, <a href="https://link.springer.com/journal/40436">Advances in Manufacturing</a>, <a href="https://link.springer.com/journal/11760">Signal, Image and Video Processing</a>, <a href="https://ieeexplore.ieee.org/xpl/RecentIssue.jsp?punumber=97">IEEE Signal Processing Letters</a>, <a href="https://link.springer.com/journal/530">Multimedia Systems</a>, <a href="https://link.springer.com/journal/13042">Journal of Machine Learning and Cybernetics</a></li>
        <li>2024: <a href="https://ieeexplore.ieee.org/xpl/RecentIssue.jsp?punumber=6046">TMM</a>, <a href="https://ieeexplore.ieee.org/xpl/RecentIssue.jsp?punumber=76">TCSVT</a>, <a href="https://www.sciencedirect.com/journal/knowledge-based-systems">KBS</a>, <a href="https://link.springer.com/journal/10916">Journal of Medical Systems</a>, <a href="https://link.springer.com/journal/10586">Cluster Computing</a>, <a href="https://www.sciencedirect.com/journal/journal-of-visual-communication-and-image-representation">JVCI</a>, <a href="https://www.sciencedirect.com/journal/displays">Displays</a>, <a href="https://link.springer.com/journal/371">Visual Computer</a>, <a href="https://www.petmei.org/2024/index.html">ETRA 2024 PETMEI</a></li>
      </ol>
    </details>
  </section>

  <footer class="wl-footer">
    <span class="wl-no-zoom"><img src="https://visitor-badge.laobi.icu/badge?page_id=longlongaaago.github.io" alt="Visitors"></span>
  </footer>
</div>

<script>
  (function () {
    var openButton = document.querySelector("[data-overview-zoom-open]");
    var lightbox = document.getElementById("research-overview-expanded");

    if (!openButton || !lightbox) {
      return;
    }

    var closeButton = lightbox.querySelector(".wl-lightbox-close");
    var closeButtons = lightbox.querySelectorAll("[data-overview-zoom-close]");
    var closeTimer;

    function openZoom() {
      window.clearTimeout(closeTimer);
      lightbox.hidden = false;
      openButton.setAttribute("aria-expanded", "true");
      document.documentElement.classList.add("wl-lightbox-lock");
      window.requestAnimationFrame(function () {
        lightbox.classList.add("is-open");
        if (closeButton) {
          closeButton.focus();
        }
      });
    }

    function closeZoom() {
      lightbox.classList.remove("is-open");
      openButton.setAttribute("aria-expanded", "false");
      document.documentElement.classList.remove("wl-lightbox-lock");
      closeTimer = window.setTimeout(function () {
        lightbox.hidden = true;
        openButton.focus();
      }, 180);
    }

    openButton.addEventListener("click", openZoom);
    Array.prototype.forEach.call(closeButtons, function (button) {
      button.addEventListener("click", closeZoom);
    });
    document.addEventListener("keydown", function (event) {
      if (event.key === "Escape" && !lightbox.hidden) {
        closeZoom();
      }
    });
  }());
</script>
