<script setup lang='ts'>
const isSpeaking = ref(false)
const handleKeydown = (e: KeyboardEvent) => {
  if (e.key === 'e' || e.key === 'E') {
    isSpeaking.value = true
  }
}

const handleKeyup = (e: KeyboardEvent) => {
  if (e.key === 'e' || e.key === 'E') {
    isSpeaking.value = false
  }
}

onMounted(() => {
  window.addEventListener('keydown', handleKeydown)
  window.addEventListener('keyup', handleKeyup)
})

onUnmounted(() => {
  window.removeEventListener('keydown', handleKeydown)
  window.removeEventListener('keyup', handleKeyup)
})
</script>
<template>
  <div>
    <p>Accueil</p>
    <p><nuxt-link :to="{name: 'overlay'}">Overlay</nuxt-link></p>
  </div>
</template>
<style scoped></style>