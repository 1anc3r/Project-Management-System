<!-- src/views/tools/components/MeetingMinutesGenerator.vue -->
<template>
  <div class="app-container">
    <iframe
      src="https://1anc3r.github.io/Meeting-Minutes-Generator/"
      frameborder="0"
      class="full-iframe"
    ></iframe>
  </div>
</template>

<style scoped>
.app-container {
  width: 100%;
  height: 100%;
  position: relative;
  overflow: hidden;
}
.full-iframe {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  border: none;
  display: block;
}
</style>