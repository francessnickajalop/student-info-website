<template>
  <div>
    <AppHeader />

    <main class="students-container">

      <section class="student-section">

        <InfoCard
          title="Student Information"
          description="Below are the profiles of our registered students, including their courses and year levels."
        />

        <div class="student-grid">

          <StudentCard
            name="Fregy Rose Mantalaba"
            course="BS Education"
            year="2nd Year"
            email="fregy@example.com"
          />

          <StudentCard
            name="Elymark Pacot"
            course="BS Political Science"
            year="3rd Year"
            email="elymark@example.com"
          />

          <StudentCard
            name="Dave Sapatalo"
            course="BS Information Technology"
            year="1st Year"
            email="dave@example.com"
          />

        </div>

      </section>

      <div class="back-button">
        <NuxtLink to="/">
          <AppButton
            label="Back to Home"
            color="#30252D"
          />
        </NuxtLink>
      </div>

    </main>

    <AppFooter />
  </div>
</template>

<style scoped>
.students-container {
  width: 100%;
  max-width: 1400px;
  margin: 0 auto;
  padding: 35px 5%;
}

.student-section {
  width: 100%;
  margin: 0 auto;
}

.student-section :deep(.info-card) {
  margin-bottom: 25px;
}

.student-grid {
  width: 100%;
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 25px;
}

.back-button {
  text-align: center;
  margin: 30px 0 10px;
}

@media (max-width: 900px) {
  .student-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 20px;
  }
}

@media (max-width: 600px) {
  .students-container {
    padding: 25px 5%;
  }

  .student-grid {
    grid-template-columns: 1fr;
    gap: 18px;
  }

  .student-section :deep(.info-card) {
    margin-bottom: 20px;
  }

  .back-button {
    margin-top: 25px;
  }
}
</style>
