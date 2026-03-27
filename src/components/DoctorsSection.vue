<template>
  <section id="doctors" class="doctors-section">
    <div class="container">
      <div class="section-header">
        <h2 class="section-title">专家团队</h2>
        <p class="section-subtitle">资深专家 · 经验丰富 · 医德高尚</p>
      </div>
      <div class="doctors-grid">
        <div
          v-for="doctor in doctors"
          :key="doctor.id"
          class="doctor-card"
        >
          <div class="doctor-image">
            <div class="avatar-placeholder">{{ doctor.avatar }}</div>
          </div>
          <div class="doctor-info">
            <h3 class="doctor-name">{{ doctor.name }}</h3>
            <p class="doctor-title">{{ doctor.title }}</p>
            <p class="doctor-department">{{ doctor.department }}</p>
            <p class="doctor-bio">{{ doctor.bio }}</p>
            <div class="doctor-stats">
              <div class="stat">
                <span class="stat-num">{{ doctor.experience }}</span>
                <span class="stat-text">年经验</span>
              </div>
              <div class="stat">
                <span class="stat-num">{{ doctor.patients }}</span>
                <span class="stat-text">就诊人数</span>
              </div>
              <div class="stat">
                <span class="stat-num">{{ doctor.rating }}</span>
                <span class="stat-text">评分</span>
              </div>
            </div>
            <button class="book-button">预约挂号</button>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref } from 'vue'

const doctors = ref([
  {
    id: 1,
    name: '张医生',
    title: '主任医师 · 教授',
    department: '眼科中心',
    avatar: '👨‍⚕️',
    experience: 25,
    patients: 12000,
    rating: 4.9,
    bio: '北京协和医院眼科博士，擅长飞秒激光近视矫正、白内障超声乳化手术，完成手术超过5000例。'
  },
  {
    id: 2,
    name: '李医生',
    title: '副主任医师',
    department: '心血管内科',
    avatar: '👩‍⚕️',
    experience: 18,
    patients: 8500,
    rating: 4.8,
    bio: '复旦大学附属医院心血管硕士，专攻冠心病介入治疗和心律失常射频消融。'
  },
  {
    id: 3,
    name: '王医生',
    title: '主治医师',
    department: '口腔科',
    avatar: '👨‍⚕️',
    experience: 12,
    patients: 6000,
    rating: 4.9,
    bio: '华西口腔医学院种植专业，擅长各类种植修复和牙齿美学设计。'
  },
  {
    id: 4,
    name: '赵医生',
    title: '主任医师',
    department: '神经内科',
    avatar: '👩‍⚕️',
    experience: 22,
    patients: 9800,
    rating: 4.7,
    bio: '首都医科大学神经病学博士，脑卒中救治专家，绿色通道团队成员。'
  }
])
</script>

<style scoped>
.doctors-section {
  padding: 6rem 0;
  background: white;
}

.doctors-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 2.5rem;
}

.doctor-card {
  background: var(--bg-light);
  border-radius: var(--radius);
  overflow: hidden;
  box-shadow: var(--shadow);
  transition: transform 0.3s, box-shadow 0.3s;
}

.doctor-card:hover {
  transform: translateY(-8px);
  box-shadow: 0 12px 30px rgba(0, 0, 0, 0.15);
}

.doctor-image {
  height: 200px;
  background: linear-gradient(135deg, var(--primary-color), #764ba2);
  display: flex;
  align-items: center;
  justify-content: center;
}

.avatar-placeholder {
  width: 120px;
  height: 120px;
  background: white;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 4rem;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.2);
}

.doctor-info {
  padding: 1.5rem;
}

.doctor-name {
  font-size: 1.4rem;
  color: var(--text-color);
  margin-bottom: 0.5rem;
}

.doctor-title {
  color: var(--primary-color);
  font-weight: 600;
  margin-bottom: 0.3rem;
}

.doctor-department {
  color: var(--text-light);
  font-size: 0.9rem;
  margin-bottom: 1rem;
}

.doctor-bio {
  color: var(--text-light);
  font-size: 0.9rem;
  line-height: 1.8;
  margin-bottom: 1.5rem;
}

.doctor-stats {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1rem;
  margin-bottom: 1.5rem;
  text-align: center;
}

.stat {
  display: flex;
  flex-direction: column;
}

.stat-num {
  font-size: 1.5rem;
  font-weight: 700;
  color: var(--primary-color);
}

.stat-text {
  font-size: 0.8rem;
  color: var(--text-light);
}

.book-button {
  width: 100%;
  padding: 0.8rem;
  background: var(--primary-color);
  color: white;
  border: none;
  border-radius: var(--radius);
  font-weight: 600;
  cursor: pointer;
  transition: background 0.3s;
}

.book-button:hover {
  background: var(--primary-dark);
}

@media (max-width: 768px) {
  .doctors-section {
    padding: 4rem 0;
  }

  .doctors-grid {
    grid-template-columns: 1fr;
    gap: 2rem;
    padding: 0 1rem;
  }

  .section-title {
    font-size: 2rem;
  }
}
</style>
