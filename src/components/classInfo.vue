<template>
  <p v-if="courseInfo[className.toLowerCase()]">Details: {{ className }} - {{ courseInfo[className.toLowerCase()].price }}&euro;</p>
  <p v-else>Ovaj program nema informacije </p>
</template>

<script>
export default {
  name: "classInfoComponent",
  props: {
    className: {
      type: String,
      required: true,
    }
  },
  data() {
    return {
      courseInfo: {
        reactjs: {
          price: 350,
          length: "3 months",
          numberOfLectures: 24,
        },
        javascript: {
          price: 350,
          length: "3 months",
          numberOfLectures: 24,
        },
        vuejs: {
          price: 350,
          length: "3 months",
          numberOfLectures: 24,
        },
        nodejs: {
          price: 350,
          length: "3 months",
          numberOfLectures: 24,
        },
      }
    }
  }
}
</script>