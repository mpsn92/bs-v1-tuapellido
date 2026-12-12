<script setup>
import { ref, computed } from "vue";
import { productos } from "../data/productos.js";
import Producto from "./Producto.vue";

const categorias = ["todos", "bebidas", "dulces", "salados"];
const categoriaActiva = ref("todos");

const productosFiltrados = computed(() =>
  categoriaActiva.value === "todos"
    ? productos
    : productos.filter((p) => p.categoria === categoriaActiva.value),
);
</script>

<template>
  <section id="carta" class="py-5">
    <div class="container">
      <h2 class="text-center mb-4">Nuestra Carta</h2>

      <ul class="nav nav-tabs justify-content-center mb-4">
        <li v-for="cat in categorias" :key="cat" class="nav-item">
          <button
            class="nav-link text-capitalize"
            :class="{ active: categoriaActiva === cat }"
            @click="categoriaActiva = cat"
          >
            {{ cat }}
          </button>
        </li>
      </ul>

      <div class="row g-4">
        <div
          v-for="producto in productosFiltrados"
          :key="producto.id"
          class="col-12 col-md-6 col-lg-4"
        >
          <Producto :producto="producto" />
        </div>
      </div>
    </div>
  </section>
</template>
