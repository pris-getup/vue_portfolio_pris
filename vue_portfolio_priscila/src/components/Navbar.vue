<template>
  <nav class="navbar navbar-expand-lg navbar-dark bg-bi-gradient shadow-sm sticky-top">
    <div class="container">
      <a class="navbar-brand fw-bold tracking-wide" href="#">PORTFOLIO</a>
      
      <button class="navbar-toggler border-0" type="button" data-bs-toggle="collapse" data-bs-target="#navbarNav">
        <span class="navbar-toggler-icon"></span>
      </button>

      <div class="collapse navbar-collapse justify-content-end" id="navbarNav">
        <ul class="navbar-nav gap-2">
          <li class="nav-item"><a class="nav-link active fw-medium" href="#">Hogar</a></li>
          <li class="nav-item"><a class="nav-link fw-medium" href="#about">Sobre mí</a></li>
          <li class="nav-item"><a class="nav-link fw-medium" href="#gallery">Mi vida</a></li>
          <li class="nav-item"><a class="nav-link fw-medium" href="#contact">Contacto</a></li>
        </ul>
      </div>
    </div>
  </nav>
</template>
<style scoped>
/* Transición suave para los enlaces del menú al pasar el cursor */
.nav-link {
  transition: color 0.3s ease;
}
</style>