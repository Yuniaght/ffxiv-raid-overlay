<script setup lang='ts'>
const clientID = "1533826878224204048" as string
let socket = null

onMounted(() => {
  console.log('Connecting to Discord...')


  // Connect to the local RPC server
  socket = new WebSocket(`ws://127.0.0.1:6463/?v=1&client_id=${clientID}`)

  socket.onopen = () => {
    console.log('WebSocket Connected!')
    
    // Subscribe to speaking events
    socket.send(JSON.stringify({
      cmd: 'SUBSCRIBE',
      evt: 'SPEAKING_START',
      nonce: crypto.randomUUID()
    }))
    
    socket.send(JSON.stringify({
      cmd: 'SUBSCRIBE',
      evt: 'SPEAKING_STOP',
      nonce: crypto.randomUUID()
    }))
  }

  socket.onmessage = (event) => {
    const data = JSON.parse(event.data)
    console.log('Discord Event:', data) // Watch this in your browser console!
  }
  socket.onerror = (error) => {
    console.error('WebSocket Error. Is Discord running?', error)
  }
})

// Clean up the connection if you leave the page
onUnmounted(() => {
  if (socket) socket.close()
})
</script>
<template>
<div>
  test

</div>
</template>
<style scoped></style>