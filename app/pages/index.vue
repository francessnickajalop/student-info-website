<template>
  <div>
    <AppHeader />

    <main class="home-container">

      <section class="hero-section">
        <p class="welcome-label">WELCOME TO STUDENTHUB</p>

        <h1>
          Student Information
          <span>Website</span>
        </h1>

        <p class="hero-description">
          A simple website where you can view student names, courses, and year levels in one place.
        </p>

        <NuxtLink to="/students">
          <AppButton
            label="View Students"
            color="#C77F91"
          />
        </NuxtLink>
      </section>

      <section class="about-section">
        <InfoCard
          title="About Our Website"
          description="StudentHub provides an easy way to view and access basic student information in one organized platform."
        />
      </section>

    </main>

    <AppFooter />
  </div>
</template>

<style scoped>
.home-container {
  width: 100%;
  max-width: 1400px;
  margin: 0 auto;
  padding: 0 6%;
}

.hero-section {
  min-height: 430px;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  text-align: center;
  padding: 65px 20px;
}

.welcome-label {
  color: #C77F91;
  font-size: 13px;
  font-weight: bold;
  letter-spacing: 3px;
  margin-bottom: 15px;
}

.hero-section h1 {
  color: #30252D;
  font-size: clamp(32px, 5vw, 52px);
  line-height: 1.2;
  margin: 0 0 20px;
}

.hero-section h1 span {
  color: #C77F91;
}

.hero-description {
  max-width: 600px;
  color: #665A62;
  font-size: 16px;
  line-height: 1.8;
  margin-bottom: 25px;
}

.about-section {
  max-width: 850px;
  margin: 0 auto 60px;
}

@media (max-width: 480px) {
  .home-container {
    padding: 0 5%;
  }

  .hero-section {
    min-height: 380px;
    padding: 45px 5px;
  }

  .hero-description {
    font-size: 14px;
  }
}
</style>
