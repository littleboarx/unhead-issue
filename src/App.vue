<script setup>
import HelloWorld from './components/HelloWorld.vue';
import { useSeoMeta } from '@unhead/vue';
import Comp1 from "./components/Comp1.vue";
import Comp2 from "./components/Comp2.vue";
import {ref} from "vue";

useSeoMeta({
  title: 'Hello Vue SPA',
  description: 'meta description',
});
const comp1Show = ref(true)
const comp2Show = ref(false)
</script>

<template>
  <div>
    <a href="https://vite.dev" target="_blank">
      <img src="/vite.svg" class="logo" alt="Vite logo" />
    </a>
    <a href="https://vuejs.org/" target="_blank">
      <img src="./assets/vue.svg" class="logo vue" alt="Vue logo" />
    </a>
    <a href="https://unhead.unjs.io/" target="_blank">
      <img src="./assets/unhead.svg" class="logo unhead" alt="Unhead logo" />
    </a>
  </div>
    <button @click="comp1Show =  !comp1Show">Comp1 visibility : {{comp1Show}} click to switch</button>
    <button @click="comp2Show =  !comp2Show">Comp2 visibility : {{comp2Show}} click to switch</button>
  <HelloWorld msg="Vite + Vue + Unhead" />
    <Comp1 v-if="comp1Show"/>
    <Comp2 v-if="comp2Show"/>
</template>

<style scoped>
.logo {
  height: 6em;
  padding: 1.5em;
  will-change: filter;
  transition: filter 300ms;
}
.logo:hover {
  filter: drop-shadow(0 0 2em #646cffaa);
}
.logo.vue:hover {
  filter: drop-shadow(0 0 2em #42b883aa);
}
.logo.unhead:hover {
  filter: drop-shadow(0 0 2em #fac32caa);
}
</style>
