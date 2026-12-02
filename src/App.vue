<script setup lang="ts">
import { onMounted, ref } from 'vue'

import { supabase } from './lib/supabaseClient'

type Autos = {
  id: number
  marca: string
  modelo: string
  precio: number
}

const autos = ref<Autos[]>([])
const error = ref<string | null>(null)

async function getAutos() {
  const { data, error: fetchError } = await supabase.from('autos').select()

  if (fetchError) {
    error.value = fetchError.message
    return
  }

  autos.value = data
}

onMounted(() => {
  getAutos()
})
</script>

<template>
  <p v-if="error">Error loading autos: {{ error }}</p>
  <ul v-else>
    <li v-for="auto in autos" :key="auto.id">
      {{ auto.marca }} {{ auto.modelo }} - ${{ auto.precio }}
    </li>
  </ul>
</template>