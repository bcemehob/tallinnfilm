<template>
  <div id="news" class="subPage">
    <div class="close-box clickable" @click="hideSubpage">x</div>
    <div class="text">
      <div class="subpage-title">News</div>
      <ul class="inline-list">
        <li>On Nov 1, 2026 the LP <span class="rus">"A3a3a3a!"</span> has been released by Tallinnfilm.</li>
        <li class="clickable external-link more-info">
          <a href="a3a3a3a">More info</a>
        </li>
        <li>On Sept 6, 2023 the EP <span class="rus">"В Доме Напротив"</span> (In The Opposite House) has been released by Tallinnfilm.</li>
        <li class="clickable external-link spotify">
          <a href="https://open.spotify.com/album/46PuKuMG6XE5pJwZ390ZmH?si=jS5WqXSGRASjLEW0laGUGQ" target="_blank">Spotify</a>
        </li>
        <li class="clickable external-link yt-music">
          <a href="https://www.youtube.com/playlist?list=OLAK5uy_n5c0cU21BBrWzST7lVTOLsOrMsugqS1w0" target="_blank">YT Music</a>
        </li>
        <li class="clickable external-link bandcamp">
          <a href="https://tallinnfilm.bandcamp.com/album/-" target="_blank">Bandcamp</a>
        </li>
        <li class="clickable external-link apple-music">
          <a href="https://music.apple.com/us/album/в-доме-напротив-ep/1705938194" target="_blank">Apple Music</a>
        </li>
        <li class="clickable external-link amazon-music">
          <a href="https://music.amazon.com.mx/albums/B0CHBMSSYY" target="_blank">Amazon Music</a>
        </li>
        <li class="clickable external-link deezer">
          <a href="https://www.deezer.com/en/album/484768865" target="_blank">Deezer</a>
        </li>
      </ul>
    </div>
  </div>
</template>

<script setup>
const emit = defineEmits(['hide-subpage'])

function hideSubpage() {
  emit('hide-subpage')
}
</script>

<style scoped>
.more-info {
  position: relative;
  background: none;
  padding-left: 35px;
}

.more-info::before {
  position: absolute;
  left: 0;
  top: 50%;
  width: 21px;
  height: 21px;
  border: 1.5px solid currentColor;
  border-radius: 50%;
  content: "";
  background:
    radial-gradient(circle, currentColor 0 1px, transparent 1.5px),
    radial-gradient(circle, transparent 0 4px, currentColor 4.5px 5px, transparent 5.5px),
    radial-gradient(circle, transparent 0 8px, currentColor 8.5px 9px, transparent 9.5px);
  transform: translateY(-50%);
}

.more-info::after {
  position: absolute;
  left: 3px;
  top: 50%;
  width: 15px;
  height: 15px;
  border-radius: 50%;
  content: "";
  background: conic-gradient(
    from 25deg,
    transparent 0deg 35deg,
    color-mix(in srgb, currentColor 35%, transparent) 45deg 65deg,
    transparent 75deg 360deg
  );
  transform: translateY(-50%);
}
</style>
