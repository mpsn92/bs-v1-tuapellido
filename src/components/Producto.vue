<script setup>
import { computed } from "vue";

const props = defineProps({
  producto: { type: Object, required: true },
});

// Ampliación: formatear precio en euros con Intl.NumberFormat
const precioFormateado = computed(() =>
  new Intl.NumberFormat("es-ES", { style: "currency", currency: "EUR" }).format(
    props.producto.precio,
  ),
);
</script>

<template>
  <div class="card h-100 shadow-sm">
    <img :src="producto.imagen" class="card-img-top" :alt="producto.nombre" />
    <div class="card-body d-flex flex-column">
      <div class="mb-2">
        <span v-if="producto.nuevo" class="badge bg-success me-1">Nuevo</span>
        <span v-if="producto.vegano" class="badge bg-info text-dark"
          >Vegano</span
        >
      </div>
      <h5 class="card-title">{{ producto.nombre }}</h5>
      <p class="card-text flex-grow-1">{{ producto.descripcion }}</p>
      <p class="fw-bold text-primary mb-0">{{ precioFormateado }}</p>
    </div>
  </div>
</template>
