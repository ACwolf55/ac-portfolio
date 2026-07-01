<template>
  <div class="projects-page">
    <section class="page-hero">
      <div class="container">
        <p class="section-label">// my work</p>
        <h1>Projects</h1>
        <div class="accent-divider"></div>
        <p class="page-subtitle">
          Real apps, shipped. Each one taught me something I couldn't learn from a tutorial.
        </p>
      </div>
    </section>

    <!-- ===== Flagship projects ===== -->
    <section class="section">
      <div class="container">
        <p class="section-label">// flagship</p>
        <h2 class="section-title">Main <span>Projects</span></h2>

        <!-- PKM Team Builder -->
        <div class="project-feature">
          <div class="project-feature-content">
            <div class="feature-badges">
              <span class="tag tag-gold">Featured</span>
              <span class="tag">Full Stack</span>
            </div>
            <h3>Pokémon Team Builder</h3>
            <p>
              Build and save your Pokémon teams using real stats from PokéAPI. Users register,
              log in, and manage their teams — all persisted to a PostgreSQL database.
              The whole thing is deployed: React frontend on Vercel, Spring Boot API on AWS Elastic Beanstalk.
            </p>
            <p style="margin-top: 0.75rem;">
              Along the way I debugged a real production issue — the AWS environment was IPv4-only,
              but Supabase's direct host is IPv6. Tracked it down and solved it by switching to the
              IPv4 session pooler. Not a tutorial problem.
            </p>
            <div class="feature-highlights">
              <div class="highlight-row">
                <span class="hl-icon text-accent">&#10003;</span>
                <span>JWT auth — register, login, protected routes</span>
              </div>
              <div class="highlight-row">
                <span class="hl-icon text-accent">&#10003;</span>
                <span>PokéAPI integration — live sprites, types, base stats</span>
              </div>
              <div class="highlight-row">
                <span class="hl-icon text-accent">&#10003;</span>
                <span>AWS Elastic Beanstalk deployment + IPv4/IPv6 networking debug</span>
              </div>
              <div class="highlight-row">
                <span class="hl-icon text-accent">&#10003;</span>
                <span>PostgreSQL via Supabase — full CRUD on teams</span>
              </div>
            </div>
            <div class="feature-stack">
              <span class="tag">React 18</span>
              <span class="tag">TypeScript</span>
              <span class="tag">Tailwind</span>
              <span class="tag">Spring Boot 3.2</span>
              <span class="tag">Java 20</span>
              <span class="tag">PostgreSQL</span>
              <span class="tag">AWS EB</span>
              <span class="tag">JWT</span>
            </div>
            <div class="feature-links">
              <a href="https://pkmteambuilder.xyz" target="_blank" class="btn btn-primary">Live Site ↗</a>
              <a href="https://github.com/ACwolf55" target="_blank" class="btn btn-outline">GitHub ↗</a>
            </div>
          </div>
          <div class="feature-shots">
            <figure>
              <img src="/pkm-home.png" alt="Building a Pokémon team with live PokéAPI data" />
              <figcaption>// building a team — live PokéAPI fetch</figcaption>
            </figure>
            <figure>
              <img src="/pkm-saved-team.png" alt="Saved Pokémon team showing top stats" />
              <figcaption>// saved team — top stats</figcaption>
            </figure>
          </div>
        </div>

        <!-- Dawg Sports -->
        <div class="project-feature">
          <div class="project-feature-content">
            <div class="feature-badges">
              <span class="tag">Frontend</span>
              <span class="tag">Sports Data</span>
            </div>
            <h3>Dawg Sports</h3>
            <p>
              NFL and NBA sports site with live rankings, standings, and commentary.
              Built to explore real sports data APIs and get more reps with Vue.
            </p>
            <div class="feature-stack">
              <span class="tag">Vue</span>
              <span class="tag">JavaScript</span>
              <span class="tag">CSS</span>
            </div>
            <div class="feature-links">
              <a href="https://dawg-sports-vue.vercel.app/" target="_blank" class="btn btn-primary">Live Site ↗</a>
              <a href="https://github.com/ACwolf55" target="_blank" class="btn btn-outline">GitHub ↗</a>
            </div>
          </div>
          <div class="feature-shots">
            <figure>
              <img src="/dawg-sports-2026.png" alt="Dawg Sports home — NFL power rankings, top dawgs, dawg watch" />
              <figcaption>// home — live rankings, top dawgs, dawg watch</figcaption>
            </figure>
          </div>
        </div>

        <!-- SSB League -->
        <div class="project-feature">
          <div class="project-feature-content">
            <div class="feature-badges">
              <span class="tag">Frontend</span>
              <span class="tag">Community</span>
            </div>
            <h3>SSB League</h3>
            <p>
              Smash Bros league site for tracking tournament brackets and player profiles.
              Built for an actual community of players — a real brief, real stakeholders.
            </p>
            <div class="feature-stack">
              <span class="tag">JavaScript</span>
              <span class="tag">CSS</span>
            </div>
            <div class="feature-links">
              <a href="https://github.com/ACwolf55" target="_blank" class="btn btn-outline">GitHub ↗</a>
            </div>
          </div>
          <div class="feature-shots">
            <figure>
              <img src="/ssb-home.png" alt="SSB League home page with tournaments" />
              <figcaption>// home — tournaments overview</figcaption>
            </figure>
            <figure>
              <img src="/ssb-profile.png" alt="SSB League player profile page" />
              <figcaption>// player profile</figcaption>
            </figure>
          </div>
        </div>
      </div>
    </section>

    <!-- ===== Secondary tier ===== -->
    <section class="section secondary-section">
      <div class="container">
        <p class="section-label">// also built</p>
        <h2 class="section-title">Other <span>Work</span></h2>
        <div class="accent-divider"></div>
        <div class="secondary-grid">
          <div class="card card--lined secondary-card">
            <h3>AC-2-Market</h3>
            <p>Marketplace app — product listings, user auth, and a clean storefront UI.</p>
            <div class="secondary-tags">
              <span class="tag">JavaScript</span>
              <span class="tag">Node</span>
            </div>
            <a href="https://github.com/ACwolf55" target="_blank" class="btn btn-outline secondary-btn">GitHub ↗</a>
          </div>
        </div>
      </div>
    </section>
  </div>
</template>

<script setup>
useHead({ title: 'Projects | Alexander Crowe' })
</script>

<style scoped>
.page-hero {
  padding: 4rem 0 2rem;
  border-bottom: 1px solid var(--bg-border);
  background: var(--bg-surface);
}

.page-subtitle {
  max-width: 560px;
  color: var(--text-secondary);
  margin-top: 0.5rem;
}

/* ===== Feature project layout ===== */
.project-feature {
  padding: 2.5rem 0;
  border-bottom: 1px solid var(--bg-border);
  position: relative;
}

/* Grow a cyan line down the left edge on hover */
.project-feature::before {
  content: '';
  position: absolute;
  left: -1.5rem;
  top: 0;
  width: 2px;
  height: 0;
  background: linear-gradient(to bottom, var(--accent-primary), var(--accent-gold));
  border-radius: 2px;
  transition: height 0.45s cubic-bezier(0.4, 0, 0.2, 1);
  box-shadow: var(--glow-primary);
}

.project-feature:hover::before {
  height: 100%;
}

.project-feature:last-child {
  border-bottom: none;
}

.project-feature-content {
  max-width: 780px;
}

.feature-badges {
  display: flex;
  gap: 0.5rem;
  margin-bottom: 1rem;
}

.project-feature h3 {
  font-size: 1.75rem;
  margin-bottom: 0.75rem;
}

.project-feature p {
  color: var(--text-secondary);
  font-size: 0.95rem;
  line-height: 1.75;
}

.feature-highlights {
  margin: 1.25rem 0;
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.highlight-row {
  display: flex;
  align-items: flex-start;
  gap: 0.6rem;
  font-size: 0.9rem;
  color: var(--text-secondary);
}

.hl-icon {
  margin-top: 2px;
  flex-shrink: 0;
}

.feature-stack {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
  margin-bottom: 1.5rem;
}

.feature-links {
  display: flex;
  gap: 1rem;
  flex-wrap: wrap;
}

/* ===== Screenshot gallery ===== */
.feature-shots {
  display: flex;
  gap: 1rem;
  flex-wrap: wrap;
  margin-top: 1.75rem;
  max-width: 780px;
}

.feature-shots figure {
  flex: 1 1 320px;
  margin: 0;
}

.feature-shots img {
  width: 100%;
  border-radius: var(--radius-md, 8px);
  border: 1px solid var(--bg-border);
  display: block;
  transition: transform var(--transition), border-color var(--transition);
}

.feature-shots img:hover {
  border-color: var(--accent-deep);
  transform: scale(1.01);
}

.feature-shots figcaption {
  margin-top: 0.45rem;
  font-size: 0.72rem;
  color: var(--text-muted);
  font-family: 'JetBrains Mono', monospace;
  letter-spacing: 0.04em;
}

/* ===== Secondary tier ===== */
.secondary-section {
  background: var(--bg-surface);
  border-top: 1px solid var(--bg-border);
}

.secondary-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 1.25rem;
}

.secondary-card {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

.secondary-card h3 {
  font-size: 1.2rem;
}

.secondary-card p {
  font-size: 0.88rem;
  color: var(--text-secondary);
  flex: 1;
}

.secondary-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 0.4rem;
}

.secondary-btn {
  margin-top: auto;
  align-self: flex-start;
  font-size: 0.85rem;
  padding: 0.4rem 0.9rem;
}
</style>
