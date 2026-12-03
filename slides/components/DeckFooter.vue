<script setup>
import { useSlideContext } from '@slidev/client'

const { $slidev } = useSlideContext()
</script>

<template>
  <div class="deck-footer">
    <span>Evaluación N° 2 · Tópicos Emergentes en Ingeniería de Software</span>
    <span>{{ $slidev.nav.currentPage }}</span>
  </div>
</template>
