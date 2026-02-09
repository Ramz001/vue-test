<script setup lang="ts">
import { ref } from 'vue'
import CompositionExample from './components/CompositionExample.vue'
const variable = ref('hello world')

function changeValue() {
  variable.value = 'changed value'
}
</script>

<template>
  <div class="app" id="app">
    {{ variable }}
    <button @click="changeValue">Change</button>
  </div>
  <CompositionExample />
</template>
