---
layout: archive
title: "Noticias y Actualidad"
permalink: /noticias/
author_profile: true
---

<style>
  .news-page {
    --ink: #0f172a;
    --muted: #475569;
    --line: #cbd5e1;
    --surface: #ffffff;
    --tint: #f8fafc;
    --accent: #0f4c81;
    --accent-soft: #eef4f9;
    color: var(--ink);
    font-size: 1rem;
    line-height: 1.65;
  }

  .news-card {
    background: var(--surface);
    border: 1px solid var(--line);
    border-top: 4px solid var(--accent);
    border-radius: 6px;
    overflow: hidden;
    margin-bottom: 2rem;
    box-shadow: 0 8px 24px -10px rgba(15, 23, 42, 0.14);
  }

  .news-hero {
    display: grid;
    grid-template-columns: 1.2fr 0.8fr;
    background: #0f172a;
    color: #f8fafc;
  }

  @media (max-width: 820px) {
    .news-hero {
      grid-template-columns: 1fr;
    }
  }

  .news-hero-content {
    padding: 1.6rem 1.8rem;
    display: flex;
    flex-direction: column;
    justify-content: center;
  }

  .news-meta {
    display: flex;
    flex-wrap: wrap;
    gap: 0.5rem;
    align-items: center;
    margin-bottom: 0.7rem;
  }

  .news-tag {
    font-size: 0.72rem;
    font-weight: 700;
    letter-spacing: 0.05em;
    text-transform: uppercase;
    background: var(--accent);
    color: #ffffff;
    padding: 0.22rem 0.55rem;
    border-radius: 2px;
  }

  .news-date {
    font-size: 0.84rem;
    color: #cbd5e1;
  }

  .news-title {
    margin: 0;
    font-size: 1.4rem;
    line-height: 1.25;
    font-weight: 700;
    color: #ffffff;
  }

  .news-hero-media {
    min-height: 180px;
    background: #1e293b;
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 0.9rem;
  }

  .news-hero-media img {
    width: 100%;
    height: 100%;
    max-height: 220px;
    object-fit: cover;
    border-radius: 4px;
    border: 1px solid rgba(255, 255, 255, 0.15);
  }

  .news-body {
    padding: 1.4rem 1.8rem 1.6rem;
  }

  .news-body p {
    margin: 0 0 1rem;
    color: #334155;
  }

  .news-actions {
    display: flex;
    flex-wrap: wrap;
    gap: 0.75rem;
    margin-top: 1rem;
  }

  .btn-primary,
  .btn-secondary {
    display: inline-block;
    padding: 0.55rem 1rem;
    border-radius: 4px;
    font-size: 0.88rem;
    font-weight: 600;
    text-decoration: none;
  }

  .btn-primary {
    background: var(--accent);
    color: #ffffff !important;
  }

  .btn-primary:hover {
    background: #0b3a63;
    text-decoration: none;
  }

  .btn-secondary {
    background: var(--accent-soft);
    color: var(--accent) !important;
    border: 1px solid #bfdbfe;
  }

  .btn-secondary:hover {
    background: #dbeafe;
    text-decoration: none;
  }
</style>

<div class="news-page">
  <article class="news-card">
    <div class="news-hero">
      <div class="news-hero-content">
        <div class="news-meta">
          <span class="news-tag">Congreso</span>
          <span class="news-date">Diciembre 2026</span>
        </div>
        <h2 class="news-title">
          Dr. Manuel Rojas integra el comité organizador del SLIC 2027
        </h2>
      </div>

      <div class="news-hero-media">
        <img
          src="https://slic2027.netlify.app/images/banner.jpg"
          alt="SLIC 2027 - Concepción, Chile"
          onerror="this.onerror=null;this.src='https://placehold.co/800x480/0f4c81/ffffff?text=SLIC+2027+%7C+Concepci%C3%B3n,+Chile';"
        >
      </div>
    </div>

    <div class="news-body">
      <p>
        El <strong>Dr. Manuel Andrés Rojas Manríquez</strong> forma parte del equipo organizador del <strong>VI Simposio Latinoamericano de Icnología (SLIC 2027)</strong>, que se realizará del <strong>3 al 8 de mayo de 2027</strong> en la <strong>Universidad Andrés Bello, sede Concepción, Chile</strong>.
      </p>

      <div class="news-actions">
        <a href="https://slic2027.netlify.app/" target="_blank" rel="noopener" class="btn-primary">
          Sitio oficial SLIC 2027
        </a>
        <a href="https://www.ichnologicalassociation.org/meetings" target="_blank" rel="noopener" class="btn-secondary">
          International Ichnological Association
        </a>
      </div>
    </div>
  </article>
</div>
