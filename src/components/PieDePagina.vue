<script setup>
const anyo = new Date().getFullYear();
</script>

<template>
  <footer id="contacto" class="bg-dark text-white py-5">
    <div class="container">
      <div class="row g-4">
        <div class="col-12 col-md-6">
          <h5>Contacto</h5>
          <p class="mb-1">Calle Mayor 12, 28001 Madrid</p>
          <p class="mb-1">Tel. 910 000 000</p>
          <p class="mb-0">hola@cafedelbarrio.es</p>
        </div>
        <div class="col-12 col-md-6">
          <div class="ratio ratio-16x9">
            <iframe
              src="https://www.openstreetmap.org/export/embed.html?bbox=-3.71%2C40.41%2C-3.69%2C40.42&amp;layer=mapnik"
              title="Ubicación de la cafetería"
              loading="lazy"
            ></iframe>
          </div>
        </div>
      </div>
      <hr class="border-secondary my-4" />
      <p class="text-center mb-0 small">
        &copy; {{ anyo }} Café del Barrio. Todos los derechos reservados.
      </p>
    </div>
  </footer>
</template>
