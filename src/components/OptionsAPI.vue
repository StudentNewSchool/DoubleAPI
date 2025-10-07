<script>
export default {
  name: 'OptionsCounter',
  data() {
    return {
      count: 0
    }
  },
  methods: {
    increment() {
      this.count++
    }
  }
}
</script>

<template>
  <div class="form-box">
    <h3>Options API Counter</h3>
    <p class="count-display">Count: <span>{{ count }}</span></p>
    <button @click="increment">+ Add</button>
  </div>
</template>

<style scoped>
.form-box {
  background: #f9f9f9;
  border: 1px solid #dcdcdc;
  padding: 25px 30px;
  border-radius: 10px;
  max-width: 320px;
  margin: 20px auto;
  box-shadow: 0 4px 12px rgb(0 0 0 / 0.1);
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  text-align: center;
}

h3 {
  color: #35495e;
  margin-bottom: 20px;
  font-weight: 700;
}

.count-display {
  font-size: 1.5rem;
  font-weight: 600;
  margin-bottom: 25px;
  color: #333;
}

.count-display span {
  color: #35495e;
}

button {
  width: 100%;
  padding: 12px 0;
  background-color: #35495e;
  color: white;
  border: none;
  border-radius: 8px;
  font-weight: 700;
  font-size: 1.2rem;
  cursor: pointer;
  transition: background-color 0.3s ease;
}

button:hover {
  background-color: #000000;
}
</style>
