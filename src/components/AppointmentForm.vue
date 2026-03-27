<template>
  <section id="appointment" class="appointment-section">
    <div class="container">
      <div class="section-header">
        <h2 class="section-title">在线预约</h2>
        <p class="section-subtitle">快捷方便 · 随时随地 · 即刻预约</p>
      </div>

      <div class="form-container">
        <form @submit.prevent="handleSubmit" class="appointment-form">
          <div class="form-row">
            <div class="form-group">
              <label for="name">姓名 *</label>
              <input
                type="text"
                id="name"
                v-model="formData.name"
                placeholder="请输入您的姓名"
                required
              />
            </div>
            <div class="form-group">
              <label for="phone">手机号 *</label>
              <input
                type="tel"
                id="phone"
                v-model="formData.phone"
                placeholder="请输入手机号"
                required
              />
            </div>
          </div>

          <div class="form-row">
            <div class="form-group">
              <label for="department">就诊科室 *</label>
              <select id="department" v-model="formData.department" required>
                <option value="">请选择科室</option>
                <option value="眼科">眼科</option>
                <option value="口腔科">口腔科</option>
                <option value="心血管内科">心血管内科</option>
                <option value="神经内科">神经内科</option>
                <option value="儿科">儿科</option>
                <option value="普外科">普外科</option>
              </select>
            </div>
            <div class="form-group">
              <label for="doctor">选择医生</label>
              <select id="doctor" v-model="formData.doctor">
                <option value="">不指定医生</option>
                <option v-for="doctor in availableDoctors" :key="doctor.id" :value="doctor.name">
                  {{ doctor.name }} - {{ doctor.title }}
                </option>
              </select>
            </div>
          </div>

          <div class="form-row">
            <div class="form-group">
              <label for="date">预约日期 *</label>
              <input
                type="date"
                id="date"
                v-model="formData.date"
                :min="minDate"
                required
              />
            </div>
            <div class="form-group">
              <label for="time">预约时段 *</label>
              <select id="time" v-model="formData.time" required>
                <option value="">请选择时段</option>
                <option value="09:00-09:30">09:00-09:30</option>
                <option value="09:30-10:00">09:30-10:00</option>
                <option value="10:00-10:30">10:00-10:30</option>
                <option value="10:30-11:00">10:30-11:00</option>
                <option value="14:00-14:30">14:00-14:30</option>
                <option value="14:30-15:00">14:30-15:00</option>
                <option value="15:00-15:30">15:00-15:30</option>
                <option value="15:30-16:00">15:30-16:00</option>
              </select>
            </div>
          </div>

          <div class="form-group full-width">
            <label for="symptoms">症状描述</label>
            <textarea
              id="symptoms"
              v-model="formData.symptoms"
              rows="4"
              placeholder="请简要描述您的症状或就诊需求（选填）"
            ></textarea>
          </div>

          <div class="form-group full-width">
            <label class="checkbox-label">
              <input type="checkbox" v-model="formData.agree" required />
              <span>我已阅读并同意 <a href="#">《预约须知》</a> *</span>
            </label>
          </div>

          <button type="submit" class="submit-button" :disabled="isSubmitting">
            {{ isSubmitting ? '提交中...' : '立即预约' }}
          </button>
        </form>

        <div v-if="submitSuccess" class="success-message">
          <div class="success-icon">✓</div>
          <h3>预约成功！</h3>
          <p>我们已收到您的预约申请，工作人员将在24小时内与您联系确认。</p>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'
import { doctors } from '../mock-data.js'

const formData = ref({
  name: '',
  phone: '',
  department: '',
  doctor: '',
  date: '',
  time: '',
  symptoms: '',
  agree: false
})

const isSubmitting = ref(false)
const submitSuccess = ref(false)

const minDate = computed(() => {
  const today = new Date()
  return today.toISOString().split('T')[0]
})

const availableDoctors = computed(() => {
  if (!formData.value.department) return []
  return doctors.value.filter(d => d.department === formData.value.department)
})

const handleSubmit = async () => {
  if (!validateForm()) return

  isSubmitting.value = true

  // 模拟提交延迟
  await new Promise(resolve => setTimeout(resolve, 1500))

  console.log('预约信息:', formData.value)

  isSubmitting.value = false
  submitSuccess.value = true

  // 3秒后重置表单
  setTimeout(() => {
    formData.value = {
      name: '',
      phone: '',
      department: '',
      doctor: '',
      date: '',
      time: '',
      symptoms: '',
      agree: false
    }
    submitSuccess.value = false
  }, 5000)
}

const validateForm = () => {
  // 简单验证
  if (!formData.value.phone.match(/^1[3-9]\d{9}$/)) {
    alert('请输入正确的手机号码')
    return false
  }
  return true
}

onMounted(() => {
  // 设置最小日期为今天
  const today = new Date().toISOString().split('T')[0]
  formData.value.date = today
})
</script>

<style scoped>
.appointment-section {
  padding: 6rem 0;
  background: var(--bg-light);
}

.form-container {
  max-width: 800px;
  margin: 0 auto;
  background: white;
  border-radius: var(--radius);
  padding: 3rem;
  box-shadow: var(--shadow);
}

.appointment-form {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

.form-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1.5rem;
}

.form-group {
  display: flex;
  flex-direction: column;
}

.form-group.full-width {
  grid-column: 1 / -1;
}

.form-group label {
  margin-bottom: 0.5rem;
  font-weight: 600;
  color: var(--text-color);
}

.form-group input,
.form-group select,
.form-group textarea {
  padding: 0.8rem 1rem;
  border: 1px solid #ddd;
  border-radius: var(--radius);
  font-size: 1rem;
  transition: border-color 0.3s, box-shadow 0.3s;
}

.form-group input:focus,
.form-group select:focus,
.form-group textarea:focus {
  outline: none;
  border-color: var(--primary-color);
  box-shadow: 0 0 0 3px rgba(24, 144, 255, 0.1);
}

.checkbox-label {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  cursor: pointer;
}

.checkbox-label input {
  width: auto;
  margin: 0;
}

.checkbox-label a {
  color: var(--primary-color);
  text-decoration: none;
}

.checkbox-label a:hover {
  text-decoration: underline;
}

.submit-button {
  padding: 1rem 2rem;
  background: linear-gradient(135deg, var(--primary-color), var(--primary-dark));
  color: white;
  border: none;
  border-radius: var(--radius);
  font-size: 1.1rem;
  font-weight: 600;
  cursor: pointer;
  transition: transform 0.3s, box-shadow 0.3s;
}

.submit-button:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: 0 6px 20px rgba(24, 144, 255, 0.4);
}

.submit-button:disabled {
  opacity: 0.7;
  cursor: not-allowed;
}

.success-message {
  margin-top: 2rem;
  padding: 2rem;
  background: #f0f9ff;
  border: 2px solid var(--secondary-color);
  border-radius: var(--radius);
  text-align: center;
}

.success-icon {
  width: 80px;
  height: 80px;
  background: var(--secondary-color);
  color: white;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 3rem;
  margin: 0 auto 1rem;
}

.success-message h3 {
  color: var(--secondary-color);
  margin-bottom: 0.5rem;
}

.success-message p {
  color: var(--text-light);
}

@media (max-width: 768px) {
  .appointment-section {
    padding: 4rem 0;
  }

  .form-container {
    padding: 2rem;
    margin: 0 1rem;
  }

  .form-row {
    grid-template-columns: 1fr;
    gap: 1rem;
  }

  .section-title {
    font-size: 2rem;
  }
}
</style>
