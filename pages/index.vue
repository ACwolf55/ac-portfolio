<template>
  <div class="home">

    <!-- ===================== HERO ===================== -->
    <section class="hero">
      <div class="hero-bg-grid"></div>
      <div class="hero-bg-glow"></div>
      <div class="container hero-content">
        <p class="hero-eyebrow">
          <span class="mono">// hello world</span>
        </p>
        <h1 class="hero-title">
          I'm <span class="text-accent">Alexander Crowe</span>,<br />
          a full-stack developer.
        </h1>
        <p class="hero-subtitle">
          I build things for the web — from Spring Boot APIs on AWS to React and Vue frontends.
          I care about clean code, real shipping, and getting better every week.
        </p>
        <div class="hero-actions">
          <NuxtLink to="/projects" class="btn btn-primary">See my work</NuxtLink>
          <NuxtLink to="/contact" class="btn btn-outline">Get in touch</NuxtLink>
        </div>
        <div class="hero-stack">
          <span class="tag">React</span>
          <span class="tag">TypeScript</span>
          <span class="tag">Vue</span>
          <span class="tag">Spring Boot</span>
          <span class="tag">AWS</span>
          <span class="tag">PostgreSQL</span>
        </div>
      </div>
      <div class="hero-scroll-hint">
        <span>scroll</span>
        <div class="scroll-bar"></div>
      </div>
    </section>

    <!-- ===================== PROJECTS ===================== -->
    <section class="section">
      <div class="container">
        <p class="section-label">// featured work</p>
        <h2 class="section-title">What I've <span>Built</span></h2>
        <div class="accent-divider"></div>

        <div class="projects-grid">

          <!-- Project 1 — PKM Team Builder -->
          <div class="project-card card card--lined">
            <img src="/pkm-home.png" alt="Pokémon Team Builder — building a team with live PokéAPI data" class="project-thumb" />
            <div class="project-card-header">
              <div class="project-icon">&#9733;</div>
              <div class="project-links">
                <a href="https://pkmteambuilder.xyz" target="_blank" class="icon-link" title="Live site">
                  &#8599;
                </a>
                <a href="https://github.com/ACwolf55" target="_blank" class="icon-link" title="GitHub">
                  &#60;/&#62;
                </a>
              </div>
            </div>
            <h3>Pokémon Team Builder</h3>
            <p class="project-desc">
              Build and save your Pokémon teams with real stats pulled from PokéAPI.
              Full auth, persistent storage, and deployed end-to-end on AWS.
            </p>
            <div class="project-highlights">
              <span class="highlight-item">&#10003; Spring Boot + AWS Elastic Beanstalk</span>
              <span class="highlight-item">&#10003; Debugged real IPv6/IPv4 networking issue</span>
              <span class="highlight-item">&#10003; JWT auth + PostgreSQL (Supabase)</span>
            </div>
            <div class="project-tags">
              <span class="tag">React</span>
              <span class="tag">TypeScript</span>
              <span class="tag">Tailwind</span>
              <span class="tag">Spring Boot</span>
              <span class="tag">AWS EB</span>
            </div>
          </div>

          <!-- Project 2 — Dawg Sports -->
          <div class="project-card card card--lined">
            <img src="/dawg-sports-2026.png" alt="Dawg Sports — NFL power rankings, top dawgs, and dawg watch" class="project-thumb" />
            <div class="project-card-header">
              <div class="project-icon">&#127944;</div>
              <div class="project-links">
                <a href="https://dawg-sports-vue.vercel.app/" target="_blank" class="icon-link" title="Live site">
                  &#8599;
                </a>
                <a href="https://github.com/ACwolf55" target="_blank" class="icon-link" title="GitHub">
                  &#60;/&#62;
                </a>
              </div>
            </div>
            <h3>Dawg Sports</h3>
            <p class="project-desc">
              NFL and NBA sports site with live rankings, standings, and commentary.
              A fun project built to explore real sports data APIs.
            </p>
            <div class="project-tags">
              <span class="tag">Vue</span>
              <span class="tag">JavaScript</span>
              <span class="tag">CSS</span>
            </div>
          </div>

          <!-- Project 3 — SSB League -->
          <div class="project-card card card--lined">
            <img src="/ssb-home.png" alt="SSB League — home page with tournaments" class="project-thumb" />
            <div class="project-card-header">
              <div class="project-icon">&#9876;</div>
              <div class="project-links">
                <a href="https://github.com/ACwolf55" target="_blank" class="icon-link" title="GitHub">
                  &#60;/&#62;
                </a>
              </div>
            </div>
            <h3>SSB League</h3>
            <p class="project-desc">
              Smash Bros league site for tracking tournament brackets and player info.
              Built for a real community of players.
            </p>
            <div class="project-tags">
              <span class="tag">JavaScript</span>
              <span class="tag">CSS</span>
            </div>
          </div>

        </div>

        <div class="projects-cta">
          <NuxtLink to="/projects" class="btn btn-outline">View all projects →</NuxtLink>
        </div>
      </div>
    </section>

    <!-- ===================== ABOUT BLURB ===================== -->
    <section class="section about-blurb-section">
      <div class="container about-blurb">
        <div class="about-blurb-text">
          <p class="section-label">// about me</p>
          <h2 class="section-title">Not a typical <span>background</span>.</h2>
          <div class="accent-divider"></div>
          <p>
            I started in music business, then discovered coding during the Disney College Program —
            no plan, just curiosity. That curiosity turned into a bootcamp, a teaching role at that
            same bootcamp, freelance contracts, and a Java apprenticeship. Now I'm here, building
            real full-stack apps and shipping them.
          </p>
          <p style="margin-top: 1rem;">
            I've debugged production routing bugs, taught React live to students, and deployed to AWS.
            I write code the way I'd want someone else to — honest, readable, and tested enough to sleep on.
          </p>
          <NuxtLink to="/about" class="btn btn-outline" style="margin-top: 1.5rem;">Full story →</NuxtLink>
        </div>
        <div class="about-blurb-stats">
          <div class="stat-card card--lined">
            <span class="stat-num">5+</span>
            <span class="stat-label">Years coding</span>
          </div>
          <div class="stat-card card--lined">
            <span class="stat-num">React</span>
            <span class="stat-label">Primary frontend</span>
          </div>
          <div class="stat-card card--lined">
            <span class="stat-num">Java</span>
            <span class="stat-label">Primary backend</span>
          </div>
          <div class="stat-card card--lined">
            <span class="stat-num">AWS</span>
            <span class="stat-label">Deployed on</span>
          </div>
        </div>
      </div>
    </section>

    <!-- ===================== CONTACT CTA ===================== -->
    <section class="section cta-section">
      <div class="container cta-inner">
        <div class="cta-glow"></div>
        <p class="section-label">// what's next</p>
        <h2>Let's work <span class="text-accent">together.</span></h2>
        <p class="cta-body">
          I'm actively looking for full-stack developer roles. If you're building something interesting
          and want someone who ships, reach out.
        </p>
        <div class="cta-actions">
          <a href="mailto:alexcwolf5@gmail.com" class="btn btn-primary">Email me</a>
          <a href="https://linkedin.com/in/alexander-crowe-dev/" target="_blank" class="btn btn-outline">LinkedIn</a>
        </div>
      </div>
    </section>

  </div>
</template>

<script setup>
useHead({
  title: 'Alexander Crowe | Full-Stack Developer',
})
</script>

<style scoped>
/* ===== Hero ===== */
.hero {
  position: relative;
  min-height: 92vh;
  display: flex;
  align-items: center;
  overflow: hidden;
}

/* Dot-grid background (mihoyo-style) */
.hero-bg-grid {
  position: absolute;
  inset: 0;
  background-image:
    radial-gradient(circle, rgba(91, 200, 245, 0.12) 1px, transparent 1px);
  background-size: 36px 36px;
  mask-image: radial-gradient(ellipse 80% 80% at 50% 50%, black 40%, transparent 100%);
  -webkit-mask-image: radial-gradient(ellipse 80% 80% at 50% 50%, black 40%, transparent 100%);
}

/* Big ambient glow center-left */
.hero-bg-glow {
  position: absolute;
  top: 10%;
  left: -10%;
  width: 60vw;
  height: 60vw;
  background: radial-gradient(circle, rgba(91, 200, 245, 0.07) 0%, transparent 70%);
  pointer-events: none;
}

.hero-content {
  position: relative;
  z-index: 2;
  padding-top: 2rem;
  padding-bottom: 4rem;
  max-width: 820px;
}

.hero-eyebrow {
  margin-bottom: 1rem;
  color: var(--accent-primary);
  font-size: 0.9rem;
}

.hero-title {
  margin-bottom: 1.25rem;
  text-shadow: 0 0 60px rgba(91, 200, 245, 0.15);
}

.hero-subtitle {
  font-size: 1.1rem;
  color: var(--text-secondary);
  max-width: 580px;
  margin-bottom: 2rem;
  line-height: 1.75;
}

.hero-actions {
  display: flex;
  gap: 1rem;
  flex-wrap: wrap;
  margin-bottom: 2.5rem;
}

.hero-stack {
  display: flex;
  gap: 0.5rem;
  flex-wrap: wrap;
}

/* Scroll hint */
.hero-scroll-hint {
  position: absolute;
  bottom: 2rem;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.5rem;
  color: var(--text-muted);
  font-family: 'JetBrains Mono', monospace;
  font-size: 0.65rem;
  letter-spacing: 0.15em;
  text-transform: uppercase;
}

.scroll-bar {
  width: 1px;
  height: 40px;
  background: linear-gradient(to bottom, var(--accent-primary), transparent);
  animation: scrollPulse 2s ease-in-out infinite;
}

@keyframes scrollPulse {
  0%, 100% { opacity: 0.4; transform: scaleY(1); }
  50% { opacity: 1; transform: scaleY(1.1); }
}

/* ===== Projects grid ===== */
.projects-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 1.5rem;
}

.project-card {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.project-thumb {
  width: 100%;
  aspect-ratio: 16 / 9;
  object-fit: cover;
  border-radius: var(--radius-md, 8px);
  border: 1px solid var(--bg-border);
  display: block;
  transition: transform var(--transition), border-color var(--transition);
}

.project-card:hover .project-thumb {
  border-color: var(--accent-deep);
  transform: scale(1.01);
}

.project-card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.project-icon {
  font-size: 1.4rem;
  color: var(--accent-primary);
}

.project-links {
  display: flex;
  gap: 0.75rem;
}

.icon-link {
  font-size: 1.1rem;
  color: var(--text-muted);
  transition: color var(--transition);
}

.icon-link:hover {
  color: var(--accent-primary);
}

.project-desc {
  font-size: 0.92rem;
  color: var(--text-secondary);
  line-height: 1.65;
  flex: 1;
}

.project-highlights {
  display: flex;
  flex-direction: column;
  gap: 0.3rem;
}

.highlight-item {
  font-size: 0.8rem;
  color: var(--accent-primary);
  font-family: 'JetBrains Mono', monospace;
}

.project-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 0.4rem;
  margin-top: auto;
}

.projects-cta {
  margin-top: 2.5rem;
  text-align: center;
}

/* ===== About blurb ===== */
.about-blurb-section {
  background: var(--bg-surface);
  border-top: 1px solid var(--bg-border);
  border-bottom: 1px solid var(--bg-border);
}

.about-blurb {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 4rem;
  align-items: center;
}

.about-blurb-text p {
  color: var(--text-secondary);
  font-size: 0.95rem;
}

.about-blurb-stats {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1rem;
}

.stat-card {
  background: var(--bg-elevated);
  border: 1px solid var(--bg-border);
  border-radius: var(--radius-md);
  padding: 1.25rem;
  display: flex;
  flex-direction: column;
  gap: 0.3rem;
  transition: all var(--transition);
}

.stat-card:hover {
  border-color: var(--accent-deep);
  box-shadow: var(--glow-primary);
}

.stat-num {
  font-family: 'Rajdhani', sans-serif;
  font-size: 1.6rem;
  font-weight: 700;
  color: var(--accent-primary);
  line-height: 1;
}

.stat-label {
  font-size: 0.78rem;
  color: var(--text-muted);
  font-family: 'JetBrains Mono', monospace;
  letter-spacing: 0.06em;
}

/* ===== CTA section ===== */
.cta-section {
  text-align: center;
  position: relative;
  overflow: hidden;
}

.cta-glow {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  width: 500px;
  height: 500px;
  background: radial-gradient(circle, rgba(91, 200, 245, 0.06) 0%, transparent 70%);
  pointer-events: none;
}

.cta-inner {
  position: relative;
  z-index: 1;
}

.cta-inner .section-label {
  display: block;
  margin-bottom: 0.75rem;
}

.cta-inner h2 {
  margin-bottom: 1rem;
}

.cta-body {
  max-width: 520px;
  margin: 0 auto 2rem;
  color: var(--text-secondary);
}

.cta-actions {
  display: flex;
  gap: 1rem;
  justify-content: center;
  flex-wrap: wrap;
}

/* ===== Responsive ===== */
@media (max-width: 768px) {
  .about-blurb {
    grid-template-columns: 1fr;
    gap: 2.5rem;
  }

  .hero-title {
    font-size: clamp(2rem, 8vw, 3rem);
  }
}
</style>
