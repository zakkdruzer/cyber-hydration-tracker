<template>
  <div
    class="container py-4"
    :class="{
      'cyber-mode-optimal': metaAlcanzada,
      'cyber-mode-normal': !metaAlcanzada
    }"
  >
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
                {{ vasosTomados }} / {{ metaDiaria }} refrigerantes
              </h2>
              <p class="cyber-status">
                {{ textoEstado }}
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

            <!-- Input para meta diaria -->
            <div class="mb-4">
              <label for="metaDiariaInput" class="form-label cyber-label">
                Meta diaria de refrigerantes
              </label>
              <input
                id="metaDiariaInput"
                v-model.number="metaDiaria"
                type="number"
                class="form-control cyber-input"
                min="1"
              />
            </div>

            <!-- Barra de progreso -->
            <div class="mb-3">
              <div class="progress cyber-progress">
                <div
                  class="progress-bar cyber-progress-bar"
                  role="progressbar"
                  :style="{ width: porcentajeProgreso + '%' }"
                  :aria-valuenow="porcentajeProgreso"
                  aria-valuemin="0"
                  aria-valuemax="100"
                >
                  {{ porcentajeProgreso }}%
                </div>
              </div>
            </div>

            <!-- Mensaje de meta alcanzada -->
            <div
              v-if="metaAlcanzada"
              class="alert cyber-alert cyber-alert-success text-center"
              role="alert"
            >
              <strong>¡Sistema en modo óptimo!</strong> Has alcanzado tu meta de hidratación cibernética.
            </div>

            <div
              v-else
              class="alert cyber-alert cyber-alert-warning text-center"
              role="alert"
            >
              <strong>Atención:</strong> Aún no alcanzas la meta de refrigeración.
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, watch } from 'vue'

const vasosTomados = ref(0)
const metaDiaria = ref(8)

/**
 * Vigila la meta diaria para asegurar que nunca sea menor a 1.
 * Si el usuario escribe un valor inválido (negativo o 0), lo corrige a 1.
 */
watch(metaDiaria, (nuevoValor) => {
  if (nuevoValor < 1 || Number.isNaN(nuevoValor)) {
    metaDiaria.value = 1
  }
})

/**
 * Suma un vaso/refrigerante al contador.
 * No permite superar la meta diaria establecida.
 */
function sumarVaso() {
  // Solo suma si aún no se ha alcanzado o superado la meta.
  if (vasosTomados.value < metaDiaria.value) {
    vasosTomados.value++
  }
}

function restarVaso() {
  if (vasosTomados.value > 0) {
    vasosTomados.value--
  }
}

function reiniciarContador() {
  vasosTomados.value = 0
}

const vasosRestantes = computed(() => {
  const restantes = metaDiaria.value - vasosTomados.value
  return restantes > 0 ? restantes : 0
})

const porcentajeProgreso = computed(() => {
  if (metaDiaria.value <= 0) return 0
  const progreso = (vasosTomados.value / metaDiaria.value) * 100
  return Math.min(progreso, 100).toFixed(0)
})

/**
 * Indica si la meta diaria ya fue alcanzada o superada.
 */
const metaAlcanzada = computed(() => {
  return vasosTomados.value >= metaDiaria.value && metaDiaria.value > 0
})

const textoEstado = computed(() => {
  if (metaDiaria.value <= 0) {
    return 'Define una meta válida para comenzar.'
  }

  if (metaAlcanzada.value) {
    return 'Sistema en modo óptimo. Refrigeración completa.'
  }

  return `Faltan ${vasosRestantes.value} refrigerantes para alcanzar la meta.`
})
</script>

<style scoped>
/* Modos cyberpunk */
.cyber-mode-normal {
  background: linear-gradient(135deg, #0b0f19 0%, #111827 100%);
  min-height: 100vh;
  color: #e5e7eb;
}

.cyber-mode-optimal {
  background: linear-gradient(135deg, #064e3b 0%, #065f46 100%);
  min-height: 100vh;
  color: #d1fae5;
}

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

.cyber-label {
  color: #93c5fd;
  font-weight: 600;
}

.cyber-input {
  background: rgba(31, 41, 55, 0.7);
  border: 1px solid #374151;
  color: #e5e7eb;
}

.cyber-input:focus {
  background: rgba(31, 41, 55, 0.9);
  border-color: #38bdf8;
  color: #e5e7eb;
  box-shadow: 0 0 0 0.2rem rgba(56, 189, 248, 0.25);
}

.cyber-progress {
  background: rgba(31, 41, 55, 0.7);
  border: 1px solid #374151;
}

.cyber-progress-bar {
  background: linear-gradient(90deg, #38bdf8, #22d3ee);
  color: #0b0f19;
  font-weight: 700;
}

.cyber-alert {
  border: none;
  font-weight: 600;
}

.cyber-alert-success {
  background: rgba(34, 197, 94, 0.15);
  color: #86efac;
  border: 1px solid rgba(34, 197, 94, 0.4);
}

.cyber-alert-warning {
  background: rgba(251, 191, 36, 0.1);
  color: #fde68a;
  border: 1px solid rgba(251, 191, 36, 0.4);
}
</style>