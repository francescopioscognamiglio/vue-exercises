<script>
const defaultStyle = "color:black; font-size:1em;"

export default {
  data() {
    return {
      counter: 0,
      style: defaultStyle
    }
  },
  methods: {
    setStyle() {
      if (this.counter == 0) {
        this.style = defaultStyle
      }
      else if (this.counter > 0) {
        this.style = "color:green; font-size:" + (this.counter+1) + "em;"
      }
      else if (this.counter < 0) {
        this.style = "color:red; font-size:" + (Math.abs(this.counter)+1) + "em;"
      }
    },
    increment() {
      this.counter++
      this.setStyle()
    },
    decrement() {
      this.counter--
      this.setStyle()
    }
  },
  props: ['title', 'subtitle']
}
</script>

<template>
  <h1>{{ title }}</h1>
  <h2>{{ subtitle }}</h2>
  <button disabled="" @click="decrement">-</button>
  <span :style="style">{{ counter }}</span>
  <button @click="increment">+</button>
</template>