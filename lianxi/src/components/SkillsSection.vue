<script setup>
const services = [
  { title: '产品策略', text: '用户旅程、竞品分析、需求优先级、信息架构' },
  { title: '界面设计', text: '设计系统、响应式布局、组件规范、动效表达' },
  { title: '前端实现', text: 'Vue、React、原型工程、交互状态与性能优化' }
]

const timeline = [
  { year: '2026', title: '自由设计顾问', text: '为早期产品团队提供从定位到落地页面的一体化设计支持。' },
  { year: '2023', title: '高级产品设计师', text: '主导 B 端产品设计系统升级，并推动跨团队组件规范。' },
  { year: '2020', title: '前端设计师', text: '负责品牌官网、活动页与交互原型开发。' }
]
</script>

<template>
  <section id="skills" class="skills">
    <div class="skills-wrap">
      <div class="skills-intro">
        <p class="section-kicker">Capability</p>
        <h2 class="section-title">把想法推进到上线所需的关键能力。</h2>
        <p class="section-lede">
          我习惯同时考虑业务、体验和工程约束，所以交付物不止是好看的界面，也包括可执行的设计系统与可验证的原型。
        </p>
      </div>
      <div class="service-list">
        <article v-for="service in services" :key="service.title">
          <h3>{{ service.title }}</h3>
          <p>{{ service.text }}</p>
        </article>
      </div>
      <div class="timeline">
        <div v-for="item in timeline" :key="item.year" class="timeline-item">
          <time>{{ item.year }}</time>
          <div>
            <h3>{{ item.title }}</h3>
            <p>{{ item.text }}</p>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.skills {
  background: var(--paper);
}

.skills-wrap {
  max-width: 1200px;
  margin: 0 auto;
  display: grid;
  grid-template-columns: minmax(300px, 0.9fr) minmax(320px, 1.1fr);
  gap: 3rem;
}

.skills-intro {
  align-self: start;
}

.service-list {
  display: grid;
  gap: 0.8rem;
}

article,
.timeline {
  border: 1px solid var(--line);
  border-radius: 8px;
  background: rgba(255, 255, 255, 0.62);
}

article {
  padding: 1.3rem;
}

h3 {
  color: var(--ink);
  margin-bottom: 0.35rem;
  font-size: 1.08rem;
}

article p,
.timeline p {
  color: var(--muted);
  line-height: 1.7;
}

.timeline {
  grid-column: 1 / -1;
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  overflow: hidden;
}

.timeline-item {
  display: grid;
  grid-template-columns: 72px 1fr;
  gap: 1rem;
  padding: 1.25rem;
  border-right: 1px solid var(--line);
}

.timeline-item:last-child {
  border-right: none;
}

time {
  color: var(--teal);
  font-weight: 900;
}

@media (max-width: 920px) {
  .skills-wrap,
  .timeline {
    grid-template-columns: 1fr;
  }

  .timeline-item {
    border-right: none;
    border-bottom: 1px solid var(--line);
  }

  .timeline-item:last-child {
    border-bottom: none;
  }
}
</style>
