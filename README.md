# Vue 3 + Vite

This template should help get you started developing with Vue 3 in Vite. The template uses Vue 3 `<script setup>` SFCs, check out the [script setup docs](https://v3.vuejs.org/api/sfc-script-setup.html#sfc-script-setup) to learn more.

Learn more about IDE Support for Vue in the [Vue Docs Scaling up Guide](https://vuejs.org/guide/scaling-up/tooling.html#ide-support).

# BS-V1 · Web de una cafetería

Página principal de una cafetería de barrio desarrollada con **Vue 3** (Vite) y **Bootstrap 5**. Muestra la carta de productos, el horario y la ubicación del local. Incluye navbar fija colapsable, carrusel de presentación, tarjetas de productos generadas con `v-for` desde un array, tabla de horarios con `table-striped` y sección de contacto con mapa incrustado.

**Autor/a:** [Tu Nombre y Apellidos]
**Asignatura:** [Nombre de la asignatura]
**Curso:** [Curso académico]
**Código del ejercicio:** BS-V1

---

## 🧰 Tecnologías utilizadas

- [Vue 3](https://vuejs.org/) con Composition API y `<script setup>`.
- [Vite](https://vitejs.dev/) como bundler y servidor de desarrollo.
- [Bootstrap 5](https://getbootstrap.com/) (CSS + bundle JS) para la rejilla, componentes (navbar, carrusel, tablas, badges) y utilidades.
- JavaScript moderno (`v-for`, `v-if`, `computed`, `ref`, `defineProps`, `Intl.NumberFormat`).

---

## ✅ Requisitos previos

- **Node.js** en versión LTS (≥ 18) y **npm** instalados.
- Editor recomendado: Visual Studio Code.
- Git configurado y cuenta en GitHub o GitLab.

Comprobación rápida:

```bash
node -v
npm -v
```

🚀 Instalación y ejecución
Clona el repositorio:

bash
git clone https://github.com/[tu-usuario]/bs-v1-[apellido].git
cd bs-v1-[apellido]
Instala las dependencias:

bash
npm install
Arranca el servidor de desarrollo:

bash
npm run dev
Abre la URL que muestra la terminal (por defecto http://localhost:5173).

Genera la build de producción (opcional):

bash
npm run build
npm run preview
⚠️ La carpeta node_modules no se entrega en el repositorio (incluida en .gitignore).

🗂️ Estructura del proyecto
text
bs-v1-[apellido]/
├── public/
├── src/
│ ├── components/
│ │ ├── NavBar.vue
│ │ ├── Carrusel.vue
│ │ ├── Carta.vue
│ │ ├── Producto.vue
│ │ ├── Horario.vue
│ │ └── PieDePagina.vue
│ ├── data/
│ │ └── productos.js
│ ├── App.vue
│ ├── main.js
│ └── style.css
├── index.html
├── package.json
├── vite.config.js
└── README.md
🧩 Explicación de los componentes
Componente Descripción
NavBar.vue Barra de navegación fija (fixed-top) con el logo y enlaces a las secciones. Usa navbar-expand-lg y el botón navbar-toggler (con data-bs-toggle y data-bs-target) para colapsarse en móvil. Los enlaces se generan con v-for desde un array enlaces.
Carrusel.vue Carrusel de Bootstrap con 3 diapositivas (local, café y repostería). Los indicadores y las diapositivas se generan con v-for. La clase active se aplica con :class solo al primer elemento para que Bootstrap arranque en la posición correcta.
Carta.vue Sección de la carta. Renderiza los productos con v-for y :key sobre el array productos importado desde src/data/productos.js. Incluye pestañas nav-tabs para filtrar por categoría (bebidas, dulces, salados) usando ref y computed. La rejilla usa col-12 col-md-6 col-lg-4.
Producto.vue Tarjeta individual de producto. Recibe el objeto producto por props (defineProps). Muestra imagen, nombre, descripción, precio formateado con Intl.NumberFormat en euros, y badges de "Nuevo" / "Vegano" con v-if según los campos booleanos del producto.
Horario.vue Tabla semanal con table table-striped table-hover de Bootstrap. Los días se generan con v-for desde un array estático horario. Envuelta en table-responsive para que se adapte en móvil.
PieDePagina.vue Sección de contacto con dirección, teléfono y correo, un mapa incrustado con de OpenStreetMap (sin API key) dentro de un ratio ratio-16x9, y el año actual calculado con new Date().getFullYear().
Flujo de datos
El array productos vive en src/data/productos.js y se importa en Carta.vue.

Carta.vue filtra los productos según la categoría activa (con computed) y renderiza un <Producto></producto> por cada uno, pasándole el objeto por props:

vue

<div v-for="producto in productosFiltrados" :key="producto.id" class="col-12 col-md-6 col-lg-4">
  <Producto :producto="producto" />
</div>
Producto.vue declara la prop con defineProps y calcula el precio formateado con un computed.

📱 Diseño responsive
Navbar: colapsable en móvil gracias a navbar-expand-lg + navbar-toggler y al bundle JS de Bootstrap.

Carrusel: las imágenes ocupan el ancho completo (w-100); el pie de foto se oculta en móvil con d-none d-md-block.

Carta: col-12 col-md-6 col-lg-4 → 1 producto por fila en móvil, 2 en tablet y 3 en escritorio (con col-xl-3 opcional para 4 en pantallas grandes).

Horario: table-responsive permite el scroll horizontal en móvil sin romper la tabla.

Contacto: col-12 col-md-6 apila las columnas en móvil y las pone en paralelo a partir de tablet.

No se ha escrito CSS propio relevante: el diseño se resuelve con clases de Bootstrap y utilidades (py-5, g-4, mb-4, bg-light, bg-dark, text-white, h-100, shadow-sm, flex-grow-1…). El único estilo en línea es el padding-top: 56px del main en App.vue, necesario para compensar la altura de la navbar fija.

🌙 Ampliaciones implementadas
Pestañas nav-tabs para separar Bebidas, Dulces y Salados en la carta, con filtrado reactivo mediante ref + computed.

Precios formateados con Intl.NumberFormat en euros (style: 'currency', currency: 'EUR') desde Producto.vue.

Ambas ampliaciones son las sugeridas en el enunciado y suman hasta 1 punto extra según la rúbrica.

📦 Scripts disponibles
Comando Descripción
npm install Instala las dependencias.
npm run dev Arranca el servidor de desarrollo con HMR.
npm run build Genera la build de producción en dist/.
npm run preview Sirve localmente la build de producción.
🧾 Historial de commits
El repositorio sigue un historial progresivo con al menos 5 commits que reflejan la evolución del trabajo:

chore: crear proyecto Vue 3 con Vite

feat: instalar y configurar Bootstrap en main.js

feat: navbar fija y carrusel de presentación

feat: carta de productos con v-for, props y badges

feat: horario, contacto y composición en App.vue

feat(extra): pestañas por categoría y precios con Intl.NumberFormat

📄 Licencia
Proyecto académico sin ánimo comercial. Uso educativo.
