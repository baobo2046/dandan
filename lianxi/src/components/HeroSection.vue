<template>
  <section class="hero">
    <img class="hero-image" src="/assets/portfolio-workspace.png" alt="设计师工作台与界面草图" />
    <div class="hero-shade"></div>
    <div class="hero-content">
      <p class="eyebrow">Portfolio 2026</p>
      <h1>林亦辰<br />数字产品设计师</h1>
      <p class="intro">
        将品牌叙事、交互设计与前端实现放在同一张桌面上，打造清晰、有质感、可落地的产品体验。
      </p>
      <div class="hero-actions">
        <a href="#projects" class="btn primary">查看作品</a>
        <a href="#contact" class="btn secondary">预约沟通</a>
      </div>
    </div>
    <dl class="hero-stats">
      <div>
        <dt>28+</dt>
        <dd>上线项目</dd>
      </div>
      <div>
        <dt>6 年</dt>
        <dd>设计与开发经验</dd>
      </div>
      <div>
        <dt>4.9/5</dt>
        <dd>客户满意度</dd>
      </div>
    </dl>
  </section>
</template>

<style scoped>
.hero {
  position: relative;
  min-height: 92vh;
  display: flex;
  align-items: center;
  overflow: hidden;
  padding: 8rem 1.5rem 6rem;
  background: #17201d;
}

.hero-image,
.hero-shade {
  position: absolute;
  inset: 0;
}

.hero-image {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.hero-shade {
  background:
    linear-gradient(90deg, rgba(23, 32, 29, 0.9) 0%, rgba(23, 32, 29, 0.66) 38%, rgba(23, 32, 29, 0.22) 100%),
    linear-gradient(0deg, rgba(23, 32, 29, 0.56), rgba(23, 32, 29, 0.08));
}

.hero-content {
  position: relative;
  z-index: 1;
  max-width: 1200px;
  width: 100%;
  margin: 0 auto;
  color: var(--white);
}

.eyebrow {
  display: inline-flex;
  padding: 0.4rem 0.75rem;
  margin-bottom: 1.4rem;
  border: 1px solid rgba(255, 255, 255, 0.35);
  color: #f3d88b;
  font-size: 0.82rem;
  font-weight: 800;
  text-transform: uppercase;
}

h1 {
  max-width: 760px;
  font-size: clamp(3.2rem, 8vw, 6.8rem);
  line-height: 0.96;
  letter-spacing: 0;
}

.intro {
  max-width: 620px;
  margin: 1.5rem 0 2rem;
  color: rgba(255, 255, 255, 0.84);
  font-size: clamp(1rem, 2vw, 1.2rem);
  line-height: 1.8;
}

.hero-actions {
  display: flex;
  flex-wrap: wrap;
  gap: 0.8rem;
}

.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  min-height: 48px;
  padding: 0.8rem 1.2rem;
  border-radius: 8px;
  font-weight: 800;
  text-decoration: none;
  transition: transform 0.25s ease, background 0.25s ease;
}

.btn:hover {
  transform: translateY(-2px);
}

.primary {
  background: var(--yellow);
  color: #17201d;
}

.secondary {
  background: rgba(255, 255, 255, 0.12);
  color: var(--white);
  border: 1px solid rgba(255, 255, 255, 0.32);
}

.hero-stats {
  position: absolute;
  z-index: 2;
  right: 1.5rem;
  bottom: 1.5rem;
  display: grid;
  grid-template-columns: repeat(3, minmax(110px, 1fr));
  gap: 1px;
  max-width: 560px;
  background: rgba(255, 255, 255, 0.24);
}

.hero-stats div {
  padding: 1rem;
  background: rgba(247, 245, 238, 0.9);
  backdrop-filter: blur(16px);
}

dt {
  font-size: 1.45rem;
  font-weight: 900;
  color: var(--ink);
}

dd {
  margin: 0.1rem 0 0;
  color: var(--muted);
  font-size: 0.86rem;
}

@media (max-width: 780px) {
  .hero {
    min-height: 88vh;
    padding: 7rem 1rem 8.5rem;
  }

  .hero-shade {
    background: linear-gradient(90deg, rgba(23, 32, 29, 0.94), rgba(23, 32, 29, 0.56));
  }

  h1 {
    font-size: 2.82rem;
  }

  .hero-stats {
    left: 1rem;
    right: 1rem;
    grid-template-columns: repeat(3, 1fr);
  }

  .hero-stats div {
    padding: 0.8rem;
  }

  dt {
    font-size: 1.05rem;
  }

  dd {
    font-size: 0.74rem;
  }
}
</style>
