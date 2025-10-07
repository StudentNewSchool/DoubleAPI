<!-- <script setup>
import HelloWorld from './components/HelloWorld.vue'
import TheWelcome from './components/TheWelcome.vue'
</script>

<template>
  <header>
    <img alt="Vue logo" class="logo" src="./assets/logo.svg" width="125" height="125" />

    <div class="wrapper">
      <HelloWorld msg="You did it!" />
    </div>
  </header>

  <main>
    <TheWelcome />
  </main>
</template>

<style scoped>
header {
  line-height: 1.5;
}

.logo {
  display: block;
  margin: 0 auto 2rem;
}

@media (min-width: 1024px) {
  header {
    display: flex;
    place-items: center;
    padding-right: calc(var(--section-gap) / 2);
  }

  .logo {
    margin: 0 2rem 0 0;
  }

  header .wrapper {
    display: flex;
    place-items: flex-start;
    flex-wrap: wrap;
  }
}
</style> -->

<script setup>
import CompositionAPI from './components/CompositionAPI.vue'
import OptionsAPI from './components/OptionsAPI.vue'
</script>

<template>
  <div class="app-container">
    <h1>API APPLICATION</h1>

    <section>
      <CompositionAPI />
    </section>

    <section>
      <OptionsAPI />
    </section>
  </div>
</template>

<style scoped>
.app-container {
  max-width: 720px;
  margin: 50px auto;
  padding: 0 15px;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  text-align: center;
}

h1 {
  color: #42b983;
  font-weight: 900;
  font-size: 2.5rem;
  margin-bottom: 40px;
}

section {
  margin-bottom: 40px;
}
</style>
