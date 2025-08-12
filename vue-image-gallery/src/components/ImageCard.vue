<template>
  <div class="image-card" @click="handleClick">
    <img :src="image.src" :alt="image.alt" />
    <p class="image-title">{{ image.title }}</p>
  </div>
</template>

<script>
export default {
  name: "ImageCard",
  props: {
    image: Object
  },
  methods: {
    handleClick() {
      this.$emit("image-clicked", this.image);
    }
  }
};
</script>

<style scoped>
.image-card {
  cursor: pointer;
  text-align: center;
  transition: transform 0.2s ease-in-out;
  width: 100%;
  max-width: 300px;
  background: white;
  border-radius: 8px;
  overflow: hidden;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}

.image-card:hover {
  transform: scale(1.03);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
}

img {
  width: 100%;
  height: 180px;
  object-fit: cover;
  display: block;
}

.image-title {
  margin: 10px 0;
  font-weight: 500;
  color: #2c3e50;
}
</style>
