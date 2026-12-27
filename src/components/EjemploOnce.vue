
<script setup lang="ts">
import p5 from 'p5';
import { useP5 } from '../composables/useP5';
import { onMounted } from 'vue';

// Al hacer clic se crearán flores de colores diferentes,
// sencillas en base a círculos. Estas también cambiarán de tamaño
// continuamente como un latido.

const { continens } = useP5((p: p5) => {

  const flores: { x: number, y: number, color: p5.Color }[] = [];

  p.setup = () => {
    p.createCanvas(800, 600);
  };

  p.draw = () => {
    p.background(40, 40, 55);

    for (const flor of flores) {
      const tamaño = 20 + Math.sin(p.frameCount * 0.05) * 4;

      p.noStroke();
      p.fill(flor.color);

      // Pétalos
      p.circle(flor.x - tamaño, flor.y, tamaño);
      p.circle(flor.x + tamaño, flor.y, tamaño);
      p.circle(flor.x, flor.y - tamaño, tamaño);
      p.circle(flor.x, flor.y + tamaño, tamaño);

      // Centro
      p.fill(255, 230, 150);
      p.circle(flor.x, flor.y, tamaño);
    }
  };

  p.mousePressed = () => {
    if (p.mouseX < 0 || p.mouseX > p.width ||
        p.mouseY < 0 || p.mouseY > p.height) return;

    flores.push({
      x: p.mouseX,
      y: p.mouseY,
      color: p.color(
        p.random(100, 255),
        p.random(100, 255),
        p.random(100, 255)
      )
    });
  };
});

onMounted(() => {
  if (continens.value) {
    continens.value.style.boxShadow = '2px 2px 10px rgba(0, 0, 0, 0.15)';
  }
});
</script>

<template>
  <div class="flex flex-col items-center mt-6 gap-4">
    <div class="w-fit" ref="continens"></div>
    <p class="text-sm text-gray-500">
      Haz clic para crear flores de colores.
    </p>
  </div>
</template>
