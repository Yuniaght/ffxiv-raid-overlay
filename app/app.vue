<script setup lang="ts">
const {public: {directusUrl: directusUrl}} = useRuntimeConfig();

useHead({
  title: "",
  htmlAttrs: { lang: 'fr' },
  meta: [
    { name: 'description', content: "" }
  ],
  link: [
    { rel: 'icon', type: 'image/x-icon', href: '/favicon.png' },
    { rel: 'preload', as: 'style', href: '/css/font.css' },
    { rel: 'stylesheet', href: '/css/font.css' },
    { rel: 'preload', as: 'font', type: 'font/otf', href: '/fonts/TrajanColor-Concept.otf', crossorigin: 'anonymous' },
  ],
})
</script>
<template>
  <div>
    <NuxtRouteAnnouncer />
    <NuxtPage />
  </div>
</template>
