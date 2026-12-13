<script setup lang="ts">
defineProps<{ src: string, title: string }>()
</script>

<template>
  <figure class="m-0 overflow-hidden rounded-2xl border border-border bg-card">
    <div class="overflow-auto" tabindex="0" :aria-label="title" role="region">
      <object :data="src" :aria-label="title" type="image/svg+xml" class="block w-full min-w-[900px] md:min-w-0">
        <a :href="src">{{ title }}</a>
      </object>
    </div>
  </figure>
</template>
