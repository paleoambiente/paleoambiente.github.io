---
layout: archive
title: "Nuestro Equipo de expertos"
permalink: /lab/
author_profile: true
---

<style>
  .team-page {
    --ink: #0f172a;
    --muted: #475569;
    --line: #cbd5e1;
    --surface: #ffffff;
    --tint: #f8fafc;
    --accent: #0f4c81;
    --accent-soft: #eef4f9;
    color: var(--ink);
    font-size: 1rem;
    line-height: 1.6;
  }

  .team-lead {
    background: var(--tint);
    border-left: 3px solid var(--accent);
    padding: 1.25rem 1.5rem;
    margin-bottom: 2.25rem;
    color: #1e293b;
  }

  .team-lead p {
    margin: 0;
    text-align: left;
  }

  .team-section-head {
    display: flex;
    flex-wrap: wrap;
    align-items: baseline;
    justify-content: space-between;
    gap: 0.5rem 1rem;
    border-bottom: 1.5px solid var(--ink);
    padding-bottom: 0.6rem;
    margin: 2.5rem 0 1.25rem;
  }

  .team-section-head h2 {
    margin: 0;
    font-size: 1.25rem;
    font-weight: 700;
    letter-spacing: -0.01em;
    color: var(--ink);
  }

  .team-section-note {
    font-size: 0.85rem;
    color: var(--muted);
    font-weight: 500;
  }

  .team-governance {
    font-size: 0.95rem;
    color: var(--muted);
    margin: 0 0 1.5rem;
    text-align: left;
  }

  /* Grillas */
  .grid-titulares {
    display: grid;
    grid-template-columns: repeat(3, minmax(0, 1fr));
    gap: 1.5rem;
  }

  .grid-colaboradores {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 1.25rem;
  }

  @media (max-width: 980px) {
    .grid-titulares {
      grid-template-columns: 1fr;
    }
  }

  @media (max-width: 820px) {
    .grid-colaboradores {
      grid-template-columns: 1fr;
    }
  }

  /* Tarjetas */
  .member-card {
    background: var(--surface);
    border: 1px solid var(--line);
    border-top: 3px solid var(--accent);
    border-radius: 4px;
    padding: 1.75rem 1.5rem 1.5rem;
    display: flex;
    flex-direction: column;
    justify-content: space-between;
  }

  .member-card--collab {
    border-top-color: #64748b;
    padding: 1.5rem 1.25rem 1.25rem;
  }

  .member-head {
    display: flex;
    flex-direction: column;
    align-items: center;
    text-align: center;
    gap: 1rem;
    margin-bottom: 1.15rem;
  }

  /* Foto rectangular editorial con doble marco */
  .member-photo {
    width: 170px;
    aspect-ratio: 4 / 5;
    height: auto;
    border-radius: 8px;
    object-fit: cover;
    object-position: center top;
    flex-shrink: 0;
    background: #ffffff;
    padding: 4px;
    border: 1px solid var(--line);
    box-shadow: 0 8px 20px -8px rgba(15, 23, 42, 0.2);
  }

  .member-card--collab .member-photo {
    width: 155px;
  }

  .member-name {
    margin: 0 0 0.2rem;
    font-size: 1.08rem;
    font-weight: 700;
    color: var(--ink);
    line-height: 1.25;
  }

  .member-role {
    font-size: 0.88rem;
    font-weight: 600;
    color: var(--accent);
    margin-bottom: 0.5rem;
  }

  .member-card--collab .member-role {
    color: #334155;
    font-size: 0.86rem;
  }

  .member-tag {
    display: inline-block;
    font-size: 0.72rem;
    font-weight: 600;
    letter-spacing: 0.03em;
    text-transform: uppercase;
    color: var(--accent);
    background: var(--accent-soft);
    padding: 0.22rem 0.6rem;
    border-radius: 2px;
  }

  .member-card--collab .member-tag {
    color: #334155;
    background: #f1f5f9;
  }

  .member-bio {
    margin: 0;
    font-size: 0.92rem;
    color: #334155;
    text-align: left;
  }

  .member-card--collab .member-bio {
    font-size: 0.9rem;
  }

  .member-links {
    margin-top: 1.1rem;
    padding-top: 0.75rem;
    border-top: 1px solid #e2e8f0;
    font-size: 0.85rem;
    text-align: center;
  }

  .member-links a {
    color: var(--accent);
    font-weight: 600;
    text-decoration: none;
  }

  .member-links a:hover {
    text-decoration: underline;
  }
</style>

<div class="team-page">
  <div class="team-lead">
    <p>
      En <strong>Paleoambiente SpA</strong> operamos como una consultora boutique de especialidad. Integramos dirección científica acreditada con ejecución rigurosa en seguimiento de RCA, tramitación ante el Consejo de Monumentos Nacionales (CMN) y control operacional en obra.
    </p>
  </div>

  <div class="team-section-head">
    <h2>Equipo profesional</h2>
    <span class="team-section-note">Res. Ex. N° 650/2022 CMN</span>
  </div>

  <div class="grid-titulares">
    <article class="member-card">
      <div>
        <div class="member-head">
          <img src="/images/manu2.jpeg" alt="Dr. Manuel Andrés Rojas Manríquez" class="member-photo">
          <div>
            <h3 class="member-name">Dr. Manuel Andrés Rojas Manríquez</h3>
            <div class="member-role">Representante Legal</div>
            <span class="member-tag">Geólogo Paleontólogo</span>
          </div>
        </div>
        <p class="member-bio">
          Doctor en Ciencias Geológicas, especialista en paleontología general y paleoicnología. Responsable de la dirección técnica, patrocinio institucional y validación formal de líneas de base, permisos y reportes ante el CMN y la SMA.
        </p>
      </div>
      <div class="member-links">
        <a href="https://www.researchgate.net/profile/Manuel-Rojas-Manriquez" target="_blank" rel="noopener">ResearchGate</a>
      </div>
    </article>

    <article class="member-card">
      <div>
        <div class="member-head">
          <img src="/images/monitoreo1.jpeg" alt="Carlos Asenjo Fernandoy" class="member-photo">
          <div>
            <h3 class="member-name">Carlos Asenjo Fernandoy</h3>
            <div class="member-role">Consultor On Demand</div>
            <span class="member-tag">Geólogo especialista en Paleontología</span>
          </div>
        </div>
        <p class="member-bio">
          Geólogo consultor independiente especializado en gestión de patrimonio paleontológico, estratigrafía y monitoreos en infraestructura. Línea de investigación enfocada en paleobotánica aplicada al paleoclima y paleoicnología.
        </p>
      </div>
      <div class="member-links">
        <a href="https://cl.linkedin.com/in/carlos-asenjo-fernandoy-3b3857155" target="_blank" rel="noopener">LinkedIn</a>
      </div>
    </article>

    <article class="member-card">
      <div>
        <div class="member-head">
          <img src="/images/mario.jpg" alt="Mario Cárdenas Gatica, MSc" class="member-photo">
          <div>
            <h3 class="member-name">Mario Cárdenas Gatica, MSc</h3>
            <div class="member-role">Riesgos Geológicos, SIG y Monitoreo</div>
            <span class="member-tag">UNAB · Univ. de Zaragoza</span>
          </div>
        </div>
        <p class="member-bio">
          Máster en Geología Aplicada a la Ingeniería y el Medio Ambiente. Estabilidad de taludes (fotogrametría, GNSS, InSAR), ArcGIS Pro/QGIS avanzados, monitoreo paleontológico (Línea 7 Metro, eólicos/fotovoltaicos) y cartografía/PAS SEIA.
        </p>
      </div>
    </article>
  </div>

  <div class="team-section-head">
    <h2>Equipo Colaborador y Especialistas</h2>
    <span class="team-section-note">Terreno, SIG y Riesgos</span>
  </div>

  <p class="team-governance">
    Todos los registros, inducciones y levantamientos en obra se ejecutan bajo supervisión directa y visación de los profesionales titulares acreditados.
  </p>

  <div class="grid-colaboradores">
    <article class="member-card member-card--collab">
      <div>
        <div class="member-head">
          <img src="/images/marti.jpeg" alt="Martina Dannenberg Reyes" class="member-photo">
          <div>
            <h3 class="member-name">Martina Dannenberg Reyes</h3>
            <div class="member-role">Geóloga Colaboradora de Terreno</div>
            <span class="member-tag">Geología &amp; Paleontología</span>
          </div>
        </div>
        <p class="member-bio">
          Inspecciones de superficie, estratigrafía de campo, control de frentes de excavación, charlas de inducción y apoyo en monitoreos paleontológicos.
        </p>
      </div>
      <div class="member-links">
        <a href="https://cl.linkedin.com/in/martinadannenberg" target="_blank" rel="noopener">LinkedIn</a>
      </div>
    </article>

    <article class="member-card member-card--collab">
      <div>
        <div class="member-head">
          <img src="/images/carlos6.jpg" alt="Jose Cabello" class="member-photo">
          <div>
            <h3 class="member-name">Jose Cabello</h3>
            <div class="member-role">Profesional Colaborador de Terreno</div>
            <span class="member-tag">Geología &amp; Paleontología</span>
          </div>
        </div>
        <p class="member-bio">
          Supervisión continua de movimientos de tierras, sistematización de registros de terreno y apoyo en capacitaciones a trabajadores.
        </p>
      </div>
    </article>

    <article class="member-card member-card--collab">
      <div>
        <div class="member-head">
          <img src="/images/javi.jpeg" alt="Javiera Retamal" class="member-photo">
          <div>
            <h3 class="member-name">Javiera Retamal</h3>
            <div class="member-role">Profesional Colaboradora de Terreno</div>
            <span class="member-tag">Geología &amp; Paleontología</span>
          </div>
        </div>
        <p class="member-bio">
          Supervisión paleontológica continua en frentes de obra, líneas de base, sistematización de registros y charlas técnicas.
        </p>
      </div>
    </article>
  </div>
</div>
