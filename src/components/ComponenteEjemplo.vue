<!-- src/components/App.vue -->
<template>
  <div class="app">
    <div class="container">
      <h1>Mi página con tema dinámico</h1>
      <p>Este es un ejemplo de tema usando CSS variables.</p>

      <div class="temas">
        <p>Selecciona un tema para tu página:</p>

        <select v-model="selectedTheme" @change="changeTheme">
          <option value="theme1">Verde Bandera</option>
          <option value="theme2">Verde Limón</option>
          <option value="theme3">Verde Agua</option>
        </select>
      </div>
    </div>
  </div>
</template>

<script setup>
import '../assets/theme.css'
import { ref, onMounted } from 'vue'

const selectedTheme = ref('theme1')

const changeTheme = () => {
  document.documentElement.dataset.theme = selectedTheme.value
  localStorage.setItem('theme', selectedTheme.value) // guardar elección
}

// Restaurar tema al recargar
onMounted(() => {
  const saved = localStorage.getItem('theme') || 'theme1'
  selectedTheme.value = saved
  document.documentElement.dataset.theme = saved
})
</script>

<style scoped>
.app {
  background-color: var(--color-primary);
  padding: 2rem;
  transition: background-color 0.3s, color 0.3s;
}

.container {
  background-color: var(--color-secondary);
  padding: 2rem;
  box-shadow: 0px 0px 15px var(--color-shadow);
  border-radius: 8px;
}

.temas {
  background-color: var(--color-tertiary);
  padding: 1rem;
  border-radius: 10px;
}

h1 {
  color: var(--color-text);
}

p {
  color: var(--color-plain-text);
  margin-bottom: 1rem;
}

select {
  background: var(--color-buttom);
  color: var(--color-secondary);
  border-color: var(--color-secondary);
  border-radius: 5px;
  padding: 0.5rem 1rem;
}
</style>
