<script setup>
import { ref } from 'vue'

const form = ref({ name: '', email: '', brief: '' })
const sent = ref(false)

const submit = () => {
  sent.value = true
  form.value = { name: '', email: '', brief: '' }
  setTimeout(() => {
    sent.value = false
  }, 2600)
}
</script>

<template>
  <section id="contact" class="contact">
    <div class="contact-wrap">
      <div>
        <p class="section-kicker">Contact</p>
        <h2 class="section-title">有产品想法，或者想重做一个页面？</h2>
        <p class="section-lede">
          发来你的目标、时间线和当前阶段。我会用清晰的方案、节奏和产出清单回复你。
        </p>
        <div class="contact-links">
          <a href="mailto:hello@example.com">hello@example.com</a>
          <a href="#">GitHub</a>
          <a href="#">Behance</a>
        </div>
      </div>
      <form @submit.prevent="submit">
        <div v-if="sent" class="sent">已收到，我会尽快回复。</div>
        <template v-else>
          <label>
            姓名
            <input v-model="form.name" type="text" placeholder="你的姓名" required />
          </label>
          <label>
            邮箱
            <input v-model="form.email" type="email" placeholder="your@email.com" required />
          </label>
          <label>
            项目简述
            <textarea v-model="form.brief" rows="5" placeholder="项目类型、目标、预算或时间线" required></textarea>
          </label>
          <button type="submit">发送</button>
        </template>
      </form>
    </div>
  </section>
</template>

<style scoped>
.contact {
  background: var(--graphite);
  color: var(--white);
}

.contact-wrap {
  max-width: 1200px;
  margin: 0 auto;
  display: grid;
  grid-template-columns: minmax(280px, 0.85fr) minmax(320px, 1fr);
  gap: 4rem;
  align-items: start;
}

.contact .section-title {
  color: var(--white);
}

.contact .section-lede {
  color: rgba(255, 255, 255, 0.72);
}

.contact-links {
  display: flex;
  flex-wrap: wrap;
  gap: 0.75rem;
  margin-top: 2rem;
}

.contact-links a {
  color: var(--white);
  text-decoration: none;
  border-bottom: 1px solid rgba(255, 255, 255, 0.45);
}

form {
  display: grid;
  gap: 1rem;
  padding: 1.25rem;
  border: 1px solid rgba(255, 255, 255, 0.16);
  border-radius: 8px;
  background: rgba(255, 255, 255, 0.07);
}

label {
  display: grid;
  gap: 0.45rem;
  color: rgba(255, 255, 255, 0.72);
  font-size: 0.9rem;
  font-weight: 700;
}

input,
textarea {
  width: 100%;
  border: 1px solid rgba(255, 255, 255, 0.18);
  border-radius: 8px;
  background: rgba(255, 255, 255, 0.1);
  color: var(--white);
  font: inherit;
  padding: 0.9rem 1rem;
}

textarea {
  resize: vertical;
  min-height: 130px;
}

input::placeholder,
textarea::placeholder {
  color: rgba(255, 255, 255, 0.42);
}

input:focus,
textarea:focus {
  outline: 2px solid var(--yellow);
  border-color: transparent;
}

button {
  min-height: 48px;
  border: none;
  border-radius: 8px;
  background: var(--yellow);
  color: var(--ink);
  font: inherit;
  font-weight: 900;
  cursor: pointer;
}

.sent {
  min-height: 300px;
  display: grid;
  place-items: center;
  color: var(--white);
  font-size: 1.2rem;
}

@media (max-width: 840px) {
  .contact-wrap {
    grid-template-columns: 1fr;
    gap: 2rem;
  }
}
</style>
