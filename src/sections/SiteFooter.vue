<script setup lang="ts">
import TollgateLogo from '@/components/TollgateLogo.vue'
import { blob, REPO } from '@/content'
</script>

<template>
  <footer class="border-t border-line">
    <div class="mx-auto flex max-w-6xl flex-wrap justify-between gap-4 px-6 py-9 text-sm text-muted-foreground">
      <span class="flex items-center gap-3"><TollgateLogo class="size-7 shrink-0" />Tollgate · Apache 2.0 · by Mohamed Rekiba</span>
      <span class="flex flex-wrap gap-5">
        <a :href="REPO">GitHub</a>
        <a :href="blob('docs/principles.md')">The principles</a>
        <a :href="blob('docs/design.md')">The design</a>
      </span>
    </div>
  </footer>
</template>
