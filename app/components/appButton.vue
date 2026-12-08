<template>
  <button
    class="app-button"
    :style="{ backgroundColor: color }"
  >
    {{ label }}
  </button>
</template>

<script setup>
defineProps({
  label: {
    type: String,
    default: 'Click Me'
  },
  color: {
    type: String,
    default: '#C77F91'
  }
})
</script>

<style scoped>
.app-button {
  color: white;
  padding: 13px 28px;
  border: none;
  border-radius: 6px;
  font-size: 15px;
  font-weight: bold;
  cursor: pointer;
  transition: 0.3s;
}

.app-button:hover {
  opacity: 0.85;
  transform: translateY(-2px);
}
</style>
