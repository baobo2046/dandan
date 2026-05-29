<script setup>
import HeroSection from './components/HeroSection.vue'
import AboutSection from './components/AboutSection.vue'
import ProjectsSection from './components/ProjectsSection.vue'
import SkillsSection from './components/SkillsSection.vue'
import ContactSection from './components/ContactSection.vue'
</script>

<template>
  <div class="app">
    <nav>
      <div class="nav-content">
        <a href="#" class="logo">Lin Studio</a>
        <ul class="nav-links">
          <li><a href="#about">关于</a></li>
          <li><a href="#projects">作品</a></li>
          <li><a href="#skills">技能</a></li>
          <li><a href="#contact">联系</a></li>
        </ul>
      </div>
    </nav>

    <main>
      <HeroSection />
      <AboutSection />
      <ProjectsSection />
      <SkillsSection />
      <ContactSection />
    </main>

    <footer>
      <p>© 2026 Lin Studio. Portfolio designed for focused creative work.</p>
    </footer>
  </div>
</template>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

:root {
  --ink: #17201d;
  --muted: #62706a;
  --paper: #f7f5ee;
  --white: #ffffff;
  --teal: #0f766e;
  --coral: #da5f49;
  --yellow: #e7b84d;
  --graphite: #2c3130;
  --line: rgba(23, 32, 29, 0.12);
  --shadow: 0 18px 50px rgba(23, 32, 29, 0.12);
}

html {
  scroll-behavior: smooth;
}

body {
  font-family: Inter, ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
  line-height: 1.6;
  color: var(--ink);
  background: var(--paper);
}

.app {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

nav {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  z-index: 1000;
  padding: 1rem 1.25rem;
}

.nav-content {
  max-width: 1200px;
  margin: 0 auto;
  min-height: 56px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0 1rem;
  border: 1px solid rgba(255, 255, 255, 0.55);
  background: rgba(247, 245, 238, 0.82);
  backdrop-filter: blur(18px);
  box-shadow: 0 12px 32px rgba(23, 32, 29, 0.08);
}

.logo {
  display: inline-flex;
  align-items: center;
  min-height: 44px;
  font-size: 1rem;
  font-weight: 800;
  color: var(--ink);
  text-decoration: none;
  letter-spacing: 0;
}

.nav-links {
  display: flex;
  gap: 1.5rem;
  list-style: none;
}

.nav-links a {
  display: inline-flex;
  align-items: center;
  min-height: 44px;
  color: var(--muted);
  text-decoration: none;
  font-weight: 500;
  font-size: 0.93rem;
  transition: color 0.3s ease;
}

.nav-links a:hover {
  color: var(--teal);
}

main {
  flex: 1;
}

section {
  padding: 6.5rem 1.5rem;
}

.section-title {
  font-size: clamp(2rem, 4vw, 3.25rem);
  font-weight: 700;
  line-height: 1.05;
  margin-bottom: 1rem;
  color: var(--ink);
}

.section-kicker {
  color: var(--coral);
  font-size: 0.82rem;
  font-weight: 800;
  text-transform: uppercase;
  margin-bottom: 0.75rem;
}

.section-lede {
  max-width: 680px;
  color: var(--muted);
  font-size: 1.06rem;
  line-height: 1.8;
}

footer {
  text-align: center;
  padding: 2rem 1rem;
  color: var(--muted);
  font-size: 0.875rem;
  border-top: 1px solid var(--line);
}

@media (max-width: 768px) {
  nav {
    padding: 0.75rem;
  }

  .nav-content {
    padding: 0 0.8rem;
  }

  .nav-links {
    gap: 0.8rem;
  }

  .nav-links a {
    font-size: 0.84rem;
  }

  section {
    padding: 4.5rem 1rem;
  }
}
</style>
