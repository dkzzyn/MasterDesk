<script setup>
import { onMounted } from 'vue'
import IconSprite from './components/IconSprite.vue'
import Topbar from './components/Topbar.vue'
import HeroSection from './components/HeroSection.vue'
import LogosSection from './components/LogosSection.vue'
import HelpSection from './components/HelpSection.vue'
import FeaturesSection from './components/FeaturesSection.vue'
import WhySection from './components/WhySection.vue'
import HowWorksSection from './components/HowWorksSection.vue'
import TestimonialsSection from './components/TestimonialsSection.vue'
import PricingSection from './components/PricingSection.vue'
import FAQSection from './components/FAQSection.vue'
import CTAFinal from './components/CTAFinal.vue'
import FooterSection from './components/FooterSection.vue'

onMounted(() => {
  const observer = new IntersectionObserver(
    entries => {
      entries.forEach(entry => {
        if (entry.isIntersecting) {
          entry.target.classList.add('reveal-visible')
          observer.unobserve(entry.target)
        }
      })
    },
    { threshold: 0.12 }
  )
  document.querySelectorAll('.reveal').forEach(el => observer.observe(el))
})
</script>

<template>
  <div class="page">
    <IconSprite />
    <Topbar />
    <HeroSection />
    <LogosSection />
    <HelpSection />
    <FeaturesSection />
    <WhySection />
    <HowWorksSection />
    <TestimonialsSection />
    <PricingSection />
    <FAQSection />
    <CTAFinal />
    <FooterSection />
  </div>
</template>
