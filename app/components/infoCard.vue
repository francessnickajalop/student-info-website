<template>
  <div class="info-card">
    <h2>{{ title }}</h2>
    <p>{{ description }}</p>
  </div>
</template>

<script setup>
defineProps({
  title: String,
  description: String
})
</script>

<style scoped>
.info-card {
  width: 100%;
  background-color: #F8EFF3;
  padding: 30px 25px;
  border-radius: 12px;
  text-align: center;
  border-left: 5px solid #C77F91;
}

.info-card h2 {
  color: #30252D;
  font-size: 25px;
  margin: 0 0 12px;
}

.info-card p {
  color: #665A62;
  font-size: 15px;
  line-height: 1.7;
  margin: 0;
}

@media (max-width: 480px) {
  .info-card {
    padding: 22px 18px;
  }

  .info-card h2 {
    font-size: 21px;
  }
}
</style>
