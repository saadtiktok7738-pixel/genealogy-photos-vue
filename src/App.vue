<script setup>
import FaceSeekWidget from "./components/FaceSeekWidget.vue";
const ref = import.meta.env.VITE_FACESEEK_REF || "YOURCODE";
</script>

<template>
  <main class="page">
    <h1>Who is in this old photo?</h1>
    <p>Tips for tracing family photos online, and a tool for finding related pictures.</p>
    <FaceSeekWidget kind="face" :ref-code="ref" />
    <p><small>Old photos match poorly; treat results as hints.</small></p>
  </main>
</template>

<style>
.page { max-width: 720px; margin: 2rem auto; padding: 0 1rem; font: 16px/1.6 system-ui, sans-serif; }
</style>
