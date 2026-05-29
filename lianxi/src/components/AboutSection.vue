<script setup>
const highlights = [
  '从 0 到 1 梳理产品信息架构与核心路径',
  '把视觉语言沉淀为可复用的组件与规范',
  '用 Vue / React 快速搭建可验证的高保真原型'
]
</script>

<template>
  <section id="about" class="about">
    <div class="about-grid">
      <div>
        <p class="section-kicker">About</p>
        <h2 class="section-title">专注让复杂产品变得清楚、可信、好用。</h2>
      </div>
      <div class="about-copy">
        <p>
          我是一名兼具产品设计与前端实现能力的创作者，服务过 SaaS、内容平台、品牌官网与数据产品。
          我的工作方式偏向研究驱动：先厘清业务目标与用户任务，再把界面、动效和代码组织成稳定的体验系统。
        </p>
        <ul>
          <li v-for="item in highlights" :key="item">{{ item }}</li>
        </ul>
      </div>
    </div>
  </section>
</template>

<style scoped>
.about {
  background: var(--paper);
}

.about-grid {
  max-width: 1200px;
  margin: 0 auto;
  display: grid;
  grid-template-columns: minmax(260px, 0.9fr) minmax(300px, 1fr);
  gap: 4rem;
  align-items: start;
}

.about-copy {
  padding-top: 0.4rem;
  color: var(--muted);
  font-size: 1.08rem;
  line-height: 1.9;
}

ul {
  display: grid;
  gap: 0.9rem;
  margin-top: 2rem;
  list-style: none;
}

li {
  position: relative;
  padding-left: 1.6rem;
  color: var(--ink);
  font-weight: 650;
}

li::before {
  content: "";
  position: absolute;
  left: 0;
  top: 0.72rem;
  width: 9px;
  height: 9px;
  background: var(--coral);
}

@media (max-width: 820px) {
  .about-grid {
    grid-template-columns: 1fr;
    gap: 1.5rem;
  }
}
</style>
