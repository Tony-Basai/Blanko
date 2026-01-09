<script setup>
import Header from './components/Header.vue';
import Hero from './components/Hero.vue';
import Options from './components/Options.vue';
import Druk from './components/Druk.vue';
import LandingPages from './components/LandingPages.vue';
import Footer from './components/Footer.vue';
</script>

<template>
  <Header/>
  <main class="main">
    <Hero/>
    <Options/>
    <Druk/>
    <LandingPages/>
  </main>
  <Footer/>
</template>

<style scoped>
.main{
    font-family: 'Roboto', sans-serif;
    display: flex;
    flex-direction: column;
    gap: 5.625rem;
}
</style>