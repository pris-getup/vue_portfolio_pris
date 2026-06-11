<script setup>
// Aquí gestionaremos la lógica del componente más adelante si es necesario
</script>
<template>
  <section id="contact" class="contact-section py-5" style="background: var(--bg-soft-gradient);">
    <div class="container py-5">
      
      <div class="text-center mb-5">
        <h2 class="fw-bold text-bi-gradient mb-2">Contacto</h2>
        <div class="mx-auto bi-line-decorator"></div>
      </div>

      <div class="row justify-content-center">
        <div class="col-lg-6 col-md-8">
          
          <div class="card p-4 p-md-5 shadow-sm border-0 rounded-4 bg-white">
            
            <form @submit.prevent>
              
              <div class="mb-4">
                <label for="name" class="form-label fw-semibold small text-secondary">Nombre</label>
                <input type="text" class="form-control custom-input" id="name" placeholder="Tu nombre completo" required>
              </div>

              <div class="mb-4">
                <label for="email" class="form-label fw-semibold small text-secondary">Email</label>
                <input type="email" class="form-control custom-input" id="email" placeholder="correo@ejemplo.com" required>
              </div>

              <div class="mb-4">
                <label for="message" class="form-label fw-semibold small text-secondary">Mensaje</label>
                <textarea class="form-control custom-input" id="message" rows="4" placeholder="Escribe tu mensaje aquí..." required></textarea>
              </div>

              <div class="text-center mt-4">
                <button type="submit" class="btn btn-bi px-5 py-2.5 rounded-pill fw-semibold shadow-sm text-uppercase small tracking-wider w-100">
                  Enviar Mensaje
                </button>
              </div>

            </form>

          </div> </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.custom-input {
  border: 1px solid #e2d9f3; /* Borde inicial muy suave con matiz morado */
  border-radius: 10px;
  padding: 12px 16px;
  font-size: 0.95rem;
  transition: all 0.3s ease;
}

/* Modificamos el estado focus para que cuando la alumna haga clic, el input se ilumine con el color rosa/morado de la bandera */
.custom-input:focus {
  border-color: var(--bi-purple); 
  /* Creamos un halo difuminado sutil usando el color morado con opacidad */
  box-shadow: 0 0 0 0.25rem rgba(155, 79, 150, 0.15);
  outline: none;
}
</style>


