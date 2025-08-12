<template>
  <div class="gallery-container">
    <input
      type="text"
      v-model="searchQuery"
      placeholder="Search images..."
      class="search-box"
    />
    <div class="gallery">
      <ImageCard
        v-for="img in filteredImages"
        :key="img.id"
        :image="img"
        @image-clicked="showImageDetails"
      />
    </div>
  </div>
</template>

<script>
import ImageCard from "./ImageCard.vue";

export default {
  name: "ImageGallery",
  components: { ImageCard },
  data() {
    return {
      searchQuery: "",
      images: []
    };
  },
  computed: {
    filteredImages() {
      return this.images.filter(img =>
        img.title.toLowerCase().includes(this.searchQuery.toLowerCase())
      );
    }
  },
  methods: {
    showImageDetails(image) {
      alert(`You clicked on: ${image.title}`);
    },
    async fetchImages() {
      try {
        // Random page each time → new images on refresh
        const randomPage = Math.floor(Math.random() * 100) + 1;
        const res = await fetch(`https://picsum.photos/v2/list?page=${randomPage}&limit=15`);
        const data = await res.json();
        this.images = data.map((item, index) => ({
          id: index + 1,
          src: item.download_url,
          alt: item.author,
          title: item.author.split(" ")[0] // Using author's first name as title
        }));
      } catch (err) {
        console.error("Error fetching images:", err);
      }
    }
  },
  mounted() {
    this.fetchImages();
  }
};
</script>

<style scoped>
.gallery-container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 20px;
}

.search-box {
  display: block;
  margin: 0 auto 30px;
  padding: 10px 15px;
  width: 100%;
  max-width: 500px;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 16px;
}

.gallery {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
  gap: 20px;
  justify-items: center;
}

@media (max-width: 768px) {
  .gallery {
    grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
  }
}

@media (max-width: 480px) {
  .gallery {
    grid-template-columns: 1fr;
  }
}
</style>
