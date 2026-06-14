<template>
  <div>
    <NavigationComponent></NavigationComponent>

    <div v-for="(name, index) in classes" :key="index">
      <ClassInfoComponent :className="name"></ClassInfoComponent>
    </div>

    <ClassInfoComponent :className="'reactjs'"></ClassInfoComponent>

    <h1>Hello world {{ name }}</h1>

    <p v-if="professor">User is professor</p>
    <p v-else>User is not professor</p>

    <p v-if="age >= 18">User is 18+</p>
    <p v-else>User is not 18+</p>

    <ol>
      <li v-on:click="deleteClass(singleClass)" v-for="singleClass in classes" :key="singleClass">
        {{ singleClass }}
      </li>
    </ol>

    <form @submit.prevent>
      <input v-model="name" type="text" placeholder="Unesite vase ime" />
    </form>
  </div>
</template>

<script>
import NavigationComponent from './components/Navigation.vue'
import ClassInfoComponent from './components/classInfo.vue'

export default {
  components: {
    NavigationComponent,
    ClassInfoComponent
  },
  data() {
    return {
      name: "Toma",
      professor: true,
      age: 31,
      classes: [
        'Java Script', 'VueJS', 'React', 'NodeJs'
      ],
      disabledClassButton: true,
    }
  },
  methods: {
    changeUserType() {
      this.professor = !this.professor;
    },
    deleteClass(name) {
      const index = this.classes.indexOf(name);
      this.classes.splice(index, 1);
    },
    addClass() {
      const className = this.$refs.classInputName.value;
      this.classes.push(className);
    }
  }
}
</script>