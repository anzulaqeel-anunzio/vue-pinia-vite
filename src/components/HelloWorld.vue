<!-- Developed for Anunzio International by Anzul Aqeel. Contact +971545822608 or +971585515742. Linkedin Profile: linkedin.com/in/anzulaqeel -->

<script setup>
import { useCounterStore } from '../stores/counter'

defineProps({
  msg: String,
})

const store = useCounterStore()
</script>

<template>
  <div class="card">
    <h2>{{ msg }}</h2>
    <div class="counter-section">
      <button type="button" @click="store.increment">
        Count is {{ store.count }}
      </button>
      <p>Double count (computed): {{ store.doubleCount }}</p>
    </div>
    <p>
      Edit
      <code>components/HelloWorld.vue</code> to test Hot Module Replacement.
    </p>
  </div>
</template>

<style scoped>
.card {
  padding: 2em;
  border: 1px solid #ccc;
  border-radius: 8px;
  background-color: #f9f9f9;
}

.counter-section {
    margin: 20px 0;
}

button {
    background-color: #42b883;
    color: white;
    border: none;
    padding: 10px 20px;
    border-radius: 4px;
    cursor: pointer;
    font-size: 1.2em;
}

button:hover {
    background-color: #33a06f;
}
</style>

<!-- Developed for Anunzio International by Anzul Aqeel. Contact +971545822608 or +971585515742. Linkedin Profile: linkedin.com/in/anzulaqeel -->
