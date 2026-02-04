<template>
  <div class="home-container">
    <a-scene>
      <a-box position="0 1.5 -5" rotation="0 45 0" color="#4CC3D9"></a-box>
      <a-sky color="#000000"></a-sky>
    </a-scene>
  </div>
</template>

<script setup lang="ts">
import 'aframe' // 引入 A-Frame
</script>

<style lang="scss" scoped>
.home-container {
  width: 100vw;
  height: 100vh;
  background-color: #fff;
}
</style>
