<template>
  <header class="header">
    <div class="nav-container">
      <h2 class="logo">StudentHub</h2>

      <nav>
        <NuxtLink to="/">Home</NuxtLink>
        <NuxtLink to="/students">Students</NuxtLink>
      </nav>
    </div>
  </header>
</template>

<style scoped>
.header {
  width: 100%;
  background-color: #30252D;
  padding: 18px 6%;
  color: white;
}

.nav-container {
  width: 100%;
  max-width: 1400px;
  margin: 0 auto;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.logo {
  font-size: 23px;
  font-weight: bold;
  margin: 0;
  color: #E7B6C5;
}

nav {
  display: flex;
  align-items: center;
  gap: 30px;
}

nav a {
  color: white;
  font-size: 15px;
  transition: 0.3s;
}

nav a:hover,
nav a.router-link-active {
  color: #E7B6C5;
}

@media (max-width: 480px) {
  .header {
    padding: 18px 5%;
  }

  .logo {
    font-size: 19px;
  }

  nav {
    gap: 15px;
  }

  nav a {
    font-size: 13px;
  }
}
</style>
