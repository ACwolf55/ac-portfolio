<template>
  <div class="contact-page">
    <section class="page-hero">
      <div class="container">
        <p class="section-label">// reach out</p>
        <h1>Contact</h1>
        <div class="accent-divider"></div>
        <p class="page-subtitle">
          I'm actively looking for full-stack developer roles. If something looks like a fit — or even close — say hi.
        </p>
      </div>
    </section>

    <section class="section">
      <div class="container contact-layout">

        <div class="contact-cards">
          <a href="mailto:alexcwolf5@gmail.com" class="contact-card card">
            <div class="contact-icon">&#9993;</div>
            <div>
              <h3>Email</h3>
              <p>alexcwolf5@gmail.com</p>
              <span class="contact-hint">Best way to reach me →</span>
            </div>
          </a>

          <a href="https://linkedin.com/in/alexander-crowe-dev/" target="_blank" class="contact-card card">
            <div class="contact-icon">&#128101;</div>
            <div>
              <h3>LinkedIn</h3>
              <p>alexander-crowe-dev</p>
              <span class="contact-hint">Profile + work history →</span>
            </div>
          </a>

          <a href="https://github.com/ACwolf55" target="_blank" class="contact-card card">
            <div class="contact-icon">&#60;/&#62;</div>
            <div>
              <h3>GitHub</h3>
              <p>ACwolf55</p>
              <span class="contact-hint">All the code →</span>
            </div>
          </a>
        </div>

        <div class="contact-note">
          <p class="section-label">// a note</p>
          <h2>Let's talk.</h2>
          <div class="accent-divider"></div>
          <p>
            I'm a full-stack developer who's been writing code seriously for 5+ years —
            React, TypeScript, Spring Boot, AWS. I care about shipping real things and
            I'm upfront about what I know and what I'm still learning.
          </p>
          <p style="margin-top: 1rem;">
            If you're building something interesting and want someone who's all-in,
            email me. I read every message.
          </p>
        </div>

      </div>
    </section>
  </div>
</template>

<script setup>
useHead({ title: 'Contact | Alexander Crowe' })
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

.contact-layout {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 4rem;
  align-items: start;
}

.contact-cards {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.contact-card {
  display: flex;
  align-items: center;
  gap: 1.25rem;
  text-decoration: none;
  cursor: pointer;
}

.contact-card h3 {
  font-size: 1.1rem;
  margin-bottom: 0.15rem;
}

.contact-card p {
  font-family: 'JetBrains Mono', monospace;
  font-size: 0.82rem;
  color: var(--accent-primary);
  margin-bottom: 0.25rem;
}

.contact-icon {
  font-size: 1.6rem;
  color: var(--accent-primary);
  flex-shrink: 0;
  width: 48px;
  text-align: center;
}

.contact-hint {
  font-size: 0.75rem;
  color: var(--text-muted);
  font-family: 'JetBrains Mono', monospace;
}

.contact-note p {
  color: var(--text-secondary);
  font-size: 0.95rem;
  line-height: 1.8;
}

@media (max-width: 768px) {
  .contact-layout {
    grid-template-columns: 1fr;
    gap: 2.5rem;
  }
}
</style>
