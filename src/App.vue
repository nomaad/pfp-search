<script setup lang="ts">
import { ref } from 'vue'
import axios from 'axios'
import SearchBar from './components/SearchBar.vue'
import SearchResults from './components/SearchResults.vue'
import DetailView from './components/PersonDetails.vue'

const results = ref([])
const selectedPerson = ref<Record<string, any> | null>(null)

async function handleSearch(query: string) {
  selectedPerson.value = null // clear detail
  if (!query.trim()) return
  try {
    const response = await axios.get(`https://pfp-api.acdh-ch-dev.oeaw.ac.at/persons`, {
      params: {
        label: query,
        page: 1,
        size: 100,
        order_by: "label"
      }
    })
    results.value = response.data.items
  } catch (error) {
    console.error(error)
  }
}

function handleSelect(person: object) {
  selectedPerson.value = person
}
</script>

<template>
  <div class="app">
    <div class="min-h-screen py-8 flex justify-center">
      <div class="max-w-5xl mx-autoshadow rounded-xl p-6 space-y-6">
        <h1 class="text-xl font-bold">Prosopographical Research Platform (PFP)
          
        </h1>
        <SearchBar @search="handleSearch" />
        <DetailView v-if="selectedPerson" :item="selectedPerson" />
        <SearchResults :results="results" @select="handleSelect" />
      </div>
    </div>
  </div>
</template>