<script setup lang="ts">
import Navbar from './components/Navbar.vue'
import Hero from './components/Hero.vue'
import ToolSection from './components/ToolSection.vue'
import AllInOne from './components/AllInOne.vue'
import InternationalStudent from './components/InternationalStudent.vue'
import Stats from './components/Stats.vue'
import Testimonial from './components/Testimonial.vue'
import Features from './components/Feature.vue'
import Footer from './components/Footer.vue'
import Cta from './components/Cta.vue'

import './globals.css'
</script>

<template>
  <main class="parent" >
    <header>
      <Navbar />
    </header>

    <div id="main-content">

      <Hero />

      <ToolSection />

      <AllInOne />

      <InternationalStudent />

      <Stats />

      <Testimonial />

      <Features />

      <Cta />

    </div>

    <Footer />
  </main>
</template>