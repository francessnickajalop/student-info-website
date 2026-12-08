<template>
  <div class="student-card">
    <div class="student-icon">
      {{ name.charAt(0).toUpperCase() }}
    </div>

    <h3>{{ name }}</h3>

    <p class="course">{{ course }}</p>

    <span class="year">{{ year }}</span>

    <p class="email">{{ email }}</p>
  </div>
</template>

<script setup>
defineProps({
  name: {
    type: String,
    default: 'Student'
  },
  course: {
    type: String,
    default: 'Course not specified'
  },
  year: {
    type: String,
    default: 'Year not specified'
  },
  email: {
    type: String,
    default: 'No email provided'
  }
})
</script>

<style scoped>
.student-card {
  width: 100%;
  min-width: 0;
  background-color: white;
  padding: 30px 20px;
  border-radius: 12px;
  border: 1px solid #E7B6C5;
  text-align: center;
  box-shadow: 0 4px 12px rgba(48, 37, 45, 0.08);
  transition: 0.3s;
}

.student-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 6px 18px rgba(48, 37, 45, 0.15);
}

.student-icon {
  width: 75px;
  height: 75px;
  margin: 0 auto 15px;
  display: flex;
  justify-content: center;
  align-items: center;
  background-color: #E7B6C5;
  color: #30252D;
  border-radius: 50%;
  font-size: 30px;
  font-weight: bold;
}

.student-card h3 {
  color: #30252D;
  font-size: 19px;
  margin: 10px 0;
  overflow-wrap: anywhere;
}

.course {
  color: #666;
  font-size: 14px;
  margin: 8px 0;
}

.year {
  display: inline-block;
  background-color: #E7B6C5;
  color: #30252D;
  padding: 7px 15px;
  border-radius: 20px;
  font-size: 12px;
  margin: 10px 0;
}

.email {
  color: #C77F91;
  font-size: 13px;
  overflow-wrap: anywhere;
}
</style>
