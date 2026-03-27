<template>
  <footer class="footer">
    <div class="container">
      <div class="footer-grid">
        <div class="footer-brand">
          <div class="logo">
            <span class="logo-icon">❤</span>
            <span class="logo-text">爱心医疗</span>
          </div>
          <p class="slogan">专业医疗，守护您的健康</p>
          <div class="social-links">
            <a href="#" class="social-link">微信</a>
            <a href="#" class="social-link">微博</a>
            <a href="#" class="social-link">抖音</a>
          </div>
        </div>

        <div class="footer-links">
          <h4>快速链接</h4>
          <ul>
            <li><a href="#home">首页</a></li>
            <li><a href="#services">科室介绍</a></li>
            <li><a href="#doctors">专家团队</a></li>
            <li><a href="#tech">设备技术</a></li>
            <li><a href="#appointment">在线预约</a></li>
          </ul>
        </div>

        <div class="footer-links">
          <h4>服务支持</h4>
          <ul>
            <li><a href="#">预约须知</a></li>
            <li><a href="#">医保政策</a></li>
            <li><a href="#">就诊指南</a></li>
            <li><a href="#">常见问题</a></li>
            <li><a href="#">意见反馈</a></li>
          </ul>
        </div>

        <div class="footer-contact">
          <h4>联系我们</h4>
          <p>📍 北京市朝阳区健康路88号</p>
          <p>📞 400-888-9999</p>
          <p>📧 service@aiixinmedical.com</p>
          <p>🕐 周一至周日 8:00-21:00</p>
        </div>
      </div>

      <div class="footer-bottom">
        <p>&copy; 2024 爱心医疗 版权所有 | 京ICP备12345678号</p>
      </div>
    </div>
  </footer>
</template>

<style scoped>
.footer {
  background: linear-gradient(135deg, #1a1a2e 0%, #16213e 100%);
  color: white;
  padding: 4rem 0 2rem;
}

.footer-grid {
  display: grid;
  grid-template-columns: 2fr 1fr 1fr 1.5fr;
  gap: 3rem;
  margin-bottom: 3rem;
}

.logo {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  font-size: 1.8rem;
  font-weight: bold;
  margin-bottom: 1rem;
}

.logo-icon {
  font-size: 2.2rem;
}

.logo-text {
  background: linear-gradient(90deg, #fff, #a8dcff);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.slogan {
  color: rgba(255, 255, 255, 0.7);
  margin-bottom: 1.5rem;
}

.social-links {
  display: flex;
  gap: 1rem;
}

.social-link {
  padding: 0.5rem 1rem;
  background: rgba(255, 255, 255, 0.1);
  border-radius: var(--radius);
  color: white;
  text-decoration: none;
  transition: background 0.3s;
}

.social-link:hover {
  background: rgba(255, 255, 255, 0.2);
}

.footer-links h4,
.footer-contact h4 {
  font-size: 1.2rem;
  margin-bottom: 1.5rem;
  position: relative;
  padding-bottom: 0.5rem;
}

.footer-links h4::after,
.footer-contact h4::after {
  content: '';
  position: absolute;
  bottom: 0;
  left: 0;
  width: 40px;
  height: 3px;
  background: var(--primary-color);
}

.footer-links ul {
  list-style: none;
}

.footer-links li {
  margin-bottom: 0.8rem;
}

.footer-links a {
  color: rgba(255, 255, 255, 0.7);
  text-decoration: none;
  transition: color 0.3s, padding-left 0.3s;
}

.footer-links a:hover {
  color: white;
  padding-left: 10px;
}

.footer-contact p {
  color: rgba(255, 255, 255, 0.7);
  margin-bottom: 0.8rem;
  line-height: 1.8;
}

.footer-bottom {
  padding-top: 2rem;
  border-top: 1px solid rgba(255, 255, 255, 0.1);
  text-align: center;
  color: rgba(255, 255, 255, 0.5);
  font-size: 0.9rem;
}

@media (max-width: 968px) {
  .footer-grid {
    grid-template-columns: repeat(2, 1fr);
    gap: 2rem;
  }
}

@media (max-width: 576px) {
  .footer {
    padding: 3rem 0 1.5rem;
  }

  .footer-grid {
    grid-template-columns: 1fr;
    gap: 2rem;
  }

  .footer-brand {
    text-align: center;
  }

  .logo {
    justify-content: center;
  }

  .social-links {
    justify-content: center;
  }

  .footer-links h4::after,
  .footer-contact h4::after {
    left: 50%;
    transform: translateX(-50%);
  }

  .footer-links ul,
  .footer-contact {
    text-align: center;
  }
}
</style>
