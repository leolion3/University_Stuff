---
title: University Stuff — Leonard Haddad
description: University of Bremen computer science notes, Medieninformatik slides, technical guides, RoboCup & AI theses, and scripts by Leonard Haddad.
hide:
  - navigation
  - toc
---

<div class="u-hero-split">
  <div class="u-hero-copy">
    <span class="u-eyebrow">University of Bremen · FB3 Computer Science</span>
    <h1>University Stuff</h1>
    <p class="u-lead">Course notes, annotated <strong>Medieninformatik</strong> slides, algorithm implementations, campus guides, and theses — built to help Uni Bremen CS students hit the ground running.</p>
    <div class="u-actions">
      <a class="u-btn u-btn-primary" href="campus-setup/">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M4.5 16.5c-1.5 1.26-2 5-2 5s3.74-.5 5-2c.71-.84.7-2.13-.09-2.91a2.18 2.18 0 0 0-2.91-.09z"/><path d="m12 15-3-3a22 22 0 0 1 2-3.95A12.88 12.88 0 0 1 22 2c0 2.72-.78 7.5-6 11a22.35 22.35 0 0 1-4 2z"/></svg>
        First-Semester Setup
      </a>
      <a class="u-btn u-btn-ghost" href="Medieninformatik/Medieninformatik1/WiSe2122/slides/">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M2 3h6a4 4 0 0 1 4 4v14a3 3 0 0 0-3-3H2z"/><path d="M22 3h-6a4 4 0 0 0-4 4v14a3 3 0 0 1 3-3h7z"/></svg>
        Browse Slides
      </a>
      <a class="u-btn u-btn-ghost" href="praktische-informatik/">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><polyline points="16 18 22 12 16 6"/><polyline points="8 6 2 12 8 18"/></svg>
        PI 1 &amp; PI 2
      </a>
    </div>
  </div>

  <div class="u-window" aria-hidden="true">
    <div class="u-window-bar">
      <span class="u-dots"><i></i><i></i><i></i></span>
      <span>leonard@uni-bremen ~ fb3</span>
    </div>
    <div class="u-window-body">
      <div><span class="u-accent">$</span> <span class="u-cmd">whoami</span></div>
      <div><span class="u-ok">→</span> Leonard Haddad <span style="opacity:0.65">· M.Sc. CS · CEO @ IsraTech</span></div>
      <div><span class="u-accent">$</span> <span class="u-cmd">ls -1 ./archive</span></div>
      <div><span class="u-ok">→</span> campus-setup/ <span style="opacity:0.65">eduroam, git, azure &amp; printing</span></div>
      <div><span class="u-ok">→</span> medieninformatik/ <span style="opacity:0.65">4 semesters slides &amp; Q&amp;A</span></div>
      <div><span class="u-ok">→</span> praktische-inf/ <span style="opacity:0.65">java algos, oop &amp; latex</span></div>
      <div><span class="u-ok">→</span> publications/ <span style="opacity:0.65">b-human (1.3), master &amp; ai</span></div>
      <div><span class="u-ok">→</span> freetime/ <span style="opacity:0.65">python, cli &amp; side projects</span></div>
    </div>
  </div>
</div>

<div class="u-kicker">New at Uni Bremen?</div>

## Day-1 Quickstart

<div class="u-quick-grid">
  <a class="u-tile" href="WLAN/">
    <div class="u-tile-head">
      <span class="u-icon-box u-ico-emerald" aria-hidden="true">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 20h.01"/><path d="M2 8.82a15 15 0 0 1 20 0"/><path d="M5 12.859a10 10 0 0 1 14 0"/><path d="M8.5 16.429a5 5 0 0 1 7 0"/></svg>
      </span>
      <svg class="u-tile-arrow" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M5 12h14"/><path d="m12 5 7 7-7 7"/></svg>
    </div>
    <div class="u-tile-title">Eduroam Wi-Fi</div>
    <div class="u-tile-desc">Manual setup for macOS, Windows, Android &amp; Linux.</div>
  </a>

  <a class="u-tile" href="PraktischeInformatik/git/">
    <div class="u-tile-head">
      <span class="u-icon-box u-ico-blue" aria-hidden="true">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><line x1="6" x2="6" y1="3" y2="15"/><circle cx="18" cy="6" r="3"/><circle cx="6" cy="18" r="3"/><path d="M18 9a9 9 0 0 1-9 9"/></svg>
      </span>
      <svg class="u-tile-arrow" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M5 12h14"/><path d="m12 5 7 7-7 7"/></svg>
    </div>
    <div class="u-tile-title">WTF is Git?</div>
    <div class="u-tile-desc">SSH keys, commits, branches &amp; merge conflicts.</div>
  </a>

  <a class="u-tile" href="campus-setup/#free-student-software">
    <div class="u-tile-head">
      <span class="u-icon-box u-ico-amber" aria-hidden="true">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 2l-2 2m-7.61 7.61a5.5 5.5 0 1 1-7.778 7.778 5.5 5.5 0 0 1 7.777-7.777zm0 0L15.5 7.5m0 0 3 3L22 7l-3-3m-3.5 3.5L19 4"/></svg>
      </span>
      <svg class="u-tile-arrow" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M5 12h14"/><path d="m12 5 7 7-7 7"/></svg>
    </div>
    <div class="u-tile-title">Free Windows &amp; Azure</div>
    <div class="u-tile-desc">Claim student licenses and cloud credits.</div>
  </a>

  <a class="u-tile" href="campus-setup/#printing-in-mzh-fb3">
    <div class="u-tile-head">
      <span class="u-icon-box u-ico-violet" aria-hidden="true">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polyline points="6 9 6 2 18 2 18 9"/><path d="M6 18H4a2 2 0 0 1-2-2v-5a2 2 0 0 1 2-2h16a2 2 0 0 1 2 2v5a2 2 0 0 1-2 2h-2"/><rect width="12" height="8" x="6" y="14"/></svg>
      </span>
      <svg class="u-tile-arrow" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M5 12h14"/><path d="m12 5 7 7-7 7"/></svg>
    </div>
    <div class="u-tile-title">Free MZH Printing</div>
    <div class="u-tile-desc">How to use your 300 free pages / semester.</div>
  </a>
</div>

<div class="u-kicker">Explore the Archive</div>

## Browse by Topic

<div class="u-grid u-grid-2">
  <a class="u-hub-card" href="Medieninformatik/Medieninformatik1/WiSe2122/slides/">
    <span class="u-icon-box u-ico-violet" aria-hidden="true">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect width="20" height="14" x="2" y="3" rx="2"/><line x1="8" x2="16" y1="21" y2="21"/><line x1="12" x2="12" y1="17" y2="21"/></svg>
    </span>
    <div class="u-hub-body">
      <div class="u-hub-top">
        <span class="u-tile-title">Medieninformatik Slides</span>
        <svg class="u-tile-arrow" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M5 12h14"/><path d="m12 5 7 7-7 7"/></svg>
      </div>
      <div class="u-tile-desc">Four semesters of annotated MI 1 &amp; MI 2 tutorial decks and Q&amp;A sheets.</div>
      <div class="u-hub-meta">
        <span class="u-badge">WiSe 21/22</span>
        <span class="u-badge">WiSe 20/21</span>
        <span class="u-badge">WiSe 19/20</span>
        <span class="u-badge">SoSe 21</span>
      </div>
    </div>
  </a>

  <a class="u-hub-card" href="praktische-informatik/">
    <span class="u-icon-box u-ico-blue" aria-hidden="true">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polyline points="16 18 22 12 16 6"/><polyline points="8 6 2 12 8 18"/></svg>
    </span>
    <div class="u-hub-body">
      <div class="u-hub-top">
        <span class="u-tile-title">Praktische Informatik 1 &amp; 2</span>
        <svg class="u-tile-arrow" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M5 12h14"/><path d="m12 5 7 7-7 7"/></svg>
      </div>
      <div class="u-tile-desc">Java data structures, sorting &amp; search implementations, LaTeX templates, and Git videos.</div>
      <div class="u-hub-meta">
        <span class="u-badge">Java OOP</span>
        <span class="u-badge">Algorithms</span>
        <span class="u-badge">LaTeX</span>
      </div>
    </div>
  </a>

  <a class="u-hub-card" href="publications/">
    <span class="u-icon-box u-ico-crimson" aria-hidden="true">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M22 10v6M2 10l10-5 10 5-10 5z"/><path d="M6 12v5c3 3 9 3 12 0v-5"/></svg>
    </span>
    <div class="u-hub-body">
      <div class="u-hub-top">
        <span class="u-tile-title">Publications &amp; Theses</span>
        <svg class="u-tile-arrow" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M5 12h14"/><path d="m12 5 7 7-7 7"/></svg>
      </div>
      <div class="u-tile-desc">B-Human RoboCup Bachelor thesis (1.3), Olfactory ML Master thesis, and research papers.</div>
      <div class="u-hub-meta">
        <span class="u-badge">B-Human</span>
        <span class="u-badge">Machine Learning</span>
        <span class="u-badge">Fraunhofer MEVIS</span>
      </div>
    </div>
  </a>

  <a class="u-hub-card" href="freetime/">
    <span class="u-icon-box u-ico-amber" aria-hidden="true">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polyline points="4 17 10 11 4 5"/><line x1="12" x2="20" y1="19" y2="19"/></svg>
    </span>
    <div class="u-hub-body">
      <div class="u-hub-top">
        <span class="u-tile-title">Scripts, Tools &amp; Side Projects</span>
        <svg class="u-tile-arrow" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M5 12h14"/><path d="m12 5 7 7-7 7"/></svg>
      </div>
      <div class="u-tile-desc">PowerShell &amp; Python utilities, Glass Dock, UniMensa notifier, and YouTube channels.</div>
      <div class="u-hub-meta">
        <span class="u-badge">Python</span>
        <span class="u-badge">PowerShell</span>
        <span class="u-badge">Glass Dock</span>
      </div>
    </div>
  </a>
</div>

<div class="u-author-bar">
  <div class="u-author-left">
    <div class="u-avatar" aria-hidden="true">LH</div>
    <div class="u-author-text">
      <div class="u-author-name">Curated by Leonard Haddad</div>
      <div class="u-author-role">CS Graduate (Uni Bremen) · Senior Software Engineer at Horváth.AI · CEO at IsraTech · Ex-DLR &amp; adesso SE</div>
    </div>
  </div>
  <div class="u-author-actions">
    <a class="u-pill" href="https://leolion.tk" target="_blank" rel="noopener">Portfolio ↗</a>
    <a class="u-pill" href="https://isratech.software" target="_blank" rel="noopener">IsraTech ↗</a>
    <a class="u-btn u-btn-primary" href="mailto:haddad@isratech.software">Get in Touch</a>
  </div>
</div>
