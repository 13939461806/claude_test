<template>
  <section id="tech" class="tech-section">
    <div class="container">
      <div class="section-header">
        <h2 class="section-title">设备技术</h2>
        <p class="section-subtitle">国际先进设备 · 精准诊断 · 高效治疗</p>
      </div>

      <div class="tech-showcase">
        <div class="tech-main">
          <div class="tech-image" :style="{ background: currentTech.gradient }">
            <div class="device-icon">{{ currentTech.icon }}</div>
          </div>
          <div class="tech-info">
            <h3 class="tech-name">{{ currentTech.name }}</h3>
            <p class="tech-description">{{ currentTech.description }}</p>
            <ul class="tech-features">
              <li v-for="feature in currentTech.features" :key="feature">
                {{ feature }}
              </li>
            </ul>
          </div>
        </div>

        <div class="tech-selector">
          <button
            v-for="tech in technologies"
            :key="tech.id"
            class="tech-tab"
            :class="{ active: currentTech.id === tech.id }"
            @click="selectTech(tech.id)"
          >
            {{ tech.name }}
          </button>
        </div>
      </div>

      <div class="advantages-grid">
        <div v-for="advantage in advantages" :key="advantage.id" class="advantage-card">
          <div class="advantage-icon">{{ advantage.icon }}</div>
          <h4 class="advantage-title">{{ advantage.title }}</h4>
          <p class="advantage-text">{{ advantage.text }}</p>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref, computed } from 'vue'

const technologies = ref([
  {
    id: 1,
    name: '3.0T 核磁共振',
    icon: '🏥',
    gradient: 'linear-gradient(135deg, #667eea 0%, #764ba2 100%)',
    description: '美国GE公司最新一代3.0T磁共振设备，扫描速度更快，图像更清晰，为精准诊断提供强有力支持。',
    features: [
      '全身各部位高清成像',
      '扫描时间缩短50%',
      '噪音降低30%',
      '支持功能成像技术'
    ]
  },
  {
    id: 2,
    name: '全数字CT机',
    icon: '🖥️',
    gradient: 'linear-gradient(135deg, #f093fb 0%, #f5576c 100%)',
    description: '西门子SOMATOM Force双源CT，实现0.25秒超高速扫描，微小结节也能清晰呈现。',
    features: [
      '双源双能量成像',
      '最低剂量扫描',
      '心脏成像无创',
      '三维重建精准'
    ]
  },
  {
    id: 3,
    name: '进口超声设备',
    icon: '📡',
    gradient: 'linear-gradient(135deg, #4facfe 0%, #00f2fe 100%)',
    description: 'Philips EPIQ7高端彩色多普勒超声系统，搭载最先进的超声成像技术。',
    features: [
      '单晶探头技术',
      '三维四维彩超',
      '弹性成像功能',
      '介入引导精准'
    ]
  },
  {
    id: 4,
    name: '电子胃镜肠镜',
    icon: '🔬',
    gradient: 'linear-gradient(135deg, #43e97b 0%, #38f9d7 100%)',
    description: '奥林巴斯CV-290电子胃肠镜系统，超高清画质，配合无痛技术，让检查更轻松。',
    features: [
      'NBI(窄带成像)技术',
      ' magnification 放大功能',
      '早癌识别率提升',
      '治疗一体化'
    ]
  }
])

const currentTechId = ref(1)

const currentTech = computed(() => {
  return technologies.value.find(t => t.id === currentTechId.value) || technologies.value[0]
})

const selectTech = (id) => {
  currentTechId.value = id
}

const advantages = ref([
  {
    id: 1,
    icon: '⚡',
    title: '快速诊断',
    text: '设备响应迅速，检查时间大幅缩短，减少患者等待'
  },
  {
    id: 2,
    icon: '🎯',
    title: '精准结果',
    text: '国际顶级品牌，图像质量卓越，为诊断提供可靠依据'
  },
  {
    id: 3,
    icon: '🔒',
    title: '安全保障',
    text: '符合国际安全标准，辐射剂量最低化，保护患者健康'
  },
  {
    id: 4,
    icon: '🌟',
    title: '舒适体验',
    text: '人性化设计，噪音低、环境舒适，减轻患者紧张情绪'
  }
])
</script>

<style scoped>
.tech-section {
  padding: 6rem 0;
  background: var(--bg-light);
}

.tech-showcase {
  background: white;
  border-radius: var(--radius);
  padding: 3rem;
  margin-bottom: 4rem;
  box-shadow: var(--shadow);
}

.tech-main {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 3rem;
  margin-bottom: 2rem;
}

.tech-image {
  height: 300px;
  border-radius: var(--radius);
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.5s ease;
}

.device-icon {
  font-size: 8rem;
  filter: drop-shadow(0 8px 16px rgba(0, 0, 0, 0.2));
}

.tech-info {
  display: flex;
  flex-direction: column;
  justify-content: center;
}

.tech-name {
  font-size: 2rem;
  color: var(--text-color);
  margin-bottom: 1rem;
}

.tech-description {
  color: var(--text-light);
  line-height: 1.8;
  margin-bottom: 1.5rem;
  font-size: 1.1rem;
}

.tech-features {
  list-style: none;
}

.tech-features li {
  padding: 0.5rem 0;
  padding-left: 2rem;
  position: relative;
  color: var(--text-light);
}

.tech-features li::before {
  content: '✓';
  position: absolute;
  left: 0;
  color: var(--secondary-color);
  font-weight: bold;
}

.tech-selector {
  display: flex;
  justify-content: center;
  gap: 1rem;
  flex-wrap: wrap;
}

.tech-tab {
  padding: 0.8rem 1.5rem;
  background: var(--bg-light);
  border: 2px solid transparent;
  border-radius: var(--radius);
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s;
  color: var(--text-color);
}

.tech-tab:hover {
  border-color: var(--primary-color);
  color: var(--primary-color);
}

.tech-tab.active {
  background: var(--primary-color);
  color: white;
}

.advantages-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 2rem;
}

.advantage-card {
  background: white;
  padding: 2rem;
  border-radius: var(--radius);
  text-align: center;
  box-shadow: var(--shadow);
  transition: transform 0.3s;
}

.advantage-card:hover {
  transform: translateY(-5px);
}

.advantage-icon {
  font-size: 3rem;
  margin-bottom: 1rem;
}

.advantage-title {
  font-size: 1.3rem;
  color: var(--text-color);
  margin-bottom: 0.8rem;
}

.advantage-text {
  color: var(--text-light);
  line-height: 1.7;
}

@media (max-width: 768px) {
  .tech-section {
    padding: 4rem 0;
  }

  .tech-main {
    grid-template-columns: 1fr;
    gap: 2rem;
  }

  .tech-image {
    height: 200px;
  }

  .device-icon {
    font-size: 5rem;
  }

  .tech-showcase {
    padding: 2rem;
    margin: 0 1rem 2rem;
  }

  .tech-name {
    font-size: 1.5rem;
  }

  .section-title {
    font-size: 2rem;
  }

  .tech-selector {
    gap: 0.5rem;
  }

  .tech-tab {
    padding: 0.6rem 1rem;
    font-size: 0.9rem;
  }
}
</style>
