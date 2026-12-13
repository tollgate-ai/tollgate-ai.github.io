<script setup lang="ts">
import { computed, ref } from 'vue'
import { ExternalLink, ZoomIn, ZoomOut } from 'lucide-vue-next'

const props = defineProps<{ light: string, dark: string, title: string }>()
const lightMode = ref(false)
const enlarged = ref(false)
const source = computed(() => lightMode.value ? props.light : props.dark)
</script>

<template>
  <figure class="m-0 overflow-hidden rounded-2xl border border-border bg-card">
    <figcaption class="flex flex-wrap items-center justify-between gap-3 border-b border-border p-4 text-sm">
      <div class="inline-flex gap-1 rounded-lg bg-background p-1" role="group" aria-label="Diagram theme">
        <button v-for="mode in ['Dark', 'Light']" :key="mode"
          :aria-pressed="lightMode === (mode === 'Light')"
          class="cursor-pointer rounded-md px-4 py-2 text-muted-foreground aria-pressed:bg-border aria-pressed:text-foreground"
          @click="lightMode = mode === 'Light'">{{ mode }}</button>
      </div>
      <div class="flex items-center gap-5">
        <button class="flex cursor-pointer items-center gap-2 py-2" :aria-pressed="enlarged" @click="enlarged = !enlarged">
          <component :is="enlarged ? ZoomOut : ZoomIn" class="size-4" aria-hidden="true" />
          {{ enlarged ? 'Fit' : 'Enlarge' }}
        </button>
        <a :href="source" class="flex items-center gap-2 py-2" target="_blank" rel="noopener">
          Open SVG <ExternalLink class="size-4" aria-hidden="true" />
        </a>
      </div>
    </figcaption>
    <div class="overflow-auto" tabindex="0" :aria-label="title" role="region">
      <object :key="source" :data="source" :aria-label="title" type="image/svg+xml"
        class="block w-full" :class="enlarged ? 'min-w-[1450px]' : ''">
        <a :href="source">{{ title }}</a>
      </object>
    </div>
  </figure>
</template>
