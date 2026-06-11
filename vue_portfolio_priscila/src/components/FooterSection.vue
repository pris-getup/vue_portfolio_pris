<script setup>
/* Componente estático para el cierre del portafolio.
   Se ha modificado para equilibrar visualmente el sitio reflejando el degradado del Navbar. */
</script>

<template>
  <footer class="text-white py-5 bg-bi-gradient shadow-lg">
    <div class="container py-3">
      <div class="row g-4">
        
        <div class="col-md-4">
          <h5 class="fw-bold mb-3 small text-uppercase tracking-wider">+Sobre mí</h5>
          <p class="small" style="color: rgba(255, 255, 255, 0.85); leading-relaxed: true;">
            Examen práctico correspondiente a la Unidad I de la materia de Frameworks de Desarrollo Web, diseñado con Bootstrap 5 y la arquitectura modular basada en componentes de Vue 3. Y que diosito me ayude y la reyna de las lesbianas Young Miko me ayude.
          </p>
        </div>

        <div class="col-md-4">
          <h5 class="fw-bold mb-3 small text-uppercase tracking-wider">Picale</h5>
          <ul class="list-unstyled d-flex flex-column gap-2 small">
            <li><a href="#" class="footer-link text-decoration-none text-white">Hogar</a></li>
            <li><a href="#about" class="footer-link text-decoration-none text-white">Sobre mí</a></li>
            <li><a href="#gallery" class="footer-link text-decoration-none text-white">Mi vida</a></li>
            <li><a href="#contact" class="footer-link text-decoration-none text-white">Contacto</a></li>
          </ul>
        </div>

        <div class="col-md-4">
          <h5 class="fw-bold mb-3 small text-uppercase tracking-wider">Contacto</h5>
          <ul class="list-unstyled d-flex flex-column gap-2 small" style="color: rgba(255, 255, 255, 0.85);">
            <li><strong>Email:</strong> @prisssss</li>
            <li><strong>Phone:</strong> 997 156247444</li>
            <li><strong>Address:</strong> Playa del Carmen, MX</li>
          </ul>
        </div>

      </div>

      <div class="text-center mt-5 pt-4 border-top border-white border-opacity-10 small text-white-50">
        <p class="mb-0">&copy; 2026 Portafolio Universitario. Todos los derechos reservados.</p>
      </div>
    </div>
  </footer>
</template>

<style scoped>
/* MICRO-INTERACCIONES ESPECÍFICAS PARA LOS ENLACES DEL FOOTER */
.footer-link {
  opacity: 0.85;
  transition: all 0.3s ease; /* Suaviza la transición de estados */
}

/* Cuando el usuario pasa el mouse sobre un enlace en el footer, este gana brillo total (opacidad 1)
   y se desplaza sutilmente hacia la derecha dando una excelente respuesta de UI. */
.footer-link:hover {
  opacity: 1;
  padding-left: 6px; 
  color: #ffffff !important;
}
</style>