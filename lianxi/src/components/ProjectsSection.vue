<script setup>
const projects = [
  {
    title: 'Flowdesk 运营中台',
    meta: 'SaaS / 产品设计 / 前端原型',
    description: '重构订单、审批与数据看板路径，把高频操作压缩到两步内完成。',
    result: '任务完成效率提升 37%',
    accent: '#0f766e'
  },
  {
    title: 'Mori 品牌电商',
    meta: '品牌官网 / 响应式商城',
    description: '建立柔和但高转化的产品展示系统，覆盖首屏、详情页与会员活动页。',
    result: '移动端转化率提升 22%',
    accent: '#da5f49'
  },
  {
    title: 'Northline 数据驾驶舱',
    meta: '数据可视化 / Design System',
    description: '为业务团队设计指标地图、异常提醒与多角色视图，减少跨表比对成本。',
    result: '周报制作时间减少 48%',
    accent: '#e7b84d'
  }
]
</script>

<template>
  <section id="projects" class="projects">
    <div class="projects-head">
      <div>
        <p class="section-kicker">Selected Work</p>
        <h2 class="section-title">精选案例</h2>
      </div>
      <p class="section-lede">
        每个案例都从真实业务问题出发，覆盖调研、信息架构、视觉系统、交互细节与可运行原型。
      </p>
    </div>
    <div class="projects-grid">
      <article v-for="project in projects" :key="project.title" class="project-card">
        <div class="project-visual" :style="{ '--accent': project.accent }">
          <div class="visual-toolbar">
            <span></span>
            <span></span>
            <span></span>
          </div>
          <div class="visual-layout">
            <div class="visual-sidebar"></div>
            <div class="visual-main">
              <i></i>
              <i></i>
              <i></i>
            </div>
          </div>
        </div>
        <div class="project-content">
          <p>{{ project.meta }}</p>
          <h3>{{ project.title }}</h3>
          <span>{{ project.result }}</span>
          <p class="desc">{{ project.description }}</p>
        </div>
      </article>
    </div>
  </section>
</template>

<style scoped>
.projects {
  background: var(--white);
}

.projects-head {
  max-width: 1200px;
  margin: 0 auto 3rem;
  display: flex;
  justify-content: space-between;
  gap: 2rem;
  align-items: end;
}

.projects-grid {
  max-width: 1200px;
  margin: 0 auto;
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 1.25rem;
}

.project-card {
  border: 1px solid var(--line);
  border-radius: 8px;
  background: var(--white);
  overflow: hidden;
  transition: transform 0.28s ease, box-shadow 0.28s ease;
}

.project-card:hover {
  transform: translateY(-6px);
  box-shadow: var(--shadow);
}

.project-visual {
  height: 230px;
  padding: 1rem;
  background:
    linear-gradient(135deg, color-mix(in srgb, var(--accent) 28%, white), #f7f5ee 62%),
    var(--accent);
}

.visual-toolbar {
  display: flex;
  gap: 0.36rem;
  margin-bottom: 1rem;
}

.visual-toolbar span {
  width: 10px;
  height: 10px;
  border-radius: 50%;
  background: rgba(23, 32, 29, 0.34);
}

.visual-layout {
  height: 164px;
  display: grid;
  grid-template-columns: 76px 1fr;
  gap: 0.7rem;
}

.visual-sidebar,
.visual-main {
  border: 1px solid rgba(23, 32, 29, 0.16);
  background: rgba(255, 255, 255, 0.58);
  backdrop-filter: blur(8px);
}

.visual-main {
  display: grid;
  gap: 0.65rem;
  padding: 0.75rem;
}

.visual-main i {
  display: block;
  background: var(--accent);
  opacity: 0.72;
}

.visual-main i:nth-child(2) {
  width: 74%;
  background: var(--graphite);
}

.visual-main i:nth-child(3) {
  width: 48%;
  background: var(--yellow);
}

.project-content {
  padding: 1.35rem;
}

.project-content p:first-child {
  color: var(--coral);
  font-size: 0.78rem;
  font-weight: 800;
  margin-bottom: 0.45rem;
}

h3 {
  color: var(--ink);
  font-size: 1.25rem;
  line-height: 1.3;
}

.project-content span {
  display: block;
  margin: 0.7rem 0;
  color: var(--teal);
  font-weight: 850;
}

.desc {
  color: var(--muted);
  line-height: 1.7;
}

@media (max-width: 980px) {
  .projects-grid {
    grid-template-columns: 1fr;
  }

  .projects-head {
    display: block;
  }
}
</style>
