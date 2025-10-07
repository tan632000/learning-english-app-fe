<script setup>
import { ref, onMounted } from 'vue';

const message = ref('Loading...');
const apiUrl = `${import.meta.env.VITE_API_BASE_URL}/api/test`;

onMounted(async () => {
  try {
    const response = await fetch(apiUrl);
    const data = await response.json();
    message.value = data.message;
  } catch (error) {
    console.error('Failed to fetch from backend:', error);
    message.value = 'Failed to connect to backend.';
  }
});
</script>

<template>
  <header>
    <h1>English Learning Website</h1>
    <p>
      Message from Backend: <strong>{{ message }}</strong>
    </p>
  </header>
</template>

<style scoped>
/* Thêm một chút style cho đẹp */
header {
  text-align: center;
  padding: 50px;
  font-family: sans-serif;
}
</style>

