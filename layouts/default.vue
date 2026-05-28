<template>
  <div class="site-wrapper">
    <header class="site-header">
      <div class="container header-inner">
        <!-- Logo / name -->
        <NuxtLink to="/" class="header-logo">
          <span class="logo-bracket">&lt;</span>
          AC
          <span class="logo-bracket">/&gt;</span>
        </NuxtLink>

        <!-- Nav links -->
        <nav class="header-nav">
          <NuxtLink to="/" class="nav-link" active-class="nav-link--active" exact>Home</NuxtLink>
          <NuxtLink to="/projects" class="nav-link" active-class="nav-link--active">Projects</NuxtLink>
          <NuxtLink to="/about" class="nav-link" active-class="nav-link--active">About</NuxtLink>
          <NuxtLink to="/contact" class="nav-link btn btn-outline nav-cta" active-class="nav-link--active">Contact</NuxtLink>
        </nav>

        <!-- Mobile hamburger -->
        <button class="hamburger" :class="{ open: mobileOpen }" @click="mobileOpen = !mobileOpen" aria-label="Toggle menu">
          <span></span><span></span><span></span>
        </button>
      </div>

      <!-- Mobile dropdown -->
      <nav class="mobile-nav" :class="{ open: mobileOpen }" @click="mobileOpen = false">
        <NuxtLink to="/" class="nav-link" active-class="nav-link--active" exact>Home</NuxtLink>
        <NuxtLink to="/projects" class="nav-link" active-class="nav-link--active">Projects</NuxtLink>
        <NuxtLink to="/about" class="nav-link" active-class="nav-link--active">About</NuxtLink>
        <NuxtLink to="/contact" class="nav-link" active-class="nav-link--active">Contact</NuxtLink>
      </nav>
    </header>

    <main class="site-main">
      <slot />
    </main>

    <footer class="site-footer">
      <div class="container footer-inner">
        <span class="footer-name">Alexander Crowe</span>
        <div class="footer-links">
          <a href="mailto:alexcwolf5@gmail.com" target="_blank">Email</a>
          <a href="https://linkedin.com/in/alexander-crowe-dev/" target="_blank">LinkedIn</a>
          <a href="https://github.com/ACwolf55" target="_blank">GitHub</a>
        </div>
        <span class="footer-credit">Built with Nuxt 3 · Deployed on Vercel</span>
      </div>
    </footer>
  </div>
</template>

<script setup>
const mobileOpen = ref(false)
</script>

<style scoped>
/* ---- Header ---- */
.site-header {
  position: sticky;
  top: 0;
  z-index: 100;
  background: rgba(13, 14, 20, 0.88);
  backdrop-filter: blur(12px);
  -webkit-backdrop-filter: blur(12px);
  border-bottom: 1px solid var(--bg-border);
}

.header-inner {
  display: flex;
  align-items: center;
  justify-content: space-between;
  height: 64px;
}

.header-logo {
  font-family: 'Rajdhani', sans-serif;
  font-size: 1.4rem;
  font-weight: 700;
  color: var(--text-primary);
  letter-spacing: 0.05em;
  text-decoration: none;
  transition: color var(--transition);
}

.header-logo:hover {
  color: var(--accent-primary);
}

.logo-bracket {
  color: var(--accent-primary);
}

.header-nav {
  display: flex;
  align-items: center;
  gap: 2rem;
}

.nav-link {
  font-family: 'Rajdhani', sans-serif;
  font-size: 1rem;
  font-weight: 600;
  letter-spacing: 0.06em;
  text-transform: uppercase;
  color: var(--text-secondary);
  text-decoration: none;
  transition: color var(--transition);
  position: relative;
}

.nav-link::after {
  content: '';
  position: absolute;
  bottom: -4px;
  left: 0;
  width: 0;
  height: 2px;
  background: var(--gradient-accent);
  border-radius: 1px;
  transition: width var(--transition);
}

.nav-link:hover,
.nav-link--active {
  color: var(--text-primary);
}

.nav-link:hover::after,
.nav-link--active::after {
  width: 100%;
}

/* The contact button overrides the underline style */
.nav-cta.nav-link::after {
  display: none;
}

.nav-cta {
  padding: 0.45rem 1.1rem;
  font-size: 0.9rem;
}

/* ---- Hamburger ---- */
.hamburger {
  display: none;
  flex-direction: column;
  gap: 5px;
  background: none;
  border: none;
  cursor: pointer;
  padding: 4px;
}

.hamburger span {
  display: block;
  width: 24px;
  height: 2px;
  background: var(--text-secondary);
  border-radius: 2px;
  transition: all 0.2s ease;
}

.hamburger.open span:nth-child(1) { transform: translateY(7px) rotate(45deg); }
.hamburger.open span:nth-child(2) { opacity: 0; }
.hamburger.open span:nth-child(3) { transform: translateY(-7px) rotate(-45deg); }

/* ---- Mobile nav ---- */
.mobile-nav {
  display: none;
  flex-direction: column;
  gap: 0;
  background: var(--bg-surface);
  border-top: 1px solid var(--bg-border);
  overflow: hidden;
  max-height: 0;
  transition: max-height 0.3s ease;
}

.mobile-nav.open {
  max-height: 300px;
}

.mobile-nav .nav-link {
  padding: 1rem 1.5rem;
  border-bottom: 1px solid var(--bg-border);
}

.mobile-nav .nav-link::after {
  display: none;
}

/* ---- Main ---- */
.site-main {
  min-height: calc(100vh - 64px - 80px);
}

/* ---- Footer ---- */
.site-footer {
  border-top: 1px solid var(--bg-border);
  padding: 1.5rem 0;
  background: var(--bg-surface);
}

.footer-inner {
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 1rem;
}

.footer-name {
  font-family: 'Rajdhani', sans-serif;
  font-weight: 600;
  color: var(--text-secondary);
  font-size: 0.9rem;
}

.footer-links {
  display: flex;
  gap: 1.5rem;
}

.footer-links a {
  font-size: 0.85rem;
  color: var(--text-muted);
  transition: color var(--transition);
}

.footer-links a:hover {
  color: var(--accent-primary);
}

.footer-credit {
  font-family: 'JetBrains Mono', monospace;
  font-size: 0.7rem;
  color: var(--text-muted);
}

/* ---- Responsive ---- */
@media (max-width: 700px) {
  .header-nav { display: none; }
  .hamburger { display: flex; }
  .mobile-nav { display: flex; }

  .footer-inner {
    flex-direction: column;
    text-align: center;
  }
}
</style>
