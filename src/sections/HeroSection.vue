<script setup lang="ts">
import { ArrowRight, BookOpen } from 'lucide-vue-next'
import journey from '@diagrams/ticket-journey-dark.svg'
import TollgateLogo from '@/components/TollgateLogo.vue'
import { Button } from '@/components/ui/button'
import { blob } from '@/content'
</script>

<template>
  <section id="top" class="blueprint relative overflow-hidden">
    <div class="mx-auto grid max-w-6xl items-center gap-10 px-6 pt-16 pb-12 lg:grid-cols-[.85fr_1.15fr] lg:pt-20">
      <div class="flex flex-col gap-7">
        <div class="flex items-center gap-4">
          <TollgateLogo class="size-14 shrink-0" />
          <div class="flex flex-col gap-1">
            <span class="font-mono text-[26px] font-bold tracking-[0.18em]">TOLLGATE</span>
            <span class="font-mono text-xs tracking-[0.18em] text-muted-foreground">A PLUGIN FOR CLAUDE CODE</span>
          </div>
        </div>
        <h1 class="font-display text-[clamp(29px,3.1vw,39px)] leading-[1.05] font-bold tracking-[-0.03em]">
          AI writes the code.<br><span class="text-gate">Tests guard the merge.</span>
        </h1>
        <p class="max-w-xl text-lg leading-relaxed text-muted-foreground">
          Tollgate is a plugin for Claude Code that runs on your machine. Before the AI writes any
          code, Tollgate writes tests for what you asked for and locks them. The AI cannot change
          them. A local gate checks the locked tests and requires a score of at least 70%.
          You approve high-risk merges.
        </p>
        <div class="flex flex-wrap gap-3">
          <Button as="a" href="#start" size="lg" class="no-underline hover:text-primary-foreground">
            Get started<ArrowRight />
          </Button>
          <Button as="a" :href="blob('docs/design.md')" variant="outline" size="lg" class="no-underline hover:text-foreground">
            <BookOpen />Read the design
          </Button>
        </div>
      </div>
      <a :href="journey" target="_blank" rel="noopener" class="block overflow-hidden rounded-2xl border border-border bg-panel shadow-2xl">
        <img :src="journey" class="block w-full" alt="Open the six stages of a ticket, from locking tests to recording a pass" />
      </a>
    </div>
  </section>
</template>
