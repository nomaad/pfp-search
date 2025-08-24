<script setup lang="ts">

interface Person {
  uuid: string
  label: string
  sources: Array<Source>
}

interface Source {
  source: string
  label: string
}

defineProps({
  results: { type: Array<Person>, default: () => [] },
})

</script>

<template>
  <div class="overflow-x-auto bg-white dark:bg-black">
    <table class="min-w-full divide-y-2 divide-gray-200 dark:divide-gray-700 text-sm">
      <thead class="ltr:text-left rtl:text-right">
        <tr class="*:font-medium *:text-gray-900 dark:*:text-white">
          <th class="px-3 py-2">UUID</th>
          <th class="px-3 py-2">Label (first)</th>
          <th class="px-3 py-2">Sources</th>
        </tr>
      </thead>
  
      <tbody class="divide-y divide-gray-200 *:even:bg-gray-50 dark:divide-gray-700 dark:*:even:bg-gray-800">
        <tr v-for="item in results" :key="item.uuid" class="*:text-gray-900 *:first:font-medium dark:*:text-white">
          <td class="px-3 py-2">{{ item.uuid.replace('https://pfp-api.acdh-ch-dev.oeaw.ac.at/person/', '') }}</td>
          <td class="px-3 py-2">{{ item.sources[0].label }}</td>
          <td class="px-3 py-2">
            <ul class="text-xs list-disc" v-for="src in item.sources" :key="src.source">
              <li>{{ src.label }} (<a :href="src.source" target="_blank">{{ src.source }}</a>)</li>
            </ul>
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</template>