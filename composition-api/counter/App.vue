<script>
import Counter from './Counter.vue'

export default {
  components: {
    Counter
  },
  data() {
    return {
      courses: ['math', 'cyber', 'geometry'],
      newCourse: ""
    }
  },
  methods: {
    addCourse() {
      if (this.newCourse != "") {
        this.courses.push(this.newCourse)
      }
      this.newCourse = ""
    }
  }
}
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
    <input v-model="newCourse" placeholder="new course name"></input>
    <button @click="addCourse">ADD</button>
  </div>
</template>