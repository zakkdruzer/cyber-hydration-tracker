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
            <!-- Contador principal -->
            <div class="text-center mb-4">
              <h2 class="cyber-counter">
                {{ vasosTomados }} refrigerantes
              </h2>
              <p class="cyber-status">
                Nivel actual de refrigeración del piloto.
              </p>
            </div>

            <!-- Botones de control -->
            <div class="d-flex justify-content-center gap-2 mb-4">
              <button
                class="btn btn-outline-danger cyber-btn"
                @click="reiniciarContador"
              >
                Reiniciar
              </button>

              <button
                class="btn btn-outline-warning cyber-btn"
                @click="restarVaso"
                :disabled="vasosTomados === 0"
              >
                -1
              </button>

              <button
                class="btn btn-outline-success cyber-btn"
                @click="sumarVaso"
              >
                +1
              </button>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

// Cantidad de "refrigerantes" (vasos) tomados hoy.
// Usamos ref porque es un valor simple que vamos a modificar directamente.
const vasosTomados = ref(0)

/**
 * Suma un vaso/refrigerante al contador.
 */
function sumarVaso() {
  vasosTomados.value++
}

/**
 * Resta un vaso/refrigerante al contador.
 * Solo se ejecuta si hay al menos un vaso tomado.
 */
function restarVaso() {
  if (vasosTomados.value > 0) {
    vasosTomados.value--
  }
}

/**
 * Reinicia el contador a cero.
 */
function reiniciarContador() {
  vasosTomados.value = 0
}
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

.cyber-counter {
  color: #fbbf24;
  font-weight: 700;
}

.cyber-status {
  color: #93c5fd;
  font-size: 0.95rem;
}

.cyber-btn {
  border-width: 2px;
  font-weight: 600;
}
</style>