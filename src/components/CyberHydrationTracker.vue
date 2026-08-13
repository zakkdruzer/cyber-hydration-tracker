<template>
  <div class="container py-4">
    <div class="row justify-content-center">
      <div class="col-md-8 col-lg-6">
        <div class="card cyber-card">
          <div class="card-header text-center">
            <h1 class="cyber-title">Cyber Hydration Tracker</h1>
            <p class="cyber-subtitle">Sistema de refrigeración cibernética</p>
          </div>

          <div class="card-body">
            <!-- Aquí iremos agregando el contador y controles -->
            <p class="text-center cyber-status">
              Sistema inicializado. Esperando datos del piloto...
            </p>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
// Por ahora no hay lógica reactiva, solo estructura visual.
</script>

<style scoped>
/* Estilos base cyberpunk */
.cyber-card {
  background: rgba(17, 24, 39, 0.8);
  border: 1px solid #374151;
  border-radius: 12px;
  box-shadow: 0 0 20px rgba(56, 189, 248, 0.2);
}

.cyber-title {
  color: #38bdf8;
  font-weight: 800;
  letter-spacing: 1px;
  text-transform: uppercase;
  font-size: 1.6rem;
}

.cyber-subtitle {
  color: #93c5fd;
  font-size: 0.9rem;
  margin-bottom: 0;
}

.cyber-status {
  color: #93c5fd;
  font-size: 0.95rem;
}
</style>