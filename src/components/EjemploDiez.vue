
<script setup lang="ts">
import p5 from 'p5';
import { useP5 } from '../composables/useP5';
import { onMounted } from 'vue';

const { continens } = useP5((p: p5) => {

  const palabras = [
    'Con',
    'este',
    'vaivén',
    'finaliza',
    'el',
    'curso',
    'de',
    'Apps',
    'y',
    'arte',
    'multimedia'
  ]

  let indice = 0
  let posicionX = 0
  let anchoPalabra = 0
  let direccion = 1

  const velocidad = 11
  const texto = 90

  let tiempoFinal = 0

  p.setup = () => {
    p.createCanvas(800, 600)

    p.textAlign(p.LEFT, p.CENTER)
    p.textSize(texto)

    anchoPalabra = p.textWidth(palabras[indice])
    posicionX = 0
  }

  p.draw = () => {
    p.background(130)

    p.fill(255)
    p.noStroke()

    if (indice < palabras.length) {

      p.text(palabras[indice], posicionX, p.height / 2)

      posicionX += velocidad * direccion

      if (direccion === 1 && posicionX >= p.width - anchoPalabra) {

        posicionX = p.width - anchoPalabra

        indice++
        direccion = -1

      }

      else if (direccion === -1 && posicionX <= 0) {

        posicionX = 0

        indice++
        direccion = 1

      }

      if (indice < palabras.length) {

        anchoPalabra = p.textWidth(palabras[indice])

      } else {

        tiempoFinal = p.millis()
      }

    }
    else {

      p.push()

      p.translate(p.width / 2, p.height / 2)

      p.rotate((p.millis() - tiempoFinal) / 200)

      p.textAlign(p.CENTER, p.CENTER)
      p.textSize(texto)

      p.text('Hasta pronto', 0, 0)

      p.pop()

      if (p.millis() - tiempoFinal > 5000) {

        indice = 0
        direccion = 1
        posicionX = 0
        anchoPalabra = p.textWidth(palabras[indice])

      }
    }
  }

  p.mousePressed = () => {
    if (
      p.mouseX < 0 ||
      p.mouseX > p.width ||
      p.mouseY < 0 ||
      p.mouseY > p.height
    ) return;
  }

});

onMounted(() => {
  if (continens.value) {
    continens.value.style.boxShadow =
      '2px 2px 10px rgba(0, 0, 0, 0.15)'
  }
})

</script>

<template>
  <div class="flex justify-center mt-6">
    <div class="w-fit" ref="continens"></div>
  </div>
</template>

<style scoped>

</style>
