<script setup>
import { ref } from 'vue';
import Button from './components/Button.vue';
import Checkbox from './components/Checkbox.vue';

const isChecked = ref(false);
</script>

<template>
  <p class="text-red-500">Hello World</p>
  <Button>Done</Button>
  <Checkbox v-model="isChecked" />
  <p>Checked: {{ isChecked }}</p>
</template>

<style scoped></style>
