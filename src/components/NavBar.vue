<template>
  <nav class="navbar">
    <div class="container">
      <div class="logo">
        <span class="logo-icon">❤</span>
        <span class="logo-text">爱心医疗</span>
      </div>
      <ul class="nav-links">
        <li><a href="#home">首页</a></li>
        <li><a href="#services">科室介绍</a></li>
        <li><a href="#doctors">专家团队</a></li>
        <li><a href="#tech">设备技术</a></li>
        <li><a href="#appointment">在线预约</a></li>
      </ul>
      <button class="cta-button" @click="scrollToAppointment">立即预约</button>
    </div>
  </nav>
</template>

<script setup>
const scrollToAppointment = () => {
  const element = document.getElementById('appointment')
  if (element) {
    element.scrollIntoView({ behavior: 'smooth' })
  }
}
</script>

<style scoped>
.navbar {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  background: rgba(255, 255, 255, 0.95);
  backdrop-filter: blur(10px);
  box-shadow: var(--shadow);
  z-index: 1000;
  padding: 1rem 0;
}

.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 2rem;
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.logo {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  font-size: 1.5rem;
  font-weight: bold;
  color: var(--primary-color);
}

.logo-icon {
  font-size: 2rem;
}

.nav-links {
  display: flex;
  list-style: none;
  gap: 2rem;
}

.nav-links a {
  text-decoration: none;
  color: var(--text-color);
  font-weight: 500;
  transition: color 0.3s;
  position: relative;
}

.nav-links a:hover {
  color: var(--primary-color);
}

.nav-links a::after {
  content: '';
  position: absolute;
  bottom: -5px;
  left: 0;
  width: 0;
  height: 2px;
  background: var(--primary-color);
  transition: width 0.3s;
}

.nav-links a:hover::after {
  width: 100%;
}

.cta-button {
  background: linear-gradient(135deg, var(--primary-color), var(--primary-dark));
  color: white;
  border: none;
  padding: 0.75rem 1.5rem;
  border-radius: var(--radius);
  cursor: pointer;
  font-weight: 600;
  transition: transform 0.3s, box-shadow 0.3s;
}

.cta-button:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(24, 144, 255, 0.4);
}

@media (max-width: 768px) {
  .nav-links {
    display: none;
  }

  .container {
    padding: 0 1rem;
  }
}
</style>
