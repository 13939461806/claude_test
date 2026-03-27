<template>
  <div class="app">
    <NavBar />
    <HeroSection />
    <ServicesSection />
    <DoctorsSection />
    <TechSection />
    <ContactSection />
    <AppointmentForm />
    <Footer />
  </div>
</template>

<script setup>
import NavBar from './components/NavBar.vue'
import HeroSection from './components/HeroSection.vue'
import ServicesSection from './components/ServicesSection.vue'
import DoctorsSection from './components/DoctorsSection.vue'
import TechSection from './components/TechSection.vue'
import ContactSection from './components/ContactSection.vue'
import AppointmentForm from './components/AppointmentForm.vue'
import Footer from './components/Footer.vue'
</script>

<style scoped>
.app {
  overflow-x: hidden;
}
</style>
