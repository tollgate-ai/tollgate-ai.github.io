<script setup lang="ts">
import light from '@diagrams/how-it-works.svg'
import dark from '@diagrams/how-it-works-dark.svg'
import DiagramViewer from '@/components/DiagramViewer.vue'
import SectionHead from '@/components/SectionHead.vue'
import { Card } from '@/components/ui/card'
import { RULE_GROUPS } from '@/content'

const loops = [
  { n: '01', tone: 'text-fail', title: 'The plan loop', text: 'An analyst reads the project first, and fresh reviewers read the plan and the analysis before any code exists. For each problem they find, the builder fixes it, argues against it with evidence, or asks the advisor. This repeats for up to 4 rounds.' },
  { n: '02', tone: 'text-ai', title: 'The build loop', text: 'The gate scores each try on your machine. Below 70%, the builder gets the reasons and tries again from its best try so far. Each try climbs from the best one, not the last one. After 3 tries, the advisor decides.' },
  { n: '03', tone: 'text-github', title: 'The learning loop', text: 'After a task, /tollgate:retro turns at most 3 lessons into tickets: a new test, a new check, a new question for the reviewers, or a stricter rule. The next tasks follow them.' },
]

</script>

<template>
  <section id="how-it-works" class="border-t border-line">
    <div class="mx-auto flex max-w-6xl flex-col gap-10 px-6 py-24">
      <SectionHead eyebrow="How it works" title="Follow a change through Tollgate" tone="gate">
        <p>
          Match each numbered arrow to the same circle below the diagram.
          Hover over a step or use Tab to highlight the pair. On a small screen,
          select Enlarge and scroll across the diagram.
        </p>
      </SectionHead>
      <DiagramViewer :light="light" :dark="dark" title="How Tollgate works, in eleven steps" />
      <h2 class="font-display text-2xl font-semibold">Rules that apply across the workflow</h2>
      <ul class="m-0 grid list-none gap-x-10 gap-y-6 p-0 md:grid-cols-2">
        <li
          v-for="g in RULE_GROUPS" :key="g.n"
          class="rounded-lg border-l-2 border-border pl-5"
        >
          <div class="flex flex-col gap-1.5">
            <h3 class="font-display text-lg font-semibold">{{ g.title }}</h3>
            <ul class="m-0 flex list-disc flex-col gap-1 pl-5 text-[15px] leading-relaxed text-muted-foreground marker:text-faint">
              <li v-for="r in g.rules" :key="r">{{ r }}</li>
            </ul>
          </div>
        </li>
      </ul>

      <div class="grid gap-4 md:grid-cols-3">
        <Card v-for="loop in loops" :key="loop.n" class="flex flex-col gap-2.5 p-6">
          <span :class="['step-badge', loop.tone]">{{ loop.n }}</span>
          <h3 class="font-display text-xl font-semibold">{{ loop.title }}</h3>
          <p class="text-[15px] leading-relaxed text-muted-foreground">{{ loop.text }}</p>
        </Card>
      </div>
    </div>
  </section>
</template>
