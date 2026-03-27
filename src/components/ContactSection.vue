<template>
  <section id="contact" class="contact-section">
    <div class="container">
      <div class="section-header">
        <h2 class="section-title">联系我们</h2>
        <p class="section-subtitle">便捷沟通 · 快速响应 · 贴心服务</p>
      </div>

      <div class="contact-grid">
        <div class="contact-info">
          <div class="info-card" v-for="item in contactItems" :key="item.id">
            <div class="info-icon">{{ item.icon }}</div>
            <div class="info-content">
              <h4>{{ item.title }}</h4>
              <p>{{ item.content }}</p>
            </div>
          </div>
        </div>

        <div class="contact-map">
          <div class="map-placeholder">
            <div class="map-icon">📍</div>
            <p>医院地理位置</p>
            <p class="map-address">北京市朝阳区健康路88号</p>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref } from 'vue'

const contactItems = ref([
  {
    id: 1,
    icon: '📞',
    title: '咨询电话',
    content: '400-888-9999（周一至周日 8:00-21:00）'
  },
  {
    id: 2,
    icon: '📧',
    title: '电子邮箱',
    content: 'service@aiixinmedical.com'
  },
  {
    id: 3,
    icon: '🏥',
    title: '医院地址',
    content: '北京市朝阳区健康路88号爱心医疗大厦'
  },
  {
    id: 4,
    icon: '🚇',
    title: '交通指南',
    content: '地铁10号线 健康站A出口 步行5分钟'
  }
])
</script>

<style scoped>
.contact-section {
  padding: 6rem 0;
  background: white;
}

.contact-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 3rem;
}

.contact-info {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

.info-card {
  display: flex;
  align-items: flex-start;
  gap: 1.5rem;
  padding: 1.5rem;
  background: var(--bg-light);
  border-radius: var(--radius);
  transition: transform 0.3s, box-shadow 0.3s;
}

.info-card:hover {
  transform: translateX(10px);
  box-shadow: var(--shadow);
}

.info-icon {
  font-size: 2.5rem;
  flex-shrink: 0;
}

.info-content h4 {
  font-size: 1.2rem;
  color: var(--text-color);
  margin-bottom: 0.5rem;
}

.info-content p {
  color: var(--text-light);
  line-height: 1.6;
}

.contact-map {
  display: flex;
  align-items: stretch;
}

.map-placeholder {
  width: 100%;
  height: 100%;
  min-height: 400px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  border-radius: var(--radius);
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  color: white;
  text-align: center;
}

.map-icon {
  font-size: 5rem;
  margin-bottom: 1rem;
}

.map-placeholder p {
  font-size: 1.3rem;
  margin-bottom: 0.5rem;
}

.map-address {
  font-size: 1rem;
  opacity: 0.9;
}

@media (max-width: 768px) {
  .contact-section {
    padding: 4rem 0;
  }

  .contact-grid {
    grid-template-columns: 1fr;
    gap: 2rem;
  }

  .map-placeholder {
    min-height: 250px;
  }

  .section-title {
    font-size: 2rem;
  }
}
</style>
