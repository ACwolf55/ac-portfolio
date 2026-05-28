<template>
  <div class="about-page">
    <section class="page-hero">
      <div class="container">
        <p class="section-label">// the real story</p>
        <h1>About Me</h1>
        <div class="accent-divider"></div>
      </div>
    </section>

    <section class="section">
      <div class="container about-layout">

        <!-- Timeline / story -->
        <div class="about-story">
          <h2 class="section-title">Not a <span>typical path</span>.</h2>
          <p>
            I started in music business — that was the plan. Then I did the Disney College Program,
            picked up Python on the side with no real goal, and something clicked. I kept going.
          </p>
          <p>
            After Disney I worked reservation sales at Club Med while teaching myself more.
            Eventually I committed fully and went to <strong>DevMountain bootcamp</strong> (Nov 2020 – March 2021).
          </p>
          <p>
            Right after graduating I got hired back as a <strong>Subject-Matter Expert</strong>
            at DevMountain — via interview and code challenges, not a freebie. I staffed the help queue
            live (React, JS, debugging students' broken code in real time), then built and ran my own lessons,
            and had input on curriculum. As dev hiring slowed and cohorts shrank I went part-time,
            and was let go in August 2024.
          </p>
          <p>
            During that time I also did <strong>freelance work for Barngrover LLC</strong>:
            built <em>MyVCF</em> plus another project that got shelved (client was unfocused — that's real-world dev too).
            I was also brought in to debug and patch a <strong>Next.js mental health chat app</strong> for a separate client.
          </p>
          <p>
            Then a <strong>Revature Java apprenticeship</strong> (Nov 2024 – March 2025):
            finished training, passed the assessment, signed employment forms — but never got a client placement.
            Low demand and most clients required a bachelor's.
          </p>
          <p>
            Now it's May 2026. I'm building real projects, deploying them, and looking for the right team.
            This is the pivot point.
          </p>

          <div class="timeline">
            <div class="tl-item">
              <span class="tl-date">2020</span>
              <div class="tl-content">
                <strong>DevMountain Bootcamp</strong>
                <p>Full-stack web development. Graduated March 2021.</p>
              </div>
            </div>
            <div class="tl-item">
              <span class="tl-date">2021 – 2024</span>
              <div class="tl-content">
                <strong>Subject-Matter Expert, DevMountain</strong>
                <p>Debugged live, built lessons, shaped curriculum. Let go Aug 2024 as cohorts shrank.</p>
              </div>
            </div>
            <div class="tl-item">
              <span class="tl-date">2022 – 2024</span>
              <div class="tl-content">
                <strong>Freelance — Barngrover LLC</strong>
                <p>Built MyVCF, patched a Next.js mental health app, navigated unfocused clients.</p>
              </div>
            </div>
            <div class="tl-item">
              <span class="tl-date">Nov 2024 – Mar 2025</span>
              <div class="tl-content">
                <strong>Software Engineering Apprentice, Revature</strong>
                <p>Finished Java + Spring Boot training, passed assessment. No client placement — low demand.</p>
              </div>
            </div>
            <div class="tl-item tl-item--current">
              <span class="tl-date">2026</span>
              <div class="tl-content">
                <strong>Building & shipping</strong>
                <p>Full-stack projects deployed on AWS. Looking for the right team.</p>
              </div>
            </div>
          </div>
        </div>

        <!-- Skills sidebar -->
        <div class="about-skills">
          <h3 class="skills-heading">Tech Stack</h3>

          <div class="skill-group">
            <p class="skill-group-label">Solid</p>
            <div class="skill-chips">
              <span class="tag">React</span>
              <span class="tag">TypeScript</span>
              <span class="tag">JavaScript</span>
              <span class="tag">Node / Express</span>
              <span class="tag">Java</span>
              <span class="tag">Spring Boot</span>
              <span class="tag">Tailwind</span>
              <span class="tag">CSS</span>
              <span class="tag">PostgreSQL</span>
              <span class="tag">MongoDB</span>
              <span class="tag">Git</span>
              <span class="tag">REST APIs</span>
              <span class="tag">JWT Auth</span>
              <span class="tag">Next.js</span>
            </div>
          </div>

          <div class="skill-group">
            <p class="skill-group-label">Growing</p>
            <div class="skill-chips">
              <span class="tag">Vue / Nuxt</span>
              <span class="tag">AWS</span>
              <span class="tag">Python</span>
            </div>
          </div>

          <div class="skills-values">
            <h3 class="skills-heading" style="margin-top: 2rem;">What I care about</h3>
            <ul class="values-list">
              <li>Shipping real things, not just tutorials</li>
              <li>Honest, readable code over clever code</li>
              <li>Debugging as a skill, not a sign of failure</li>
              <li>Getting better every week</li>
            </ul>
          </div>

          <div class="about-links">
            <a href="https://github.com/ACwolf55" target="_blank" class="btn btn-outline">GitHub ↗</a>
            <a href="https://linkedin.com/in/alexander-crowe-dev/" target="_blank" class="btn btn-outline">LinkedIn ↗</a>
          </div>
        </div>

      </div>
    </section>
  </div>
</template>

<script setup>
useHead({ title: 'About | Alexander Crowe' })
</script>

<style scoped>
.page-hero {
  padding: 4rem 0 2rem;
  border-bottom: 1px solid var(--bg-border);
  background: var(--bg-surface);
}

.about-layout {
  display: grid;
  grid-template-columns: 1fr 360px;
  gap: 4rem;
  align-items: start;
}

.about-story p {
  color: var(--text-secondary);
  font-size: 0.95rem;
  margin-bottom: 1rem;
  line-height: 1.8;
}

.about-story strong {
  color: var(--text-primary);
}

/* Timeline */
.timeline {
  margin-top: 3rem;
  position: relative;
  padding-left: 1.5rem;
}

.timeline::before {
  content: '';
  position: absolute;
  left: 0;
  top: 0;
  bottom: 0;
  width: 1px;
  background: linear-gradient(to bottom, var(--accent-primary), transparent);
}

.tl-item {
  position: relative;
  padding-left: 1.5rem;
  padding-bottom: 2rem;
}

.tl-item::before {
  content: '';
  position: absolute;
  left: -1.5rem;
  top: 6px;
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: var(--bg-border);
  border: 2px solid var(--accent-deep);
}

.tl-item--current::before {
  background: var(--accent-primary);
  border-color: var(--accent-primary);
  box-shadow: var(--glow-primary);
}

.tl-date {
  font-family: 'JetBrains Mono', monospace;
  font-size: 0.72rem;
  color: var(--accent-primary);
  letter-spacing: 0.08em;
  display: block;
  margin-bottom: 0.3rem;
}

.tl-content strong {
  display: block;
  font-family: 'Rajdhani', sans-serif;
  font-size: 1.05rem;
  font-weight: 600;
  color: var(--text-primary);
  margin-bottom: 0.25rem;
}

.tl-content p {
  font-size: 0.85rem;
  margin-bottom: 0;
  color: var(--text-muted);
}

/* Skills sidebar */
.about-skills {
  background: var(--bg-surface);
  border: 1px solid var(--bg-border);
  border-radius: var(--radius-lg);
  padding: 1.75rem;
  position: sticky;
  top: 84px;
}

.skills-heading {
  font-size: 1.1rem;
  margin-bottom: 1rem;
}

.skill-group {
  margin-bottom: 1.25rem;
}

.skill-group-label {
  font-family: 'JetBrains Mono', monospace;
  font-size: 0.7rem;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  color: var(--text-muted);
  margin-bottom: 0.6rem;
}

.skill-chips {
  display: flex;
  flex-wrap: wrap;
  gap: 0.4rem;
}

.values-list {
  list-style: none;
  display: flex;
  flex-direction: column;
  gap: 0.6rem;
  margin-top: 0.5rem;
}

.values-list li {
  font-size: 0.88rem;
  color: var(--text-secondary);
  padding-left: 1.2rem;
  position: relative;
}

.values-list li::before {
  content: '→';
  position: absolute;
  left: 0;
  color: var(--accent-primary);
  font-size: 0.75rem;
}

.about-links {
  margin-top: 2rem;
  display: flex;
  gap: 0.75rem;
  flex-wrap: wrap;
}

.about-links .btn {
  font-size: 0.85rem;
  padding: 0.45rem 1rem;
}

/* Responsive */
@media (max-width: 900px) {
  .about-layout {
    grid-template-columns: 1fr;
  }

  .about-skills {
    position: static;
  }
}
</style>
