<script setup>
import { ref } from 'vue'

const defaultStyle = "color:black; font-size:1em;"

// reactive state
const counter = ref(0)
const style = ref(defaultStyle)

// properties
const props = defineProps(['title', 'subtitle'])

function setStyle() {
  if (counter.value == 0) {
    style.value = defaultStyle
  }
  else if (counter.value > 0) {
    style.value = "color:green; font-size:" + (counter.value+1) + "em;"
  }
  else if (counter.value < 0) {
    style.value = "color:red; font-size:" + (Math.abs(counter.value)+1) + "em;"
  }
}

function increment() {
  counter.value++
  setStyle()
}

function decrement() {
  counter.value--
  setStyle()
}
</script>

<template>
  <h1>{{ title }}</h1>
  <h2>{{ subtitle }}</h2>
  <button @click="decrement">-</button>
  <span :style="style">{{ counter }}</span>
  <button @click="increment">+</button>
</template>