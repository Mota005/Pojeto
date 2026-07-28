<script setup>
import { ref } from 'vue'

const flippedCards = ref({})

const toggleFlip = (index) => {
  flippedCards.value[index] = !flippedCards.value[index]
}
</script>

<template>
  <div
    class="sushi-card"
    :class="{ 'is-flipped': flippedCards[2] }"
    @click="toggleFlip(2)"
  />
</template>