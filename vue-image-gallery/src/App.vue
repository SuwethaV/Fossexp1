<template>
  <div id="app">
    <h1>Vue.js Dynamic Image Gallery</h1>
    <Gallery />
  </div>
</template>

<script>
import Gallery from "./components/Gallery.vue";

export default {
  name: "App",
  components: { Gallery }
};
</script>

<style>
#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  padding: 20px;
  max-width: 900px;
  margin: auto;
}
</style>
