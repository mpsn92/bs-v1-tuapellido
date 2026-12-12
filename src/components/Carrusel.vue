<script setup>
const diapositivas = [
  {
    id: 1,
    imagen: "https://via.placeholder.com/1200x500?text=Local",
    titulo: "Nuestro local",
    texto: "Un espacio acogedor en el centro del barrio.",
  },
  {
    id: 2,
    imagen: "https://via.placeholder.com/1200x500?text=Cafe",
    titulo: "Café de especialidad",
    texto: "Granos seleccionados y tostados cada semana.",
  },
  {
    id: 3,
    imagen: "https://via.placeholder.com/1200x500?text=Reposteria",
    titulo: "Repostería casera",
    texto: "Dulces y salados hechos cada mañana.",
  },
];
</script>

<template>
  <div id="carruselCafe" class="carousel slide" data-bs-ride="carousel">
    <div class="carousel-indicators">
      <button
        v-for="(d, i) in diapositivas"
        :key="d.id"
        type="button"
        data-bs-target="#carruselCafe"
        :data-bs-slide-to="i"
        :class="{ active: i === 0 }"
        :aria-label="`Diapositiva ${i + 1}`"
      ></button>
    </div>
    <div class="carousel-inner">
      <div
        v-for="(d, i) in diapositivas"
        :key="d.id"
        class="carousel-item"
        :class="{ active: i === 0 }"
      >
        <img :src="d.imagen" class="d-block w-100" :alt="d.titulo" />
        <div class="carousel-caption d-none d-md-block">
          <h5>{{ d.titulo }}</h5>
          <p>{{ d.texto }}</p>
        </div>
      </div>
    </div>
    <button
      class="carousel-control-prev"
      type="button"
      data-bs-target="#carruselCafe"
      data-bs-slide="prev"
    >
      <span class="carousel-control-prev-icon"></span>
    </button>
    <button
      class="carousel-control-next"
      type="button"
      data-bs-target="#carruselCafe"
      data-bs-slide="next"
    >
      <span class="carousel-control-next-icon"></span>
    </button>
  </div>
</template>
