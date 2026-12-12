<script setup>
import NavBar from "./components/NavBar.vue";
import Carrusel from "./components/Carrusel.vue";
import Carta from "./components/Carta.vue";
import Horario from "./components/Horario.vue";
import PieDePagina from "./components/PieDePagina.vue";
</script>

<template>
  <NavBar />
  <main id="inicio" style="padding-top: 56px">
    <Carrusel />
    <Carta />
    <Horario />
  </main>
  <PieDePagina />
</template>
