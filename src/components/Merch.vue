<template>
  <div id="merch" class="subPage">
    <div class="close-box clickable" @click="hideSubpage">x</div>
    <div class="text">
      <div class="subpage-title">Merch</div>
      <p class="merch-description">
        A limited number of Tallinnfilm T-shirts are available. <br> The
        <span class="rus">A3a3a3a!</span> audio CD is also available to order.
      </p>
      <div class="merch-items">
        <figure>
          <img :src="tshirtImage" alt="Tallinnfilm T-shirt" />
        </figure>
        <figure>
          <img :src="cdImage" alt="A3a3a3a! audio CD" />
        </figure>
      </div>
      <a class="merch-link" href="https://tallinnfilm.bandcamp.com/merch" target="_blank" rel="noopener noreferrer">
        More info and ordering on Bandcamp
      </a>
    </div>
  </div>
</template>

<script>
import cdImage from '../assets/img/merch/cd.png'
import tshirtImage from '../assets/img/merch/tshirt.png'

export default {
  data() {
    return {
      cdImage,
      tshirtImage,
    }
  },
  methods: {
    hideSubpage() {
      this.$emit('hide-subpage')
    },
  },
}
</script>

<style scoped>
.merch-description {
  max-width: 42em;
}

.merch-items {
  display: flex;
  flex-wrap: wrap;
  gap: 24px;
  margin: 24px 0;
}

.merch-items figure {
  width: min(220px, 100%);
  margin: 0;
}

.merch-items img {
  display: block;
  width: 100%;
  height: 220px;
  object-fit: contain;
}

.merch-items figcaption {
  margin-top: 8px;
}

.merch-link {
  display: inline-block;
  margin-top: 8px;
}
</style>