<template>
  <div class="detail">
    <h2>{{ item.uuid }}</h2>
    <ul>
    <li v-for="source in item.sources">
      <p>Label: {{ source.label }}</p>
      <p>Source: <a :href="source.source">{{ source.source }}</a></p>
    </li>
  </ul>

  </div>
</template>

<script setup>
const props = defineProps({
  item: { type: Object, required: true }
})
</script>