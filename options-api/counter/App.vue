<script setup>
import Counter from './Counter.vue'
import { ref } from 'vue'

const courses = ref(['math', 'cyber', 'geometry'])
</script>

<template>
  <h1>Hello World!</h1>
  <h2>My counters are coming ...</h2>
  <div>
    <Counter title="My first counter: "></Counter>
  </div>
  <div>
    <Counter title="My second counter: " subtitle="(Yes this is the second counter)"></Counter>
  </div>
  <hr></hr>
  <h1>Rooms entry/exit</h1>
  <div>
    <Counter v-for="course in courses" :title="course"></Counter>
  </div>
</template>