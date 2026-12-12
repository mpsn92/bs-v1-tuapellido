<script setup>
const horario = [
  { dia: "Lunes", apertura: "08:00", cierre: "20:00" },
  { dia: "Martes", apertura: "08:00", cierre: "20:00" },
  { dia: "Miércoles", apertura: "08:00", cierre: "20:00" },
  { dia: "Jueves", apertura: "08:00", cierre: "20:00" },
  { dia: "Viernes", apertura: "08:00", cierre: "22:00" },
  { dia: "Sábado", apertura: "09:00", cierre: "22:00" },
  { dia: "Domingo", apertura: "Cerrado", cierre: "—" },
];
</script>

<template>
  <section id="horario" class="py-5 bg-light">
    <div class="container">
      <h2 class="text-center mb-4">Horario</h2>
      <div class="table-responsive">
        <table class="table table-striped table-hover align-middle">
          <thead class="table-dark">
            <tr>
              <th>Día</th>
              <th>Apertura</th>
              <th>Cierre</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="h in horario" :key="h.dia">
              <td>{{ h.dia }}</td>
              <td>{{ h.apertura }}</td>
              <td>{{ h.cierre }}</td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>
  </section>
</template>
