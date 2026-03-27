<template>
  <section id="services" class="services-section">
    <div class="container">
      <div class="section-header">
        <h2 class="section-title">科室介绍</h2>
        <p class="section-subtitle">专业团队 · 先进技术 · 贴心服务</p>
      </div>
      <div class="services-grid">
        <div
          v-for="service in services"
          :key="service.id"
          class="service-card"
        >
          <div class="card-icon" :style="{ background: service.color }">
            <span>{{ service.icon }}</span>
          </div>
          <h3 class="card-title">{{ service.title }}</h3>
          <p class="card-description">{{ service.description }}</p>
          <ul class="card-features">
            <li v-for="feature in service.features" :key="feature">
              {{ feature }}
            </li>
          </ul>
          <button class="card-button">了解详情</button>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref } from 'vue'

const services = ref([
  {
    id: 1,
    icon: '👁',
    title: '眼科中心',
    description: '提供全面的眼科诊疗服务，包括近视矫正、白内障手术、眼底病治疗等',
    color: 'linear-gradient(135deg, #667eea 0%, #764ba2 100%)',
    features: [
      '飞秒激光近视矫正',
      '白内障超声乳化术',
      '青光眼早期诊断',
      '儿童斜弱视治疗'
    ]
  },
  {
    id: 2,
    icon: '🦷',
    title: '口腔科',
    description: '专业牙科团队，提供牙齿矫正、种植、美学修复等全方位口腔服务',
    color: 'linear-gradient(135deg, #f093fb 0%, #f5576c 100%)',
    features: [
      '隐形矫正技术',
      '种植牙修复',
      '牙齿美学设计',
      '儿童齿科保健'
    ]
  },
  {
    id: 3,
    icon: '❤️',
    title: '心血管内科',
    description: '专注于心脏及血管疾病的诊断与治疗，配备先进的心脏检查设备',
    color: 'linear-gradient(135deg, #ff6b6b 0%, #ff4757 100%)',
    features: [
      '冠心病介入治疗',
      '心律失常射频消融',
      '心脏起搏器植入',
      '高血压规范管理'
    ]
  },
  {
    id: 4,
    icon: '🧠',
    title: '神经内科',
    description: '诊治各种神经系统疾病，拥有专业的脑卒中抢救绿色通道',
    color: 'linear-gradient(135deg, #4facfe 0%, #00f2fe 100%)',
    features: [
      '脑卒中溶栓治疗',
      '癫痫精准诊断',
      '帕金森病管理',
      '头痛眩晕专病门诊'
    ]
  },
  {
    id: 5,
    icon: '👶',
    title: '儿科',
    description: '为0-18岁儿童提供全方位医疗服务，打造温馨舒适的就诊环境',
    color: 'linear-gradient(135deg, #fa709a 0%, #fee140 100%)',
    features: [
      '新生儿疾病诊治',
      '儿童呼吸系统疾病',
      '生长发育评估',
      '儿童保健指导'
    ]
  },
  {
    id: 6,
    icon: '🏥',
    title: '普外科',
    description: '开展各类外科手术，微创技术成熟，术后恢复快',
    color: 'linear-gradient(135deg, #42e695 0%, #3bb2b8 100%)',
    features: [
      '腹腔镜微创手术',
      '甲状腺疾病治疗',
      '乳腺疾病诊治',
      '肛肠疾病手术'
    ]
  }
])
</script>

<style scoped>
.services-section {
  padding: 6rem 0;
  background: var(--bg-light);
}

.section-header {
  text-align: center;
  margin-bottom: 4rem;
}

.section-title {
  font-size: 2.5rem;
  color: var(--text-color);
  margin-bottom: 1rem;
}

.section-subtitle {
  font-size: 1.2rem;
  color: var(--text-light);
}

.services-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
  gap: 2rem;
}

.service-card {
  background: white;
  border-radius: var(--radius);
  padding: 2rem;
  box-shadow: var(--shadow);
  transition: transform 0.3s, box-shadow 0.3s;
  cursor: pointer;
}

.service-card:hover {
  transform: translateY(-8px);
  box-shadow: 0 8px 25px rgba(0, 0, 0, 0.15);
}

.card-icon {
  width: 70px;
  height: 70px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 2.5rem;
  margin-bottom: 1.5rem;
}

.card-title {
  font-size: 1.5rem;
  margin-bottom: 1rem;
  color: var(--text-color);
}

.card-description {
  color: var(--text-light);
  margin-bottom: 1.5rem;
  line-height: 1.8;
}

.card-features {
  list-style: none;
  margin-bottom: 1.5rem;
}

.card-features li {
  padding: 0.5rem 0;
  padding-left: 1.5rem;
  position: relative;
  color: var(--text-light);
}

.card-features li::before {
  content: '✓';
  position: absolute;
  left: 0;
  color: var(--secondary-color);
  font-weight: bold;
}

.card-button {
  width: 100%;
  padding: 0.8rem;
  background: var(--primary-color);
  color: white;
  border: none;
  border-radius: var(--radius);
  font-size: 1rem;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.3s;
}

.card-button:hover {
  background: var(--primary-dark);
}

@media (max-width: 768px) {
  .services-section {
    padding: 4rem 0;
  }

  .services-grid {
    grid-template-columns: 1fr;
    gap: 1.5rem;
    padding: 0 1rem;
  }

  .section-title {
    font-size: 2rem;
  }
}
</style>
