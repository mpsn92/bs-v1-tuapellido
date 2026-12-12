<script setup>
const enlaces = [
  { texto: "Inicio", href: "#inicio" },
  { texto: "Carta", href: "#carta" },
  { texto: "Horario", href: "#horario" },
  { texto: "Contacto", href: "#contacto" },
];
</script>

<template>
  <nav class="navbar navbar-expand-lg navbar-dark bg-dark fixed-top">
    <div class="container">
      <a class="navbar-brand fw-bold" href="#inicio">☕ Café del Barrio</a>
      <button
        class="navbar-toggler"
        type="button"
        data-bs-toggle="collapse"
        data-bs-target="#navbarCafe"
      >
        <span class="navbar-toggler-icon"></span>
      </button>
      <div class="collapse navbar-collapse" id="navbarCafe">
        <ul class="navbar-nav ms-auto">
          <li v-for="enlace in enlaces" :key="enlace.href" class="nav-item">
            <a class="nav-link" :href="enlace.href">{{ enlace.texto }}</a>
          </li>
        </ul>
      </div>
    </div>
  </nav>
</template>
