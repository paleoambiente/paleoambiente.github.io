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

  .news-intro {
    background: var(--tint);
    border-left: 3px solid var(--accent);
    padding: 1.1rem 1.4rem;
    margin-bottom: 2rem;
    color: #1e293b;
  }

  .news-intro p {
    margin: 0;
  }

  .news-card {
    background: var(--surface);
    border: 1px solid var(--line);
    border-top: 4px solid var(--accent);
    border-radius: 6px;
    overflow: hidden;
    margin-bottom: 2.25rem;
    box-shadow: 0 8px 24px -10px rgba(15, 23, 42, 0.14);
  }

  .news-hero {
    display: grid;
    grid-template-columns: 1.15fr 0.85fr;
    gap: 0;
    background: #0f172a;
    color: #f8fafc;
  }

  @media (max-width: 820px) {
    .news-hero {
      grid-template-columns: 1fr;
    }
  }

  .news-hero-content {
    padding: 2rem;
    display: flex;
    flex-direction: column;
    justify-content: center;
  }

  .news-meta {
    display: flex;
    flex-wrap: wrap;
    gap: 0.5rem;
    align-items: center;
    margin-bottom: 0.85rem;
  }

  .news-tag {
    display: inline-block;
    font-size: 0.72rem;
    font-weight: 700;
    letter-spacing: 0.05em;
    text-transform: uppercase;
    background: var(--accent);
    color: #ffffff;
    padding: 0.25rem 0.6rem;
    border-radius: 2px;
  }

  .news-date {
    font-size: 0.85rem;
    color: #cbd5e1;
  }

  .news-title {
    margin: 0 0 0.75rem;
    font-size: 1.55rem;
    line-height: 1.25;
    font-weight: 700;
    color: #ffffff;
  }

  .news-subtitle {
    margin: 0;
    font-size: 0.98rem;
    color: #e2e8f0;
  }

  .news-hero-media {
    position: relative;
    min-height: 240px;
    background: #1e293b;
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 1rem;
  }

  /* Imagen externa con respaldo limpio si el navegador bloquea el hotlink */
  .news-hero-media img {
    width: 100%;
    height: 100%;
    max-height: 300px;
    object-fit: cover;
    border-radius: 4px;
    border: 1px solid rgba(255, 255, 255, 0.15);
  }

  .news-body {
    padding: 1.85rem 2rem;
  }

  .news-body p {
    margin: 0 0 1.1rem;
    color: #334155;
  }

  .news-highlights {
    display: grid;
    grid-template-columns: repeat(3, minmax(0, 1fr));
    gap: 1rem;
    margin: 1.5rem 0;
  }

  @media (max-width: 720px) {
    .news-highlights {
      grid-template-columns: 1fr;
    }
  }

  .highlight-box {
    background: var(--tint);
    border: 1px solid #e2e8f0;
    border-left: 3px solid var(--accent);
    border-radius: 4px;
    padding: 0.9rem 1rem;
  }

  .highlight-label {
    font-size: 0.72rem;
    text-transform: uppercase;
    letter-spacing: 0.04em;
    font-weight: 700;
    color: var(--accent);
    margin-bottom: 0.25rem;
  }

  .highlight-value {
    font-size: 0.95rem;
    font-weight: 600;
    color: var(--ink);
  }

  .news-actions {
    display: flex;
    flex-wrap: wrap;
    gap: 0.75rem;
    margin-top: 1.5rem;
    padding-top: 1.25rem;
    border-top: 1px solid #e2e8f0;
  }

  .btn-primary,
  .btn-secondary {
    display: inline-block;
    padding: 0.6rem 1.1rem;
    border-radius: 4px;
    font-size: 0.9rem;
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
  <div class="news-intro">
    <p>
      Hitos científicos, participación en congresos internacionales y novedades de <strong>Paleoambiente SpA</strong> en geología, paleontología aplicada y patrimonio natural.
    </p>
  </div>

  <!-- Noticia Destacada: SLIC 2027 -->
  <article class="news-card">
    <div class="news-hero">
      <div class="news-hero-content">
        <div class="news-meta">
          <span class="news-tag">Congreso Internacional</span>
          <span class="news-date">Diciembre 2026</span>
        </div>
        <h2 class="news-title">
          El Doctor Manuel Rojas participa en la organización del VI Simposio Latinoamericano de Icnología (SLIC 2027)
        </h2>
        <p class="news-subtitle">
          El encuentro reunirá a especialistas internacionales en Concepción, Chile, consolidando el liderazgo técnico y científico de nuestro equipo en el estudio de trazas fósiles.
        </p>
      </div>

      <div class="news-hero-media">
        <!-- Carga de imagen/banner desde el sitio oficial o respaldo externo -->
        <img
          src="https://slic2027.netlify.app/images/banner.jpg"
          alt="VI Simposio Latinoamericano de Icnología - SLIC 2027, Concepción, Chile"
          onerror="this.onerror=null;this.src='https://placehold.co/800x520/0f4c81/ffffff?text=SLIC+2027+%7C+Concepci%C3%B3n,+Chile';"
        >
      </div>
    </div>

    <div class="news-body">
      <p>
        Nos enorgullece anunciar que nuestro profesional <strong>Dr. Manuel Andrés Rojas Manríquez</strong> (o reemplaza por el nombre que corresponda) forma parte del equipo organizador del <strong>VI Simposio Latinoamericano de Icnología (SLIC 2027)</strong>, uno de los eventos más relevantes de la especialidad en Latinoamérica.
      </p>

      <p>
        El simposio se desarrollará en la <strong>Universidad Andrés Bello, sede Concepción</strong>, convocando a investigadores, académicos y consultores dedicados al estudio e interpretación del registro icnológico (trazas fósiles en ambientes continentales y marinos) mediante presentaciones orales y pósters.
      </p>

      <div class="news-highlights">
        <div class="highlight-box">
          <div class="highlight-label">Fechas</div>
          <div class="highlight-value">3 al 8 de mayo de 2027</div>
        </div>
        <div class="highlight-box">
          <div class="highlight-label">Sede</div>
          <div class="highlight-value">UNAB, Concepción, Chile</div>
        </div>
        <div class="highlight-box">
          <div class="highlight-label">Modalidad</div>
          <div class="highlight-value">Ponencias orales y pósters</div>
        </div>
      </div>

      <p>
        Esta participación refleja el vínculo permanente de <strong>Paleoambiente SpA</strong> con la investigación de frontera, lo que nos permite trasladar rigor científico actualizado a los proyectos ambientales, líneas de base y monitoreos paleontológicos de nuestros clientes.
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

  <!-- Segunda Noticia: Avance definición de fósil en el Senado -->
  <article class="news-card">
    <div class="news-hero">
      <div class="news-hero-content">
        <div class="news-meta">
          <span class="news-tag">Patrimonio y Ciencia</span>
          <span class="news-date">14 de diciembre de 2026</span>
        </div>
        <h2 class="news-title">
          Avance en el Senado: aprueban definición de fósil impulsada por la AChP
        </h2>
        <p class="news-subtitle">
          La Comisión de Cultura del Senado aprobó el concepto de fósil propuesto por la comunidad paleontológica durante la tramitación de la Ley de Patrimonio.
        </p>
      </div>

      <div class="news-hero-media">
        <img
          src="https://placehold.co/800x520/0f4c81/ffffff?text=Senado+Chile+%7C+Definici%C3%B3n+de+F%C3%B3sil"
          alt="Sesión de la Comisión de Cultura del Senado - Ley de Patrimonio"
        >
      </div>
    </div>

    <div class="news-body">
      <p>
        En la sesión del 14 de diciembre de 2026 de la Comisión de Cultura del Senado se aprobó el término de fósil impulsado por la Asociación Chilena de Paleontología (AChP), un avance relevante para sostener el criterio técnico en la discusión legislativa.
      </p>

      <div class="news-actions">
        <a href="https://tv.senado.cl/tvsenado/comisiones/permanentes/cultura-patrimonio-artes-deporte-y-recreacion/comision-de-cultura-patrimonio-artes-deportes-y/2026-12-14/133701.html" target="_blank" rel="noopener" class="btn-primary">
          Ver sesión en TV Senado
        </a>
        <a href="https://www.achp.cl/" target="_blank" rel="noopener" class="btn-secondary">
          AChP Chile
        </a>
      </div>
    </div>
  </article>

  <!-- Tercera Noticia: Reforma Ley 17.288 / Proyecto de Ley de Patrimonio Cultural -->
  <article class="news-card">
    <div class="news-hero">
      <div class="news-hero-content">
        <div class="news-meta">
          <span class="news-tag">Normativa</span>
          <span class="news-date">Noviembre – Diciembre 2026</span>
        </div>
        <h2 class="news-title">
          Reforma a la Ley N.º 17.288: en qué va el Proyecto de Ley de Patrimonio Cultural
        </h2>
        <p class="news-subtitle">
          No es una resolución exenta ni un decreto: el cambio de fondo se tramita en el Senado (Boletín N.º 12.712-24), con movimientos normativos registrados en el último bimestre.
        </p>
      </div>

      <div class="news-hero-media">
        <img
          src="https://placehold.co/800x520/0f4c81/ffffff?text=Ley+17.288+%7C+Bolet%C3%ADn+12.712-24"
          alt="Tramitación legislativa del Proyecto de Ley de Patrimonio Cultural en Chile"
        >
      </div>
    </div>

    <div class="news-body">
      <p>
        La reforma estructural de la institucionalidad patrimonial en Chile corresponde al <strong>Proyecto de Ley de Patrimonio Cultural (Boletín N.º 12.712-24)</strong>, en segundo trámite constitucional en el Senado, con urgencias legislativas activadas en noviembre y diciembre de 2026. A la par, la ficha de la <strong>Ley N.º 17.288</strong> en Ley Chile (BCN) consigna actualizaciones normativas recientes (incluida una modificación del 1 de noviembre de 2026 y ajustes de permisos vinculados al D.O. del 17 de octubre de 2026).
      </p>

      <div class="news-actions">
        <a href="https://tramitacion.senado.cl/appsenado/templates/tramitacion/index.php?boletin_ini=12712-24" target="_blank" rel="noopener" class="btn-primary">
          Tramitación Boletín 12.712-24
        </a>
        <a href="https://www.bcn.cl/leychile/navegar?idNorma=28892" target="_blank" rel="noopener" class="btn-secondary">
          Ley 17.288 en BCN
        </a>
      </div>
    </div>
  </article>
</div>
