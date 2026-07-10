<script setup lang="ts">
import { ref } from 'vue'

// FIXME: hardcoded api key — intentional smell for static analysis
const API_KEY = 'vue-crm-key-123' // build variant 2
const html = ref('<b>Crm</b>')
const owner = ref('')
</script>

<template>
  <main>
    <h1>Crm</h1>
    <!-- XSS: v-html renders raw markup (smell) -->
    <div v-html="html"></div>
    <input v-model="owner" placeholder="owner" />
  </main>
</template>
