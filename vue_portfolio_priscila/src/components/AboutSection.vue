<script setup>
// Lógica interna de la sección si es requerida
</script>

<template>
  <section id="about" class="py-5" style="background: var(--bg-soft-gradient);">
    <div class="container py-5">
      <div class="row align-items-center g-5">
        
        <div class="col-md-5 text-center">
          <div class="position-relative d-inline-block">
            <img 
              src="../assets/yo.jpg" 
              alt="Fotografía de perfil" 
              class="img-fluid rounded-4 shadow-sm border border-3 border-white"
            />
          </div>
        </div>

        <div class="col-md-7">
          <h2 class="fw-bold text-bi-gradient mb-2">Sobre mí</h2>
          <div class="bi-line-decorator mb-4"></div>
          
          <p class="text-secondary leading-relaxed mb-3">
            Actualmente curso la Ingeniería en Tecnologías de la Información, especializada en el área de Entornos Virtuales y Negocios Digitales. Me gusta la carrera, saber que puedo contribuir a la comunidad con mis habilidades y conocimientos me motiva a seguir aprendiendo y creciendo profesionalmente. Soy una persona creativa y comprometida con mi desarrollo personal y profesional. Aunque a veces no me sale bien.
          </p>
          
          <p class="text-secondary leading-relaxed">
            A través de este portafolio, presento los proyectos prácticos más significativos desarrollados durante mi corta vida, esperando mejorar en areas de oportunidad y desarrollo personal y profesional.
          </p>
        </div>

      </div>
    </div>
  </section>
</template>

<style scoped>
/* Estilos específicos encapsulados de la sección */
img {
  max-width: 100%;
  height: auto;
  object-fit: cover;
}
</style>