<script setup>
/* Componente de despliegue de proyectos del examen.
   En la siguiente unidad mapearemos estos bloques usando directivas v-for. */
</script>

<template>
  <section id="gallery" class="gallery-section py-5 bg-white">
    <div class="container py-5">
      
      <div class="text-center mb-5">
        <h2 class="fw-bold text-bi-gradient mb-2">Galería de mi corta vida</h2>
        <div class="mx-auto bi-line-decorator"></div>
      </div>

      <div class="row row-cols-1 row-cols-md-3 g-4">
        
        <div class="col">
          <div class="card h-100 shadow-sm border-0 rounded-3 overflow-hidden custom-card">
            <img src="../assets/capc1.png" class="card-img-top card-img-fix" alt="Proyecto personal">
            <div class="card-body p-4">
              <h5 class="card-title fw-bold text-dark">Editora</h5>
              <p class="card-text text-secondary small">
                Editora de contenido multimedia enfocado en la difusión de agencia inmobiliaria en  redes sociales.
              </p>
            </div>
          </div>
        </div>

        <div class="col">
          <div class="card h-100 shadow-sm border-0 rounded-3 overflow-hidden custom-card">
            <img src="../assets/sport.jpg" class="card-img-top card-img-fix" alt="Proyecto Uniformes Deportivos">
            <div class="card-body p-4">
              <h5 class="card-title fw-bold text-dark">Jaguares Fem</h5>
              <p class="card-text text-secondary small">
                Diseño de uniformes deportivos para el equipo femenil de fútbol Jaguares de la UT, integrando elementos visuales que reflejan la identidad y fuerza del equipo.
              </p>
            </div>
          </div>
        </div>

        <div class="col">
          <div class="card h-100 shadow-sm border-0 rounded-3 overflow-hidden custom-card">
            <img src="../assets/taza.jpg" class="card-img-top card-img-fix" alt="Proyecto Blender">
            <div class="card-body p-4">
              <h5 class="card-title fw-bold text-dark">Blender</h5>
              <p class="card-text text-secondary small">
                Desarrollo de modelos 3D y animaciones para proyectos de la carrera utilizando Blender, aplicando técnicas avanzadas de modelado, texturizado y renderizado para crear visuales impactantes y profesionales.
              </p>
            </div>
          </div>
        </div>

      </div>
    </div>
  </section>
</template>

<style scoped>
/* Regla para homologar y encuadrar las dimensiones de las imágenes locales */
.card-img-fix {
  height: 220px;
  object-fit: cover;
}

/* Efecto Hover Avanzado: Las tarjetas inician con un borde invisible en la parte superior */
.custom-card {
  transition: transform 0.3s ease, box-shadow 0.3s ease;
  border-top: 4px solid transparent !important;
}

/* Cuando el usuario posiciona el cursor, la tarjeta se eleva y activa el gradiente pride */
.custom-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 12px 20px rgba(26, 9, 51, 0.08) !important;
  border-image: var(--bi-linear-gradient) 1 !important;
}
</style>