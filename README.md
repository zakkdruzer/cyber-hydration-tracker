# Cyber Hydration Tracker

Tracker de hidratación con estética cyberpunk para un “piloto cibernético”.  
Cada “vaso” es un “refrigerante cibernético” y el sistema cambia de modo al alcanzar la meta.

## Tecnologías

- Vue 3 (Composition API, `<script setup>`)
- Vite
- Bootstrap (CSS por CDN)

## Cómo levantar el proyecto

```bash
npm install
npm run dev
```

## Decisiones técnicas

- Se usa `ref()` para el contador y la meta, ya que son valores simples que se modifican directamente.
- Los valores derivados (vasos restantes, porcentaje de progreso, estado de meta alcanzada) se calculan con `computed`, no se guardan en variables reactivas propias.
- El estilo “cyberpunk” se logra con clases dinámicas que cambian según si la meta fue alcanzada o no.
- Se priorizó la claridad del estado y los datos derivados sobre la complejidad visual.

## Enlace desplegado

(https://zakkdruzer.github.io/cyber-hydration-tracker/)