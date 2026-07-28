<script setup>
import { ref } from 'vue'

// 1. A tua variável reativa que começa fechada (false)
const isOpen = ref(false)

// 2. A tua função que inverte entre aberto e fechado
const toggleOpen = () => {
  isOpen.value = !isOpen.value
}
</script>

<template>
  <div class="duvida-card">
    
    <!-- O Botão/Pergunta onde o utilizador clica -->
    <button @click="toggleOpen" class="btn-pergunta">
      Ver Resposta <span>{{ isOpen ? '▲' : '▼' }}</span>
    </button>

    <!-- O Texto da resposta que só aparece se isOpen for verdadeiro -->
    <p v-if="isOpen" class="resposta-texto">
      A animação inclui pinturas faciais e balões!
    </p>

  </div>
</template>

<style scoped>
.duvida-card {
  max-width: 400px;
  background-color: #faf6ff;
  padding: 16px;
  border-radius: 12px;
  border: 1px solid #e8dbff;
}

.btn-pergunta {
  width: 100%;
  display: flex;
  justify-content: space-between;
  background: none;
  border: none;
  font-weight: 700;
  color: #2c3e50;
  cursor: pointer;
}

.resposta-texto {
  margin-top: 12px;
  color: #606f7b;
}
</style>